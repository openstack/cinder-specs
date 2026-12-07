..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

=============================================================
Operator-driven image-volume cache management (cinder-manage)
=============================================================

https://blueprints.launchpad.net/cinder/+spec/image-volume-cache-management

Cinder's image-volume cache populates lazily, as a side effect of the
first user volume create from a given image on each pool, so the first
user pays the image fetch cost. This spec adds a ``cinder-manage
image-cache`` category that lets operators populate the cache of a
pool before user creates reach a new image, and list the cache
entries.


Problem description
===================

With the image-volume cache enabled (``image_volume_cache_enabled``),
on the usual create-from-image path:

* The first ``POST /volumes`` from an image on a given pool fetches
  the image, writes it to the backend, and populates
  ``image_volume_cache_entries`` with an internal-tenant clone.
* Every subsequent volume from the same image on that pool hits the
  cache and takes the driver-level clone fast path.

The lazy populate model leaves the first create on each pool slow.
The cache key is the pool, ``host@backend#pool``
(``cluster@backend#pool`` when clustered). With N cinder-volume hosts
and M pools per host the same image misses the cache up to *N x M*
times before all pools are warm; users pay each miss.

The current workaround is a ``volume create`` + ``volume delete`` per
pool after each Glance upload, which does not tell whether the pool
ended up with a cache entry.


Use Cases
=========

Actor: cloud operator (admin), running ``cinder-manage`` on a
controller.

* Pre-warm a freshly uploaded image on each pool where volumes from
  it are expected, so that the first user volume on those pools is a
  cache hit.
* Hook image-build pipelines (e.g. Packer post-processor) to a CLI
  call that waits for the result and reports it through its exit
  code, rather than create/wait/delete loops.
* Inspect the cache without writing SQL.
* Re-warm a single pool, e.g. after its entry was evicted.

Out of scope:

* Exposing the same operations through the REST API and
  ``openstack`` / ``cinder`` clients, which can be a follow-up spec.
* Operator-driven eviction. No ``evict`` action is proposed:
  ``cinder.image.cache`` already handles LRU and image-update
  eviction.


Proposed change
===============

Add a new ``cinder-manage`` category, ``image-cache``, with two
actions:

::

    cinder-manage image-cache warm <image-id>
                                   --host POOL
                                   [--volume-type VOLUME_TYPE]
                                   [--timeout SECONDS]
    cinder-manage image-cache list [--image IMAGE_ID]
                                   [--host POOL]

Unless an existing cache entry is found (see Handler), ``warm``
creates a transient volume from the image on the pool through the
normal create path, so the existing cache populate records the entry,
and then deletes the transient volume.

Target pool
-----------

Each ``warm`` invocation targets one explicitly selected pool and does
not fan out to other pools. The pool is named by the required
``--host`` as ``openstack volume backend pool list``
(``cinder get-pools``) shows it: ``host@backend#pool``, or
``cluster@backend#pool`` for a clustered (Active/Active) backend.

* A ``--host`` without a backend part (``@``) or a pool part (``#``)
  exits 2.
* A ``--host`` whose part before ``#`` is not a ``cinder-volume``
  service or cluster exits 2.
* Specifying an individual cluster member causes the command to exit
  with code 2, and the message names the cluster's pool to use
  instead.
* If nothing is up for the service or cluster, the pool is reported
  as failed (exit 1) without sending anything. The check looks only
  at the heartbeat: a disabled or frozen service or cluster passes it
  but is absent from the scheduler's state, so on a cache miss the
  scheduler check fails for it (see Handler).
* A backend with several pools is warmed by running ``warm`` once per
  pool, except a non-clustered backend whose driver reports
  ``clone_across_pools``: once an entry is recorded on any of its
  pools, runs on its other pools find it and return ``exists`` naming
  it, unless their first lookup came before it was recorded (see
  Handler).

The pool is named explicitly to keep the scope of each run clear;
targets are not resolved from a volume type. ``--volume-type`` sets
the type of the transient volume, and so of the cache volume when
this run records the entry. An existing entry is used whatever its
cache volume's type: ``--volume-type`` is not compared with it and
never retypes it.

In a cluster, the volumes and cache entries of a pool carry the
``cluster_name`` ``cluster@backend#pool`` and every member looks
entries up by it. ``warm`` sends the call to the cluster, where any
member handles it, and records the entry under that ``cluster_name``,
so one run per pool of the cluster is enough. Without a cluster each
``host@backend#pool`` has its own entries, unless the driver reports
``clone_across_pools``, in which case the lookup is not limited by
host (see Handler).

RPC
---

``warm`` waits for the result. The RPC is a ``call`` on the existing
``cinder-volume`` topic of the target service or cluster, at the next
VolumeAPI version (``3.21`` at the time of writing):

::

    VolumeAPI.warm_image_cache(ctxt, image_id, host,
                               volume_type_id=None, timeout=None)

* ``host`` is the ``--host`` value. The message is routed to that
  service or cluster by the host without its pool part, so the pool
  name after ``#`` is sent as an argument; the message carries
  ``image_id``, ``pool`` and ``volume_type_id``. The handler rebuilds
  ``host@backend#pool`` from its own host and, in a cluster,
  ``cluster@backend#pool`` from its cluster.
* The CLI resolves ``--volume-type`` (a name or ID) to a volume type
  ID and sends it as ``volume_type_id`` (exit 2 if unknown). Without
  the option it sends ``None`` and the backend picks its
  ``default_volume_type`` (see Handler); the CLI does not resolve a
  default.
* ``timeout`` overrides ``rpc_response_timeout`` for this call, since
  downloading and converting an image can take much longer than its
  usual value. The CLI default is 600 seconds (``--timeout``).
* The method is guarded by ``@rpc.assert_min_rpc_version`` at the new
  version, so while older cinder-volume services remain, it raises
  ``ServiceTooOld`` without sending anything.
* It returns ``{'status': 'created' | 'exists' | 'failed', 'host':
  ..., 'entry_id': ..., 'reason': ...}``. ``host`` names the cache
  entry for ``created`` and ``exists``, and for ``failed`` when the
  result carries one: the entry's ``cluster_name`` if it has one,
  otherwise its host. In a cluster it matches ``--host``; with
  ``clone_across_pools`` it can be another pool. A ``failed`` result
  without an entry carries the requested pool.

``warm`` disables ``[oslo_messaging_rabbit] use_queue_manager`` for
its own process before it initializes the RPC transport, since the
rabbit driver reads the option when the transport is created. With
the option enabled, a reply queue is named
``<hostname>:<processname>:<counter>`` and the counter restarts for
each new process group, so two ``cinder-manage`` runs at the same time
on one host would wait on the same queue and could lose each other's
replies. The same applies to a running service when the configuration
that ``cinder-manage`` reads sets ``processname`` to that service's
name. Without it, ``warm`` waits on a randomly named reply queue.

Output and exit codes
---------------------

``warm`` prints one line:

::

    created: image=<image-id> host=<entry-pool> entry=<entry-id>
    exists: image=<image-id> host=<entry-pool> entry=<entry-id>
    failed: image=<image-id> host=<requested-pool> reason=<reason>
    failed: image=<image-id> host=<entry-pool> entry=<entry-id> reason=<reason>

``host`` is the ``host`` of the result (see RPC). A ``failed`` line has
``entry=`` when the result carries an ``entry_id``.

====  ===========================================================
Exit  Meaning
====  ===========================================================
0     ``created`` or ``exists``: an entry was found or created under
      the lookup rule a create on the pool uses (see Handler).
1     ``failed``, including no reply within ``--timeout`` (the
      backend may still be working), backends too old for the RPC,
      a service or cluster with nothing up, and a transient volume
      left behind.
2     Usage error: missing or malformed ``--host``, non-positive
      ``--timeout``, unknown service or cluster, a cluster member,
      or an unknown volume type.
====  ===========================================================

``main()`` ignores an action's return value, so ``warm`` sets the exit
status with ``sys.exit()``, as the ``db`` commands do: ``sys.exit(1)``
on ``failed`` and ``sys.exit(2)`` on a usage error; success returns
normally with 0. ``main()`` is not changed.

Handler
-------

``VolumeManager.warm_image_cache(ctxt, image_id, pool,
volume_type_id=None)`` runs on the target backend:

#. Fails if ``image_volume_cache_enabled`` is off for the backend.
#. Fails if the cinder internal tenant is not configured.
#. Fails if ``[glance] auth_type`` is not set, or if getting a token
   with the ``[glance]`` service credentials fails; otherwise puts the
   token on the internal-tenant context (see Security impact).
#. Fetches the image metadata from Glance with that context.
   Fails if the lookup raises ``ImageNotFound`` (the image is
   missing or not visible to the ``[glance]`` identity), or if
   the returned image's ``status`` is not ``active``, including
   that status in the failure reason.
#. Checks that ``pool`` is a pool of this backend as the scheduler
   names it: each ``pool_name`` in the ``pools`` the driver reports
   (``driver.get_volume_stats(refresh=False)``), or, if it reports no
   ``pools`` list, its ``volume_backend_name``, or ``_pool0`` if that
   is unset. Otherwise it fails and lists them.
#. Looks the entry up with ``ImageVolumeCache.get_entry()`` the way
   the create flow does for a volume on the pool, so a hit is the
   entry a create on the pool would try to clone. In a cluster the
   lookup is limited to ``cluster@backend#pool``; otherwise to
   ``host@backend#pool``, or not limited by host when the driver
   reports ``clone_across_pools``. Both this lookup and the final one
   use the token-less context received from ``cinder-manage``, and an
   outdated entry a lookup finds is evicted with it. A hit returns
   ``exists`` naming the entry (see RPC). As in a create, the entry is
   trusted: ``warm`` does not check that its cache volume exists or is
   usable. If the cache volume still has its volume record but is
   unusable, delete it through the volume API, which evicts the entry,
   and run ``warm`` again. Deleting it directly in the database or with
   ``cinder-manage volume delete`` skips the eviction and leaves the
   entry in place, and nothing in cinder removes it afterwards. Until
   the image is updated, ``warm`` keeps returning ``exists`` and every
   create whose cache lookup finds the entry fails to clone from it and
   downloads the image instead. Once the image is updated, evicting the
   outdated entry fails, and so do ``warm`` and every create whose
   cache lookup finds the entry. The only remedy today is to delete,
   in the database, the ``image_volume_cache_entries`` rows whose
   ``volume_id`` has no non-deleted row in ``volumes``; ``list`` does
   not show the volume ID.
#. Picks the volume type: ``volume_type_id`` if given, else
   ``[DEFAULT] default_volume_type`` of this cinder-volume. Fails if
   the type does not exist, or is encrypted, since the create flow
   never caches encrypted volumes.
#. Sizes the transient volume at the smallest size that passes the
   API's image metadata size checks for a user create
   (``check_image_metadata()``)::

       max(ceil(image.size / GiB),
           ceil(image.virtual_size / GiB) when present,
           image.min_disk,
           1)

   Glance reports ``size`` and ``virtual_size`` in bytes and
   ``min_disk`` in GiB, and may not report ``virtual_size``. If the
   image's actual virtual size exceeds this floor, the download path
   detects it only after downloading the image
   (``image_utils.check_virtual_size()``) and the run fails. Set the
   image's ``min_disk`` to at least its actual virtual size rounded up
   to GiB to avoid this size failure.
#. Fails without creating anything if
   ``image_volume_cache_max_size_gb`` is set for the backend and
   ``ceil(image.virtual_size / GiB)`` exceeds it, since
   ``ensure_space()`` would refuse the entry after the download. The
   check is skipped when Glance does not report ``virtual_size``.
   ``image_volume_cache_max_count`` is not checked, since
   ``ensure_space()`` evicts entries to stay under it.
#. Asks the scheduler, with the existing
   ``SchedulerAPI.validate_host_capacity()`` RPC (also used when a
   group is created from a source) and the token-less context received
   from ``cinder-manage``, whether, in the scheduler's state
   for this pool (``cluster@backend#pool`` in a cluster), a volume of
   that type and size passes the filters of a normal create. The
   transient volume is created on the pool without the scheduler, so
   without this a type of another backend, with its extra specs,
   would be used there and inherited by the cache volume. A type
   without ``volume_backend_name`` is judged by its other extra specs,
   as in a normal create. Nothing is created if the scheduler refuses.
#. Reserves quota for the transient volume in the internal tenant
   (``volumes: 1``, ``gigabytes: size`` and the per-type
   resources), as a normal create does. Fails if over quota.
#. Creates the transient volume record: ``host`` is
   ``host@backend#pool``, ``cluster_name`` is ``cluster@backend#pool``
   in a cluster, owner is the internal tenant, ``status`` is ``creating``,
   ``availability_zone`` is the backend's, ``display_name`` is
   ``cinder-image-cache-warm-<image-id>`` and ``volume_type_id`` is
   the chosen type. Commits the reservation, or rolls it back if the
   record cannot be created.
#. Calls ``self.create_volume(internal_ctx, transient,
   request_spec, filter_properties={}, allow_reschedule=False)``,
   the manager path that user creates take, so the cache is populated by
   the existing ``_create_image_cache_volume_entry()`` side effect.
   ``request_spec`` holds ``image_id``, ``volume_id``, no snapshot or
   source volume, the volume type and ``volume_properties`` (size,
   display name, internal tenant ``project_id`` / ``user_id``,
   ``volume_type_id``). The cache volume is cloned from the
   transient and keeps its type. If the create raises an exception,
   ``warm`` still attempts to delete the transient volume, then
   returns ``failed`` with "transient volume creation failed:
   <error>". It skips the final cache lookup, so the result does not
   identify any entry that may have been recorded before the
   exception.
#. Deletes the transient volume in ``finally``, with an
   internal-tenant context that has no token, and checks that it is
   gone, since ``delete_volume()`` skips a busy volume without
   raising. The deletion releases its quota; the cache volume owned
   by the internal tenant remains.
#. Gets a fresh token with the ``[glance]`` service credentials, reads
   the image metadata from Glance again with it, and looks the entry up
   again the same way with that metadata. The create flow reads the
   metadata itself and the entry carries that ``updated_at``; with the
   metadata read at the start, an image updated in between would make
   this lookup treat the new entry as outdated and delete it. Fails if
   getting the token or reading the metadata fails. A successful create
   does not guarantee an entry, so a miss returns ``failed`` with
   "volume was created but no cache entry was recorded (possible
   causes: driver clone_image(), cloning from a cinder:// location,
   ensure_space() refusal, internal-tenant quota for the cache volume,
   cache-volume cloning failure, or the image was updated during the
   run)". No entry is recorded when the driver clones the image itself
   (``clone_image()``), when the volume is cloned from a ``cinder://``
   image location (``allowed_direct_url_schemes``), when
   ``ensure_space()`` cannot make room under
   ``image_volume_cache_max_size_gb`` (e.g. when the actual virtual
   size exceeds the limit and Glance did not report
   ``virtual_size``), when the internal tenant's quota does not cover
   the cache volume, whose reservation is made only after the
   download, or when cloning the cache volume fails. An entry is
   recorded and then lost when the image is updated between the create
   flow's metadata read and this one: this lookup finds the new entry
   outdated and deletes it. Run ``warm`` again in that case.
   A hit returns ``created``.

If the transient volume is still there after the delete, the result
is ``failed`` (exit 1) and its reason carries the volume's ID. When the
lookup after a successful create finds an entry, the result also
carries it: the pool may be warm, but the volume and its quota need
cleaning up. ``warm`` never deletes a transient volume left by an
earlier run; the operator removes it like any internal-tenant volume.

If cinder-volume stops during the create, the transient volume is
handled like any volume left in ``creating``: start-up cleanup sets it
to ``error`` (one stopped before the create started stays in
``creating``) and does not delete it, so its quota stays held, and the
CLI sees only the ``--timeout`` failure. A cache entry may or may not
have been recorded. The operator removes
``cinder-image-cache-warm-<image-id>`` from the internal tenant.

Stopping after the cache volume ``image-<image-id>`` was cloned but
before its entry was recorded leaves that volume without an entry, as
it would for a user create: it holds quota but does not appear in
``list``. Before deleting it by its ID, check that no cache entry
refers to it and that no ``warm`` or create from the image is still
running.

Concurrent ``warm`` runs for the same image and pool do not create
duplicate entries: the create flow holds a coordination lock on the
image id around the cache populate and looks the entry up again inside
it, so the image is downloaded once and one entry is recorded. Each
run reports that entry, as ``created`` or ``exists`` depending on
whether it was there at the run's first lookup. Across the members of
a cluster this relies on the distributed coordination backend that
Active/Active already requires.

The lock is keyed on the image alone and covers the download and the
cache clone. With the default ``file://$state_path`` backend,
processes share the lock only when they share its lock directory.
With a distributed coordination backend, required for Active/Active,
processes using the same backend share the lock. Runs of one image
on several pools therefore wait for each other: a later run waits for
the earlier downloads and can exceed ``--timeout`` and exit 1 while
the backend keeps working. Run the per-pool ``warm`` runs of one image
in sequence, or raise ``--timeout``. For a non-clustered backend whose
driver reports ``clone_across_pools``, a later run finds the first
entry inside the lock and clones from it instead of downloading, and
reports that entry by the rule above.

``list``
--------

``list`` wraps ``image_volume_cache_get_all`` and prints a table
with the image name resolved via Glance. Unreachable or
deleted images show ``<not found>`` rather than failing the listing.
``--host`` takes a pool as ``warm`` does and matches the entry's host
or, in a cluster, its ``cluster_name``; the table shows both.


Alternatives
------------

* **Do nothing.** Forces every operator to re-implement the same
  out-of-tree warmup loop and leaves the first-create latency in
  place.

* **REST endpoint instead of cinder-manage.** Larger surface (admin
  API, microversion, python-openstackclient plugin, tempest, third-
  party CI) for a task that only operators perform.

* **Glance-side hook.** Not chosen: requires Glance changes or a
  cinder-side Glance notification listener.


Data model impact
-----------------

None. ``image_volume_cache_entries`` is reused as is. No schema
change, no migration.


REST API impact
---------------

None. ``cinder-manage`` only.


Security impact
---------------

The ``warm`` RPC from ``cinder-manage`` carries no token: the CLI
sends a token-less admin context and cinder-volume authenticates to
Glance itself.

* cinder-volume gets a token with the ``[glance]`` service
  credentials, the section cinder already uses for the Glance
  location APIs, and puts it on the internal-tenant context. The token
  is used for the initial image lookup and the transient create, which
  downloads the image. After the create and transient cleanup,
  cinder-volume obtains a fresh token with the same ``[glance]``
  credentials for the final image metadata lookup. Like any create,
  that create passes its context to the notifications it sends. The
  transient volume is deleted with a context that has no token, so the
  notifications and the capability update the deletion sends carry
  none. The scheduler check RPC and both cache lookups use the
  token-less context received from ``cinder-manage``; an outdated
  entry a lookup finds is evicted with it.
* The identity is whatever ``[glance]`` configures, and it can do what
  the roles the deployment gives it allow. With the ``admin`` role, as
  Kolla gives the cinder service user, it can read private images of
  any project, so ``warm`` is only exposed through ``cinder-manage``,
  which requires access to the cinder configuration and database.
* A cache entry does not widen visibility of an image. A user create
  still looks the image up with the user's own token in the API
  (``ExtractVolumeRequestTask._get_image_metadata()``) before it is
  scheduled, so a user who cannot see the image fails before the
  cache is involved. Glance's ``download_image`` policy is not
  evaluated for that user: on a cache hit the volume is cloned without
  downloading the image. That is true of any cache entry, but ``warm``
  records the entry with the ``[glance]`` identity rather than after a
  create by a user allowed to download, so a user who can see the
  image but may not download it gets its data on the first create. Do
  not warm images whose download is restricted by Glance policy.
* ``list`` resolves image names inside the ``cinder-manage`` process
  with a token from the same ``[glance]`` service credentials; it
  makes no RPC call.

The handler reuses the existing image download and conversion path;
no new sudo use or cryptography is introduced.


Active/Active HA impact
-----------------------

Clustered backends are handled as described under Target pool and
Handler: entries, the transient volume and the scheduler check use
``cluster@backend#pool``, the call goes to the cluster, and concurrent
runs on different members rely on the create flow's image-id lock.

No new lockable resource, no new state in the workers table.


Notifications impact
--------------------

No new notifications. The transient volume sends the existing
``volume.create.*`` / ``volume.delete.*``. The lookups before and
after the create send the existing ``image_volume_cache.miss`` /
``image_volume_cache.hit`` in addition to the create's own lookups,
and nothing in them marks a ``warm`` run, so hit and miss counts
derived from these notifications include ``warm``'s extra lookups and
must not be read directly as the cache efficiency of user creates.


Other end user impact
---------------------

None. ``cinder-manage`` is admin-only and ``python-cinderclient`` is
unchanged.


Performance Impact
------------------

* When it records a new entry, ``warm`` creates one transient volume
  and one cache volume, then attempts to delete the transient volume.
  It does the image download and the cache clone that the first user
  create does today, plus deleting the transient volume; that user
  create then clones from the cache instead. On a hit it returns
  ``exists`` without creating anything.
* A ``warm`` that creates a transient volume holds it, of the size
  given in the Handler, in the internal tenant's quota until it is
  deleted, including while it waits on the image lock. Each cache
  entry recorded adds a cache volume of the image's virtual size,
  rounded up to GiB, which remains afterwards. Concurrent ``warm``
  runs therefore need quota, including the per-type quotas, for one
  transient volume per run plus one cache volume per entry they
  record. The cache volume's reservation is made only after the
  download: if the quota is short then, the create still succeeds, no
  entry is recorded, and ``warm`` returns the no-entry reason (see
  Handler).
* On acceptance, ``validate_host_capacity()`` accounts for the
  requested size in the scheduler's in-memory pool state. If ``warm``
  then fails before creating the transient volume, it does not
  explicitly undo that accounting; the state is refreshed when the
  scheduler applies a newer backend capability report. Normal
  transient deletion also publishes updated capabilities.
* With ``image_volume_cache_max_size_gb`` or
  ``image_volume_cache_max_count`` set, recording the new entry evicts
  the least recently used entries of the pool as needed, exactly as
  the first user create would.
* ``list`` makes one Glance ``image.show`` per unique image.

No periodic tasks.


Other deployer impact
---------------------

* No new config options. ``warm`` requires, on the target
  cinder-volume:

  * ``image_volume_cache_enabled`` on the backend; otherwise the pool
    is reported as failed.
  * The cinder internal tenant (``cinder_internal_tenant_project_id``
    and ``cinder_internal_tenant_user_id``), which owns the transient
    and cache volumes. This is a hard prerequisite.
  * Service credentials in ``[glance]`` (``auth_type`` and the
    options of that plugin).
  * A Glance endpoint in ``[DEFAULT] glance_api_servers``. The
    internal-tenant context carries no service catalog, so without it
    the image lookup fails.
  * For a run that downloads a signed image, with
    ``verify_glance_signatures`` enabled (the default): the signature
    is verified with the ``[glance]`` identity instead of the
    requesting user's, so that identity must be able to read the
    image's signing certificate in the key manager. With the Barbican
    key manager (``[key_manager] backend``, ``barbican`` by default),
    ``[barbican] barbican_endpoint`` must also be set, since the
    internal-tenant context carries no service catalog. Otherwise
    ``warm`` reports "transient volume creation failed" for an image
    that users create volumes from successfully.
  * On a cache miss, a volume type that exists, is not encrypted and
    passes the pool's scheduler filters: ``--volume-type``, or
    ``[DEFAULT] default_volume_type``, whose extra specs may not fit
    the pool. When an entry is found, the handler returns ``exists``
    without these checks.

* ``list`` runs in the ``cinder-manage`` process, so the host running
  it needs ``[glance]`` service credentials and
  ``[DEFAULT] glance_api_servers``; without them every image name
  shows ``<not found>``. Unlike ``warm``, it still prints the entries.
* ``warm`` can populate a missing cache entry only through the
  create flow's image-download path. If the transient volume is
  created by the driver's ``clone_image()`` or cloned from a
  ``cinder://`` location, that create does not populate the cache.
  If the subsequent lookup finds no entry, ``warm`` reports
  ``failed`` (exit 1) with the cause set described above.
  An entry found at the initial lookup still returns ``exists``.
* Takes effect after upgrade; nothing to enable beyond the
  requirements above. Until every cinder-volume service runs this
  release, the RPC client is pinned below the new version, so ``warm`` does
  not send the call, reports the pool as failed and exits 1.
* A warmed entry lasts until it is evicted (LRU, cache size or count
  limits) or its image is updated (the outdated entry is deleted on
  the next lookup); ``warm`` has to be re-run after that. Each
  ``warm`` that finds the entry, including an ``exists`` run, updates
  its ``last_used``, which defers that eviction.
* No new binary or daemon.


Developer impact
----------------

No driver API change; drivers need no awareness of the new RPC.


Implementation
==============

Assignee(s)
-----------

Primary assignee:
  minwoo-seo

Other contributors:
  None at this time.

Work Items
----------

#. Add ``ImageCacheCommands`` + ``image-cache`` category to
   ``cinder/cmd/manage.py``.
#. Add ``warm_image_cache`` to ``cinder/volume/rpcapi.py`` and bump
   ``RPC_API_VERSION`` to the new version.
#. Add the ``warm_image_cache`` handler to
   ``cinder/volume/manager.py``.
#. Unit tests in ``cinder/tests/unit/test_cmd.py``,
   ``cinder/tests/unit/volume/test_rpcapi.py`` and
   ``cinder/tests/unit/volume/test_volume_manager.py``; the
   ``test_cmd.py`` tests assert ``SystemExit.code`` for the failure
   and usage-error exits.
#. Documentation and a release note YAML (see Documentation Impact).


Dependencies
============

* No new spec dependencies.
* No new Python dependencies.


Testing
=======

No tempest tests: tempest exercises the REST API, and this change
adds only ``cinder-manage`` commands.

Unit tests are sufficient because the cache entry itself is created
by the existing create-from-image flow, which existing tests cover.
The new code is the CLI argument handling, the RPC, and the handler
that calls that flow and checks its result; unit tests cover these.
A unit test covers an image updated between the first lookup and the
create: the lookup after the create uses the re-read metadata and
keeps the new entry, whose ``image_updated_at`` matches it.

The planned unit tests do not require backend-specific hardware.


Documentation Impact
====================

* ``doc/source/admin/image-volume-cache.rst`` gains a
  "Pre-populating the cache" subsection covering the new category,
  its actions and options, and the prerequisites above.
* ``doc/source/cli/cinder-manage.rst`` documents the ``image-cache``
  category.
* Release note YAML under ``releasenotes/notes/``.


References
==========

* Original image-volume cache spec (Liberty) [1]_
* Image-Volume cache admin docs [2]_

.. [1] https://specs.openstack.org/openstack/cinder-specs/specs/liberty/image-volume-cache.html
.. [2] https://docs.openstack.org/cinder/latest/admin/image-volume-cache.html

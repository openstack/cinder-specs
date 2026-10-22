..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

=============================================================
Allow volume size increase when retyping to an encrypted type
=============================================================

https://blueprints.launchpad.net/cinder/+spec/retype-encrypt-allow-size-increase

Retyping an available, unencrypted volume to a volume type with front-end
LUKS encryption fails on backends that write the LUKS header inside the
volume, such as LVM, because the header does not fit in a destination volume
of the same size. This spec adds an opt-in flag to the retype API that lets
Cinder create the destination volume 1 GB larger, so the user explicitly
accepts the larger size and the quota and billing impact that comes with it.
On backends that report that they need the size increase (in tree: LVM,
Huawei and Everpure), such a retype without the flag now stops before the copy
with a user message.


Problem description
===================

A retype that adds encryption always goes through the generic volume
migration. The volume manager creates a destination volume with the same size
as the source volume, attaches both volumes, and copies
``size * 1024`` MiB from the source to the decrypted destination device.

On backends that create the volume with exactly the requested size and let
os-brick format LUKS inside it (for example LVM), the LUKS header takes space
from the volume: 2 to 4 MiB for LUKS1 and 16 MiB for LUKS2. The
decrypted device is smaller than the source volume, and the copy fails at the
end (1 GB volume on LVM, from bug 1687880, paths shortened)::

    dd if=/dev/disk/by-path/...volume-b29bf38d-...-lun-1
        of=/dev/disk/by-path/...volume-7ff511b8-...-lun-1
        count=1073741824 bs=1M iflag=count_bytes,direct oflag=direct
    /bin/dd: error writing '/dev/disk/by-path/...volume-7ff511b8-...-lun-1':
    No space left on device
    1023+0 records in
    1022+0 records out

The retype then fails after the destination volume was created and the data
was almost completely copied. Bug 1687880 reported this on LVM in 2017 and is
still open. Bug 1925818 hit it on Huawei OceanStor Dorado in 2021 (c-vol log
attached to comment 7). Master still copies the full source size into a
destination of the same size.

Not all backends are affected in the same way, see the audit of the in-tree
drivers below.

An earlier attempt to always grow the destination volume, limited to LVM [1]_,
was abandoned. A second attempt to always grow it on all backends [2]_ got a
-1 in review, because growing the volume without the user asking for it
affects quotas and billing.


Use Cases
=========

* As an end user, I want to encrypt an existing unencrypted volume that is
  detached, or left behind by a deleted instance, by retyping it to a volume
  type with encryption, and I accept that the volume becomes 1 GB larger.

* As an end user, when the retype can not succeed without a size increase that
  I did not allow, I want it to stop before any data is copied, with a user
  message that tells me why, and not after a long data copy with a low level
  ``dd`` error.

* As an operator, I want the larger volume to be counted in the project quota
  and to be visible to billing like any other size change.


Proposed change
===============

Add an optional boolean ``allow_size_increase`` to the ``os-retype`` volume
action in a new API microversion. It defaults to ``false``. It is a permission:
it allows Cinder to grow the volume by 1 GB when the destination backend needs
it, and it never makes Cinder grow a volume that does not need it.

The flag applies to a retype when it is ``true`` and all of these are true:

* the volume has no encryption key,
* the new volume type has an encryption with ``control_location``
  ``front-end`` and a provider that writes a header (``luks``, ``luks2`` and
  their legacy class names),
* the volume is ``available``. Retyping an in-use volume uses Nova to copy the
  data and is out of scope.

In all other cases the flag is ignored, the same way for every case, and the
retype works as today. There is no ``400`` because the flag does not apply.
A request with ``allow_size_increase`` ``false`` is handled like a request
without the flag. Driver assisted migration is not used for retypes that
change the encryption, so it is not affected.

API layer (``cinder/volume/api.py``, ``retype()``), when the flag applies.
These checks run before any reservation is made:

* Policy: besides ``volume:retype``, the caller must also pass the
  ``volume:extend`` rule, because the volume can grow (``403``).

* The same size checks as for an extend to ``size + 1``:
  ``provision_filter_on_size()`` of the new volume type (``400``) and the
  ``per_volume_gigabytes`` limit (``413``). Unlike an extend, the limit is
  checked for the project of the volume, the same project as the reservation
  and the rollbacks below, so an administrator who retypes a volume of another
  project gets consistent results.

* Version check: if the volume RPC version cap of ``cinder-api`` is below the
  new version of ``VolumeAPI.retype()`` (see below), the API returns ``400``
  (``ServiceTooOld``).

Then, after the existing retype reservations:

* The API reserves 1 GB of ``gigabytes`` and of ``gigabytes_<new type>`` for
  the project of the volume, like an extend, in a list separate from the
  existing retype reservations. If this exceeds the quota, the API rolls back
  the existing retype reservations as well and returns ``413``, like an
  extend.

* The conditional update of the volume status expects ``available`` only, so
  a volume that was attached in the meantime is not retyped with the extra
  reservation.

* The extra reservation rides in the ``request_spec`` to the scheduler.
  ``request_spec['volume_properties']`` is a copy of the volume properties
  with ``size + 1``; the volume record keeps its size until the migration
  completes. The ``CapacityFilter`` checks the larger size on the other pools.
  As today, it does not check the pool that already holds the volume
  (``vol_exists_on``), and this spec does not change that.

The API does not know the destination backend yet, so it does these checks and
the reservation for every retype where the flag applies, even when the
destination later turns out not to need the size increase. A user who gets one
of these errors can retry without the flag, which works on a backend that does
not need the size increase.

Scheduler (``cinder/scheduler/manager.py``, ``retype()``):

* Passes the extra reservation to ``VolumeAPI.retype()`` as a new optional
  argument. This is the only RPC change: the next free version of the volume
  RPC API when the change merges, called "the new version" below. The
  scheduler RPC API does not change, because ``request_spec`` is a
  dictionary.

* ``VolumeAPI.retype()`` never drops the extra reservation. If it is set and
  the scheduler can not send the new version (the scheduler keeps the version
  cap it computed at start until it is restarted or gets ``SIGHUP``), the
  scheduler stops the retype through ``_retype_volume_set_error()`` with
  ``ServiceTooOld``, as for ``NoValidBackend``. The snapshot aware retype [3]_
  handles its new argument the same way. Retypes without the extra
  reservation are sent as today.

Volume manager (``cinder/volume/manager.py``, ``retype()``):

* The steps below run only for a retype that meets the three conditions
  above, with or without the flag. ``retype()`` checks them again, from the
  encryption key of the volume, its previous status and the encryption of the
  new type. The extra reservation shows whether the flag was set. Other
  retypes, for example from an encrypted type back to an unencrypted one, are
  not changed. If an extra reservation arrives with a retype that does not
  meet the conditions, it is rolled back right away.

* The decision is made after the existing checks for ``migration_policy``,
  snapshots and replication, and before ``migration_status`` is set to
  ``starting``. Nothing exists on the destination backend at that point.

* ``host['capabilities']`` holds the capabilities of the destination pool,
  which reports the new optional capability
  ``encryption_header_space_allocated``:

  * ``True``: the driver allocates the header space in addition to the volume
    size. No size increase is needed.
  * ``False``: the header is written inside the volume. A size increase is
    needed.
  * not reported: unknown. The retype works exactly as today.

  ``True`` and not reported behave the same. Only the boolean ``False``
  changes the retype, so a missing or wrong ``True`` can not cause a
  regression, and the audit below has to be exact for ``False``.

* Size increase needed and allowed: ``retype()`` passes ``new_size`` to
  ``migrate_volume()`` and on to ``_migrate_volume_generic()``, which creates
  the destination volume with that size. ``retype()`` calls
  ``migrate_volume()`` directly, not over RPC, so the new optional argument is
  not an RPC change. When the migration completes, the source and destination
  records are swapped as today, so the volume reports the new size. The extra
  reservation is committed in ``retype()`` together with the other new type
  reservations.

* Size increase needed and not allowed: ``retype()`` stops through
  ``_retype_error()``. The volume returns to its previous status and keeps its
  type, all reservations are rolled back, ``migration_status`` is not changed,
  and nothing is created (no volume and no encryption key). Cinder creates a
  user message with the new action ``retype volume`` and the new detail
  "Retype to an encrypted volume type needs a larger volume. Retry with
  allow_size_increase."

* Size increase not needed or unknown: the destination keeps the source size,
  and the extra reservation, if any, is rolled back right away.

Reporting the capability: the scheduler copies only a fixed list of backend
level keys into the pools, so the capability has to be in every pool of the
reported stats.

* Drivers set it with a new class attribute, ``None`` in ``BaseVD``, which
  subclasses inherit. A driver can also report it per pool in
  ``get_volume_stats()``.
* In ``_report_driver_status()`` the volume manager adds the class attribute
  to every pool that does not report the key (or to the stats of a driver
  without pools), the same way it adds ``cacheable``.
* Operators can set or override the value per backend with the existing
  ``extra_capabilities`` option, which the volume manager already applies to
  every pool (see "Other deployer impact").

Every exit path rolls back the extra reservation:

* API: the extra reservation is the last one made. After it, the only exit is
  a failed conditional update of the volume status. That path already rolls
  back the existing retype reservations, and it also rolls back the extra
  one.
* Scheduler: no new volume type, ``NoValidBackend``, any other error of
  ``find_retype_backend()``, and the new ``ServiceTooOld`` case
  (``_retype_volume_set_error()``).
* Volume manager: ``migration_policy`` ``never``, snapshots, replication, the
  new "not allowed" case and any error of ``migrate_volume()``
  (``_retype_error()``). The ``DriverNotInitialized`` path only restores the
  status today. It is changed to roll back the reservations as well.

These rollbacks use the project of the volume, like the commit in
``retype()``. Today ``_retype_error()`` and ``_retype_volume_set_error()``
use the project of the request context, so the rollback fails when an
administrator retypes a volume of another project. This is fixed as part of
the change.

Notifications: ``volume.retype`` carries the new size, and
``volume.resize.end`` is added (see "Notifications impact").

1 GB is the smallest size increase, because volume sizes are whole gigabytes,
and it covers both LUKS1 (2 to 4 MiB) and LUKS2 (16 MiB) headers.

Audit of the in-tree drivers (103 classes decorated with
``@interface.volumedriver``). The rule avoids regressions: a driver reports
``False`` only when the size of the volume that the host sees is known to
equal the request, so the retype can not succeed today. Reading
``create_volume()`` is not enough for this, because it does not show rounding
on the array side, so a driver stays unreported unless a reproduction of the
failure on its arrays also confirms the size.

* ``False``, and this list is final for this spec. Adding a driver later, or
  changing one of these, is a separate change with its own review and the
  same evidence:

  * ``LVMVolumeDriver``: ``lvcreate -L`` (or ``-V`` for thin) with ``<n>g``.
    With the default 4 MiB extent, or any extent size that divides 1 GiB, the
    logical volume is exactly the requested size. Reproduced on LVM in bug
    1687880 and in its duplicate 1824321.
  * ``HuaweiISCSIDriver`` and ``HuaweiFCDriver`` (``HuaweiBaseDriver``): the
    LUN capacity is sent in 512 byte sectors, ``size * 2097152``, for thin
    and thick LUNs, and ``extend_volume()`` treats the ``CAPACITY`` that the
    array reports as the real size of the LUN. Reproduced on OceanStor Dorado
    over iSCSI in bug 1925818 (c-vol log in comment 7, Cinder 13.0.9: a 10 GB
    LUN, ``dd`` stops after 10238 of 10240 MiB), and by the author on a Huawei
    iSCSI backend with 2024.2. Both drivers create the LUN with the same code,
    so this also covers FC.
  * ``PureISCSIDriver``, ``PureFCDriver`` and ``PureNVMEDriver``
    (``PureBaseVolumeDriver``): the volume is provisioned with exactly
    ``size * units.Gi`` bytes on create and on extend. Reproduced on a
    FlashArray with Purity 6.10.6 during the review of this spec: a 1 GiB
    volume is 1073741824 bytes on the host, and ``dd`` stops after 1020 MiB
    with LUKS1 and after 1008 MiB with LUKS2.

* ``True``: the RBD driver, and the RBD iSCSI driver, which inherits its
  ``create_volume()``. ``_create_encrypted_volume()`` runs
  ``qemu-img create -f luks`` for the full volume size, so the header is
  allocated in addition to it.
* Not reported: all other drivers. This includes other SAN drivers that pass
  the size through unchanged, because the size on the array side was not
  confirmed. It also includes drivers that create larger volumes than
  requested, where the retype works today for some sizes (for example
  PowerFlex, which rounds sizes up to multiples of 8 GB except on EC
  systems), and the RemoteFS based drivers, which handle encryption in
  different ways (NFS and the drivers based on it create qcow2 files with
  LUKS encryption, Quobyte and VZStorage do not support encrypted volumes,
  GPFS NFS and NexentaStor NFS create plain files).
* Out of tree drivers keep the current behaviour until they report the
  capability, or until the operator sets it with ``extra_capabilities``. An
  out of tree driver that subclasses a marked in-tree class inherits its
  value, and can set it back to ``None``.

Alternatives
------------

* Always grow the destination volume, without a flag [2]_. Not accepted in
  review, because the size, the quota usage and the billing change without the
  user asking for it.

* Let the user pass a new size (``new_size``) instead of a boolean. More
  general, but the user would need to know the header size of the backend, and
  the API would need to validate a size that the driver may not need. The
  boolean leaves the decision to Cinder, which knows the backend.

* Reject such retypes in the API without a flag. The API does not know the
  destination backend before scheduling, so it can not tell if the retype
  would fail. The check in the volume manager can.

* Decide in the API alone: always grow by 1 GB when the flag is set and the
  new type adds encryption, on every backend. Simpler (no capability), but
  volumes would also grow on backends that do not need it, for example RBD
  iSCSI.

* Check in ``_migrate_volume_generic()`` instead of ``retype()``. At that
  point ``migrate_volume()`` has already set ``migration_status`` to
  ``migrating``, and the failure sets it to ``error``, so the check is done
  earlier in ``retype()``.

* A new configuration option for the capability. The existing
  ``extra_capabilities`` option already sets capabilities per backend and
  overrides the driver values, so no new option is needed.

* Ask the user to extend the volume first. This does not help, because the
  generic migration copies the full source volume, including the added space.

* Copy only the size of the decrypted destination device. This can silently
  drop data at the end of the volume, so it is not acceptable.


Data model impact
-----------------

None.


REST API impact
---------------

A new microversion (the next free one when the change merges; master is at
3.71) changes the ``os-retype`` volume action.

* Method: ``POST``

* URL: ``/v3/{project_id}/volumes/{volume_id}/action``

* Request body::

    {
        "os-retype": {
            "new_type": "LUKS",
            "migration_policy": "on-demand",
            "allow_size_increase": true
        }
    }

* JSON schema: a new ``os-retype`` schema for the new microversion adds the
  optional property::

    'allow_size_increase': parameter_types.boolean,

  Older microversions keep the current schema, which has
  ``additionalProperties`` ``False``.

* Normal response code: ``202``, no response body (unchanged).

* Error response codes:

  * ``400``: ``allow_size_increase`` is given with an older microversion
    (schema validation). When the flag applies: ``size + 1`` is outside the
    size limits of the new volume type, or the volume RPC version cap of
    ``cinder-api`` is below the new version (``ServiceTooOld``).

  * ``403``: the flag applies and the caller does not pass the
    ``volume:extend`` policy rule.

  * ``413``: the flag applies and ``size + 1`` is above
    ``per_volume_gigabytes``, or the size increase exceeds the ``gigabytes``
    or the ``gigabytes_<volume type>`` quota, like an extend.

  * Other codes are unchanged.

Requests without the flag keep their response codes, with every microversion.
When such a retype needs the size increase (the destination pool reports
``False``), it now stops before the copy with a user message, instead of
failing later in ``dd``.

Policy: no new policy rule. The action keeps ``volume:retype``. When the flag
applies, the API also enforces ``volume:extend``, so a user who may not extend
a volume can not grow it through a retype either. The policy reference of
``volume:extend`` also lists ``os-retype``.


Security impact
---------------

None. The change does not touch keys or user data. Encryption keys are created
by the existing retype code.


Active/Active HA impact
-----------------------

None. The new reservation follows the existing retype reservations through the
same RPC calls, and the migration code runs on the same service as today.


Notifications impact
--------------------

After a retype with a size increase, the existing ``volume.retype`` usage
notification carries the new size, and only ``volume.resize.end`` is added
(no ``volume.resize.start``, because there is no separate resize operation),
with the new size. It is sent from the volume manager ``retype()`` after the
reservations are committed. Billing systems see the change the same way as
after an extend.

The scheduler error notification for retype shows ``size + 1`` in
``volume_properties`` when the flag applies. Otherwise it is unchanged.


Other end user impact
---------------------

* python-cinderclient: ``cinder retype --migration-policy on-demand
  --allow-size-increase <volume> <type>`` with a client release that supports
  the new microversion.

* python-openstackclient: ``openstack --os-volume-api-version <new version>
  volume set --type <type> --retype-policy on-demand --allow-size-increase
  <volume>``.

* openstacksdk: new ``allow_size_increase`` argument for ``retype_volume``.

* Horizon is not changed by this spec. A retype from its "Change Volume Type"
  form does not send the flag, so on a backend that reports ``False`` it stops
  early with the user message.

* After the retype the volume is 1 GB larger than before. The size is shown in
  the volume details, counts in the quota, and is not reduced if the volume is
  later retyped back to an unencrypted type.


Performance Impact
------------------

None. The generic migration copies the same amount of data. Only when the
flag is ``true``, the API looks up the encryption of the new type. When the
flag applies, the API also does a policy check, a limit check and one more
quota reservation. The volume manager adds one key to the pool stats.


Other deployer impact
---------------------

* No new configuration option. Operators can set or override the capability
  for a backend with the existing ``extra_capabilities`` option, for
  example::

    extra_capabilities = {"encryption_header_space_allocated": false}

  The volume manager applies it to every pool, it overrides the value of the
  driver, and ``cinder get-pools --detail`` shows it. This is useful for out
  of tree drivers that do not report the capability.

* Out of tree drivers that do not report the capability, and do not inherit
  it from an in-tree class, keep the current behaviour: no size increase and
  no early failure.

* On the in-tree backends that report ``False`` (LVM, Huawei and Everpure), a
  retype to a front-end encrypted type without the flag now stops before the
  copy with a user message, instead of failing in ``dd``. This takes effect
  after the upgrade, and the release note has an upgrade note for it.

* Rolling upgrades. The documented upgrade order is ``cinder-scheduler``,
  ``cinder-volume``, ``cinder-backup`` and ``cinder-api`` last, followed by
  ``SIGHUP`` to the services that support it.

  * The ``400`` is raised in ``cinder-api``, before it reserves quota, when
    the flag applies and its volume RPC version cap is below the new version.
    ``cinder-api`` computes the cap from the lowest version of all
    ``cinder-volume`` services when it starts, and keeps it until it is
    restarted.
  * Only some ``cinder-volume`` services are old: the cap stays below the new
    version, so retypes where the flag applies are rejected until all of them
    are upgraded and ``cinder-api`` is restarted. All other retypes work as
    today.
  * ``cinder-scheduler`` is upgraded first, so it keeps a volume RPC version
    cap below the new version until it gets ``SIGHUP`` at the end of the
    upgrade. A flagged retype that a new ``cinder-api`` accepts in this window
    stops in the scheduler with ``ServiceTooOld``, as described above, and
    nothing is created. After the ``SIGHUP`` it works.
  * If the order is not followed and an old scheduler handles a flagged
    retype, it does not pass the extra reservation on. An upgraded
    ``cinder-volume`` handles the retype like one without the flag, and the
    unused reservation expires after ``reservation_expire``.
  * In flight retypes: requests accepted before the upgrade carry no extra
    reservation. An upgraded ``cinder-volume`` handles them like retypes
    without the flag: when the destination pool reports ``False``, they stop
    before the copy with the user message, otherwise they complete as today.


Developer impact
----------------

Driver maintainers set the new class attribute
``encryption_header_space_allocated``, or report it for every pool in
``get_volume_stats()``: ``True`` if the driver allocates the header in
addition to the volume size (like RBD), ``False`` only if every volume is
created with exactly the requested size and os-brick formats LUKS inside it
(like LVM), with the evidence that the audit above asks for. Drivers that do
not set it keep the current behaviour.


Implementation
==============

Assignee(s)
-----------

Primary assignee:
  janwasilewski

Other contributors:
  None

Work Items
----------

* Cinder: new microversion and ``os-retype`` schema, policy and size checks,
  API reservation, ``request_spec`` and volume RPC version, ``ServiceTooOld``
  handling in the scheduler, manager decision in ``retype()``, rollback on
  all exit paths with the project of the volume, user message, capability
  class attribute and per pool stats, ``volume.resize.end`` notification. The
  existing change [2]_ will be reworked for this.

* Set ``encryption_header_space_allocated`` on the in-tree drivers that the
  audit lists as ``True`` or ``False``.

* api-ref, microversion history and policy documentation.

* python-cinderclient, python-openstackclient and openstacksdk support.

* cinder-tempest-plugin: scenario test for the retype with the flag.


Dependencies
============

* The snapshot aware retype [3]_ also changes the ``os-retype`` action and
  ``VolumeAPI.retype()``. That spec rejects encrypted destination types when
  snapshots are included, so the two options are not used together, and the
  snapshot check in ``retype()`` stays as it is for retypes to an encrypted
  type.

* Other changes in review, for example 986740 and 1000900, also take new
  microversions or volume RPC versions. No merge order is assumed: each
  change takes the next free numbers when it merges.


Testing
=======

* Unit tests for the API (flag, microversion, schema, policy, size limits,
  quota, ``400``, ``403`` and ``413``, rollback when the extra reservation
  fails), the scheduler (extra reservation passed on, ``ServiceTooOld`` when
  the version cap is too low, rollback), the RPC changes, the volume manager
  (the three conditions, size increase, the three capability values, rollback
  on every exit path with the project of the volume, user message,
  notifications) and the stats (the class attribute and
  ``extra_capabilities`` reach every pool of a driver that reports pools).

* cinder-tempest-plugin: create a volume from an image, retype it to an
  encrypted type with ``allow_size_increase``, check that the size grew by
  1 GB, boot an instance from it and check that it starts. The
  ``cinder-tempest-plugin-lvm-lio-barbican`` job uses LVM with front-end
  encryption, which is the affected case.

* The previous change [2]_ was tested on a 2024.2 deployment with a Huawei
  iSCSI backend and LUKS1 front-end encryption: 30 cycles of retype to the
  encrypted type, boot, retype back and boot, with size and quota checks.


Documentation Impact
====================

* api-ref: new ``allow_size_increase`` parameter of the ``os-retype`` action.
  The paragraph that says a retype of an unencrypted volume to the same size
  encrypted volume "will most likely fail" is rewritten in the v3 api-ref, and
  in the v2 api-ref, which is still published.

* The same warning in the volume encryption configuration guide and in the
  contributor migration documentation is rewritten: a retype of an unencrypted
  volume to an encrypted type may need the size increase, how to request it,
  and how to set the capability with ``extra_capabilities``.

* Release note, with an upgrade note that names the in-tree drivers that
  report ``False`` (LVM, Huawei iSCSI and FC, Everpure iSCSI, FC and NVMe): a
  retype of an available volume to a front-end encrypted type without
  ``allow_size_increase`` now stops before the copy with a user message.
  Operators can change the value with ``extra_capabilities``.


References
==========

* Bug 1687880: https://bugs.launchpad.net/cinder/+bug/1687880

* Bug 1925818: https://bugs.launchpad.net/cinder/+bug/1925818

* Cinder meeting on 2026-10-21, where it was agreed that the new microversion
  needs a spec:
  https://meetings.opendev.org/meetings/cinder/2026/cinder.2026-10-21-14.05.log.html

.. [1] Avoiding out of space issue in LVM when migrating encrypted volumes:
   https://review.opendev.org/c/openstack/cinder/+/682339

.. [2] Grow destination when retyping to encrypted type:
   https://review.opendev.org/c/openstack/cinder/+/1010230

.. [3] Retype volume with migration including snapshots:
   https://review.opendev.org/c/openstack/cinder-specs/+/989322

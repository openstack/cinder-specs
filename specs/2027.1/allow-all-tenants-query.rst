..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

=========================================
Allow all_tenants query to non-admin role
=========================================

https://blueprints.launchpad.net/cinder/+spec/allow-all-tenants-query

An operator cannot give a role read access to every project without also
making that role an administrator. This spec adds one policy per resource that
decides whether a list can span every project. Each policy defaults to
``is_admin:True``, the check the API layer makes today, so who can read across
projects does not change until a deployer grants a policy.

Problem description
===================

A reader role can pass ``volume:get_all``. Whether the list spans every project
is a separate decision, and no policy controls it. The API layer takes the
cross-project branch only when ``context.is_admin`` is true, and the DB listers
carry ``@require_admin_context``. For any other caller the filter validators
remove ``all_tenants`` on most resources without an error, because
``python-cinderclient`` sends ``all_tenants=1`` on every lookup by name
(bug 1917574).

The only workaround is to add the role to ``context_is_admin``. The role then
passes every ``is_admin:True`` check, including all of ``rule:admin_api``. With
``enforce_new_defaults=false`` it can delete resources in other projects.

Launchpad bug 1522264 reported this in 2015. Nova answers the same question
with a policy, ``os_compute_api:servers:index:get_all_tenants``.

Use Cases
=========

As a deployer, I want an auditor role that can list the volumes, snapshots and
backups of every project and cannot change any of them.

As a deployer, I want a monitoring account to count and summarize volumes
across projects without holding an admin token.

Proposed change
===============

Add these policies, each defaulting to ``is_admin:True``:

* ``volume:get_all:all_tenants``
* ``volume:get_all_snapshots:all_tenants``
* ``backup:get_all:all_tenants``
* ``volume:get_all_transfers:all_tenants``
* ``group:get_all:all_tenants``, which also covers consistency groups
* ``group:get_all_group_snapshots:all_tenants``
* ``volume:attachment_get_all:all_tenants``

Add ``RequestContext.read_scope(resource, filters)``. Every list, count and
summary site calls it in place of its ``context.is_admin`` check. The method
removes ``all_tenants`` from ``filters``, then decides the scope:

* A user who does not pass the resource's policy gets its own project.
* A user who passes the policy and sends a true value gets an elevated copy of
  the context, and the site reads every project with that copy.
* A user who passes the policy and sends a false value gets its own project.

A value that is not one of the API's `valid boolean values`_, or a repeated
``all_tenants``, returns HTTP 400 to every user. Today these values and a
false value give different results by resource. Those are bugs 2174795,
2174796 and 2174799, which are fixed separately, and this spec builds on the
fixes.

.. _valid boolean values: https://docs.openstack.org/api-ref/block-storage/v3/#valid-boolean-values

The DB layer does not change. The listers keep ``@require_admin_context``, so
a list path that skips ``read_scope()`` fails with ``AdminRequired``.
``context.is_admin`` of the caller does not change.

Show only looks in the caller's project today, so a reader that may list
every project would see another project's volume in the list and then get a
404 when it shows it. Show gets a fallback for volumes, snapshots and backups
only. If the project-scoped lookup returns not found and the caller is not an
admin but passes the resource's ``all_tenants`` policy, the controller reads
that one row across projects.

The fallback checks the list policy and the ``all_tenants`` policy. It does not
check ``volume:get``, ``volume:get_snapshot`` or ``backup:get`` against the row
it returns. A denial by one of those policies on the caller's own row keeps
today's status, a 404 for a volume and a 403 for a snapshot or backup.
``volume_api.get()``, ``get_snapshot()`` and ``backup_api.get()`` stay project
scoped, because write paths fetch their target through them.

A volume view shows the consistency group alias only when the user can read
the group. Otherwise a cross-project list would fail with HTTP 404 on the
first volume whose group is in another project.

The work lands in two changes. The first covers volumes, snapshots and backups
and is up for review as `change 1012421`_. The second covers transfers, groups,
group snapshots and attachments, without the show fallback.

This spec does not add a persona, does not change any default for a write, and
does not change ``context_is_admin``.

.. _change 1012421: https://review.opendev.org/c/openstack/cinder/+/1012421

Alternatives
------------

Remove ``@require_admin_context`` from the DB listers.
  A site that missed the policy check would then return every project's rows
  to any user.

Keep today's result for a value that is not a boolean.
  Today that result differs by resource (bug 2174796), and a user who passes
  the policy and sends ``all_tenants=fasle`` to groups would read every
  project.

Default the policies to ``rule:admin_api``.
  The rule differs from today's check in a deployment that overrode
  ``admin_api`` or ``context_is_admin`` without the other. Such a deployment
  would see a wider or narrower read at upgrade.

Use one policy for all resources.
  An operator could not grant volumes without backups.

Return HTTP 403 to a caller the policy denies.
  This breaks ``cinder show <name>`` for every non-admin (bug 1917574).

Widen ``volume_api.get()`` and the other getters.
  With ``enforce_new_defaults=false``, ``backup:create`` falls back to a rule
  with an empty check string, so a granted reader could copy another project's
  data into its own.

Data model impact
-----------------

None.

REST API impact
---------------

No new method, parameter or response field. The request and response schemas
do not change. Hence, this change does not require a new microversion.

A cross-project attachment list returns ``connection_info`` as null in every
row to a user who is not an admin, the user's own attachments included.

With a policy granted, the list and detail methods of the seven resources and
of consistency groups return other projects' resources to a user who passes
the policy. So do ``GET /volumes/summary`` and the show methods of volumes,
snapshots and backups. ``with_count`` returns the number of resources the list
matches before pagination is applied.

Until a deployer grants a policy, results change only through the fixes for
bugs 2174795, 2174796, 2174798 and 2174799.

Security impact
---------------

This change creates a new way to read data across projects, and a deployer has
to turn it on.

The elevated copy from ``read_scope()`` goes only to the DB read. The list and
show paths do not save the objects. A future site that called ``save()`` on
one, or passed it to a write path, would run that write as an admin. The unit
tests check that ``read_scope()`` leaves the caller's context unchanged and
that the DB listers still raise ``AdminRequired``.

A user who passes the policy sees what the detail view shows a project member,
for every project. For volumes that includes ``user_id``, ``encryption_key_id``
and image metadata. The exception is ``connection_info``, which can hold driver
credentials such as a CHAP password. Attributes and actions that have their own
policy stay decided by that policy.

A user who passes the policy can sort another project's rows by a column the
views do not show, such as ``provider_auth``. This returns no values, and a
project member can already do it within its own project.

Active/Active HA impact
-----------------------

None.

Notifications impact
--------------------

None.

Other end user impact
---------------------

``python-cinderclient`` and ``openstackclient`` need no change. A user who
passes the policy and ``--all-projects`` gets the wider list, and name lookups
by ``python-cinderclient`` span every project. ``openstacksdk`` drops the
parameter on transfer requests and consistency groups, so those commands need
an SDK fix.

``openstack volume group list``, ``volume group snapshot list`` and ``volume
attachment list`` send ``all_tenants=False`` without ``--all-projects``, and
``cinder consisgroup-list`` sends ``all_tenants=0``. After the fix for bug
2174799, an admin who runs one gets their own project.

Performance Impact
------------------

A request that carries ``all_tenants`` adds one policy check. A show that finds
nothing adds one policy check and, for a user who passes the policy, one
list query.

Other deployer impact
---------------------

A deployer who added a read-only role to ``context_is_admin`` as a workaround
can remove it and grant the new policies in the usual way. The user must also
pass the list policy of the resource. The ``*_project_attribute`` policies,
such as ``backup:backup_project_attribute`` and
``volume_extension:volume_tenant_attribute``, decide whether the user sees the
owner of each row, so an auditor will usually need them too.

From microversion 3.31, ``project_id`` returns HTTP 400 to a user who is not an
admin unless the deployer adds it to the resource's entry in
``resource_filters.json``. With that entry, the user can narrow a
cross-project list of volumes, snapshots or backups to one project, and
volumes apply it at every microversion. Below 3.31, snapshots, backups and
attachments ignore ``project_id``. Groups apply it below 3.31 and group
snapshots at 3.29 and 3.30. Transfers and consistency groups apply it at every
microversion.

Developer impact
----------------

A new list site that supports ``all_tenants`` must call ``read_scope()`` and
add its policy to ``cinder.policies.ALL_TENANTS_POLICIES``.

Implementation
==============

Assignee(s)
-----------

Primary assignee:
  pungrumpy

Other contributors:
  None

Work Items
----------

* Volumes, snapshots and backups: `change 1012421`_.
* Transfers, groups, group snapshots and attachments: `change 1015967`_.
* Fixes for bugs 2174795, 2174796, 2174798 and 2174799.
* Tests for ``all_tenants`` in ``cinder-tempest-plugin``, see Testing.

Dependencies
============

The fixes for bugs 2174795, 2174796, 2174798 and 2174799 merge first. Merging
change 1012421 also waits on progress on the open secure RBAC tempest tests
(rosmaita, channel log 2026-11-04). These are the reader tests for volumes,
snapshots and backups in ``cinder_tempest_plugin/rbac/v3/``. `Change 1014269`_
removes their skips, and they pass on master in
``cinder-tempest-plugin-protection-functional``.

.. _change 1015967: https://review.opendev.org/c/openstack/cinder/+/1015967
.. _Change 1014269: https://review.opendev.org/c/openstack/cinder-tempest-plugin/+/1014269

Testing
=======

Unit tests in ``cinder/tests/unit/policies/test_all_tenants.py`` cover the
list, count and show paths of volumes, snapshots and backups and the summary
path of volumes, with the policy granted and denied. The second change adds
the list path of the other four resources. The tests run with
``enforce_new_defaults`` both true and false.

A new module in ``cinder_tempest_plugin/rbac/v3/`` creates a volume, a
snapshot and a backup as ``project_alt_member``. It then lists each with
``all_tenants=1`` and shows each by id. ``project_admin`` sees them.
``project_member`` and ``project_reader`` get HTTP 200 with their own project
from the list and HTTP 404 from the show.

The module runs with default policy in
``cinder-tempest-plugin-protection-functional``. It also passes on master, so
it catches a regression and does not prove the feature. Passing the policy
needs a policy override, which the unit tests cover. No tempest job is planned
for it.

Documentation Impact
====================

``doc/source/configuration/block-storage/policy-personas.rst`` gets a section
on reading across projects. The ``all-tenants`` parameter in
``api-ref/source/v3/parameters.yaml`` names the new policies.

References
==========

* `Bug 1522264 <https://bugs.launchpad.net/cinder/+bug/1522264>`_, policy
  ignored for get_all and get volume(s)
* `Bug 1917574 <https://bugs.launchpad.net/cinder/+bug/1917574>`_, the silent
  drop of ``all_tenants``
* `Bug 2174795 <https://bugs.launchpad.net/cinder/+bug/2174795>`_, repeated
  ``all_tenants``
* `Bug 2174796 <https://bugs.launchpad.net/cinder/+bug/2174796>`_, a value that
  is not a boolean
* `Bug 2174798 <https://bugs.launchpad.net/cinder/+bug/2174798>`_,
  ``with_count`` with a false value
* `Bug 2174799 <https://bugs.launchpad.net/cinder/+bug/2174799>`_, a false
  value for an admin
* `Cinder meeting log, 2026-11-04
  <https://meetings.opendev.org/meetings/cinder/2026/cinder.2026-11-04-14.01.log.html>`_
* `Channel log, 2026-11-04
  <https://meetings.opendev.org/irclogs/%23openstack-cinder/%23openstack-cinder.2026-11-04.log.html>`_

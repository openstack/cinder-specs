..
 This work is licensed under a Creative Commons Attribution 3.0 Unported
 License.

 http://creativecommons.org/licenses/by/3.0/legalcode

========================================
Incremental Backup with CBT
========================================

Cinder's incremental backup functionality currently reads the full volume and
relies on chunk-level SHA256 hashing to detect changes when backing up to
Swift, S3, GCS, and other backup targets. This approach requires scanning
the entire volume even when only a small portion has changed.

This specification proposes introducing **Changed Block Tracking (CBT)**
optimization for backup drivers, leveraging native CBT capabilities from
storage backends through a backend-agnostic driver interface. Ceph RBD
(via ``diff_iterate()``) is used as the example throughout this document,
but the interface itself does not assume any particular backend; see
Proposed change for a second, non-Ceph reference implementation.

The primary use case is large volumes with sparse changes, where scanning the
entire multi-terabyte volume is significantly more time-consuming than
leveraging the storage system's native CBT API to identify specific changed
ranges.

Note that the existing ``CephBackupDriver`` implements CBT optimization for
Ceph→Ceph backups using ``rbd export-diff/import-diff``, but this is tightly
coupled to both Ceph source and Ceph target. This specification focuses on
enabling CBT optimization for backups to general backup targets (Swift, S3,
etc.).


Problem description
===================

Current incremental backups read the entire volume and compute SHA256 hashes
for each chunk. For large volumes with sparse changes (e.g., < 5% changed),
this results in:

* **High I/O overhead**: Reading the entire volume even when very little has
  changed
* **CPU overhead**: SHA256 hashing of the entire volume consumes significant
  resources
* **Backup window increase**: Full scans make backups slow, especially for
  multi-terabyte volumes

Many storage backends provide native CBT APIs (e.g., Ceph ``diff_iterate()``)
that can efficiently list changed blocks between snapshots. The existing
``CephBackupDriver`` uses such APIs, but only for Ceph→Ceph backups.

For most deployments, volumes are backed up to separate storage (Swift, S3,
NFS) where CBT optimization is not available.

CBT involves two roles that are easy to conflate: a *volume* backend
**provides** CBT by creating reference snapshots and returning changed
extents, while the configured *backup* driver **consumes** them. Support on
one side does not imply the other — the Ceph RBD volume driver can provide
CBT, but ``CephBackupDriver`` is non-chunked and never consumes it.


Use Cases
=========

1. **Ceph RBD volume + Swift backup target**

   Use Ceph's native ``rbd diff_iterate()`` API to identify changed blocks
   between snapshots and backup only those blocks to Swift.

2. **Large volume backup optimization**

   For multi-terabyte volumes with minimal changes, reduce backup windows
   by reading only changed data instead of scanning the entire volume.


Proposed change
===============

This specification extends backup drivers to leverage CBT
capabilities from ``volume_file``. The optimization is implemented as an
optional enhancement with automatic fallback to the current chunk-based
hashing approach.

**Key aspects**:

* **CBT**: Utilize CBT capabilities from the source volume backend
  exposed through ``volume_file``
* **chunkeddriver extension**: CBT detection and coordination logic is
  implemented in ``chunkeddriver.py``, enabling all backup drivers
  (Swift, S3, GCS, NFS, etc.) to benefit without per-driver changes
* **Automatic fallback**: If CBT is unavailable or fails, fall back to full
  scan
* **Sparse extent handling**: every reported extent is a contiguous run
  of changed units and must be shipped; drivers never report unchanged
  regions. ``exists`` is ``True`` for all such extents, including a
  change from data to zero. A driver *may* additionally report
  never-written holes as ``exists=False`` (they read as zero and the
  consumer skips them), but omitting them is equivalent and is what all
  reference drivers do. Any byte range not covered by a backed-up extent
  may be left untouched when restoring to a newly created target volume,
  because a new volume is initialized to zero. When restoring a sparse
  full backup onto a pre-existing volume, the implementation explicitly
  zero-fills all uncovered ranges (via ``_zero_fill_uncovered``) so that
  stale data already present on the target is not retained
* **Backend-agnostic interface**: the three CBT driver methods are not
  Ceph-specific. Reference implementations were developed alongside the
  framework to confirm this: the LVM driver (thin-provisioned volumes),
  a storage array backend (Pure Storage FlashArray, via its
  ``volumes/diff`` REST API), and a backend-agnostic fake reference
  driver intended as a worked example for vendors (see References).
  Ceph RBD is used only as the narrative example throughout this
  document; it is not one of those reference implementations, and its
  driver support is proposed separately (see References). Any volume
  driver can add CBT support by setting ``SUPPORTS_CBT`` and implementing
  the three methods.

**CBT Interface**:

Volume drivers implement three methods. CBT support as a whole is
optional — a driver opts in by setting the ``SUPPORTS_CBT`` class
attribute to ``True`` (the base class defaults it to ``False``, in the
style of ``SUPPORTS_ACTIVE_ACTIVE``), and a driver that sets it must
implement all three methods. The base class in ``cinder/volume/driver.py``
stubs each method to a no-op returning ``None`` so that an unmodified
driver behaves exactly as it does today.

* ``create_cbt_snapshot(volume, snapshot)``: create a backend reference
  snapshot of ``volume``. ``snapshot`` is only a name hint; no Cinder
  snapshot object is involved. The driver may name the backend snapshot
  as it likes and returns its backend identifier, in the same form an
  ordinary snapshot carries in ``provider_id``, or ``None`` if it could
  not be established.
* ``get_cbt_extents(volume, from_snapshot, to_snapshot)``: return the list
  of changed extents between two *already existing* reference snapshots.
  ``from_snapshot`` and ``to_snapshot`` are backend snapshot identifiers,
  not Cinder snapshot UUIDs: what ``create_cbt_snapshot()`` returned, or
  an ordinary snapshot's ``provider_id``.
  This call is **side-effect-free** — it only diffs, it never creates or
  deletes a snapshot — so the same contract can be reused by other callers
  (e.g. a future REST API for changed-block queries) without those callers
  needing to manage snapshot lifecycle. ``from_snapshot`` may be ``None``,
  meaning "diff against an empty volume": the returned extents are then
  every region of ``to_snapshot`` that has ever been written, i.e. the
  volume's allocation map. This lets a full backup be sparse too — only
  the written regions need to be read and stored, the same as for an
  incremental — without a separate API. If the diff cannot be computed
  (the snapshot is missing, the backend call fails, etc.), return
  ``None`` rather than a partial result — see Driver Responsibilities
  below for the full set of failure-handling rules shared by all three
  methods.
* ``delete_cbt_snapshot(volume, snapshot)``: removal of a reference
  snapshot that is no longer needed, given the backend identifier
  ``create_cbt_snapshot()`` returned. An already-absent snapshot is
  success; any other failure raises so ``cinder-volume`` can log and
  report it, but the backup itself never fails over cleanup. The driver
  ties the identifier to ``volume`` before deleting it (see Driver
  Responsibilities).

``cinder/backup/manager.py`` drives all three, plus a fourth method
``supports_cbt(volume)``, via RPC through ``cinder/volume/manager.py``,
which delegates to the volume driver. ``supports_cbt()`` returns the
driver's ``SUPPORTS_CBT`` attribute; a driver that sets it must implement
the three methods. ``cinder-volume`` logs one warning at start-up if the
attribute and the overridden methods disagree, so a half-implemented
driver is visible in the log without anything failing. The diff result is
wrapped in a ``CBTVolumeFileWrapper`` and passed to
``chunkeddriver.py``, which detects the presence of ``get_cbt_extents()``
on the wrapper and uses the CBT path when available.

These four methods are added to ``cinder-volume``'s RPC API at the next
available ``cinder-volume`` RPC version, and each client call is guarded
with ``@rpc.assert_min_rpc_version`` for that version. This means a
``cinder-backup`` service that has already been upgraded, while talking to
a not-yet-upgraded ``cinder-volume`` service, gets a clean version
mismatch rather than an RPC error, and the backup manager treats it the
same as ``supports_cbt()`` returning ``False`` — falling back to the
existing SHA-diff incremental path with no user impact.

**For Ceph RBD** (``cinder/volume/drivers/rbd.py``), the driver sets
``SUPPORTS_CBT`` and maps the three methods onto ``create_snap()``,
``remove_snap()`` (an already-absent snapshot is success) and
``diff_iterate()``, run on the image opened at ``to_snapshot`` against
``from_snapshot``; ``from_snapshot=None`` already gives the allocation map,
with no special casing. Each extent is a dict ``{offset, length, exists}``
in bytes, not tied to any block size: a backend reports at its own
tracking granularity and merges adjacent changed units into one extent.
In allocation-map mode never-written holes are omitted. In incremental
mode a range ``diff_iterate()`` reports as no longer existing is a
data-to-zero change (a guest discard between the two snapshots) and is
reported with ``exists=True``, so it is shipped and restores as zeros. As
in every CBT driver, the result is clipped to the requested
``offset``/``length``/``marker``/``limit`` window by the shared
``volume_utils.window_cbt_page`` helper.

**Other backends, confirming the interface generalizes**: the reference
implementations developed alongside the framework implement the same
three methods on top of their own native APIs instead of RBD's. The LVM
driver implements them for thin-provisioned volumes, and a storage array
driver (Pure Storage FlashArray) maps ``create_cbt_snapshot()``
and ``delete_cbt_snapshot()`` to the array's snapshot create/delete
calls, and ``get_cbt_extents()`` to the array's own diff API (for
FlashArray, ``volumes/diff``, called with the two reference snapshot
names and a block size), which likewise returns a list of changed
``(offset, length)`` extents that the driver converts into the same
``{offset, length, exists}`` shape. A backend-agnostic fake reference
driver provides a minimal worked example for vendors. No part of the
interface assumes RBD.

**File-based (NFS/RemoteFS) backends**: the "backend-agnostic" claim above is
about the address space, not about how a backend stores the volume. A driver
that exposes a file as a block device returns the same
``{offset, length, exists}`` extents, with ``offset`` in the volume's own
address space rather than the backing file's (see Driver Responsibilities).
That mapping is trivial for a raw file and is not for a qcow2 backing chain,
so a driver that cannot perform the translation must simply leave the three
methods unimplemented; the base class stubs then keep the backup on today's
path. No NFS reference implementation is included here, and evaluating one
is left to future work.

**Consistency requirement**: the reference implementations compute their
diff against backend *snapshots*, while the backup itself reads the
*attached device*. This is only correct if the source does not change
between when the reference snapshots are taken and when the backup
finishes reading — which Cinder's snapshot-based backup of in-use volumes
already guarantees. Any future driver implementing these methods must
preserve this property.

**Backup flow** (``cinder/backup/manager.py`` and ``chunkeddriver.py``):
with the source device attached, the backup manager

1. checks ``supports_cbt()`` first. If the volume's driver does not
   support CBT, the configured backup driver is not a
   ``ChunkedBackupDriver``, or the backup is an incremental whose parent
   has no reference point, nothing below happens and the backup runs as
   today;
2. establishes this backup's reference point -- ``create_cbt_snapshot()``
   for a detached volume, the adopted temporary snapshot for an in-use
   one -- and records it on the backup immediately (see Reference Point
   Management);
3. fetches the diff against the parent's reference point with
   ``get_cbt_extents()`` (the allocation map, ``from_snapshot=None``, for
   a backup without a parent) in pages of at most 10000 extents (about
   600 KB serialized), using the same ``marker``/``limit`` window as the
   REST action, and concatenates the pages before the copy starts;
4. wraps the device in a ``CBTVolumeFileWrapper`` carrying that list.
   ``chunkeddriver.py`` detects ``get_cbt_extents()`` on the wrapper and,
   instead of its sequential read-and-hash loop, seeks to each extent and
   reads and stores only that range, writing no SHA256 file. Extents with
   ``exists=False`` are never-written holes and are skipped;
5. records the final reference point in ``cbt_metadata``; and
6. on success retires the parent's reference point, which the new one
   supersedes.

::

    cinder-backup                                      cinder-volume
    BackupManager.continue_backup()                    VolumeManager -> driver
    ===============================                    =======================

    +---------------------------+
    | device attached, opened   |
    | as device_file            |
    +-------------+-------------+
                  |
                  v
    +---------------------------+     supports_cbt()   +------------------+
    | CBT possible?             |--------------------->| driver.          |
    | driver supports CBT,      |<---------------------|   SUPPORTS_CBT   |
    | chunked backup driver,    |     True / False     +------------------+
    | parent has a reference    |
    | point (or no parent)      |
    +------+-------------+------+
           | no          | yes
           v             v
    +-------------+  +-----------------------------+      create_cbt_snapshot()
    | today's path|  | establish reference point   |----->+------------------+
    | tpool.Proxy |  | detached: create_cbt_snap   |      | backend snapshot |
    | (device)    |  | in-use: adopt the temp snap |<-----| -> identifier    |
    +------+------+  | record ref in cbt_metadata  |      |   (ref)          |
           |         +--------------+--------------+      +------------------+
           |                        |
           |                        v
           |         +-----------------------------+      get_cbt_extents()
           |         | fetch the diff, paged:      |----->+------------------+
           |         | parent_ref -> ref, or       |      | page of extents  |
           |         | None -> ref (allocation map)|<-----| {offset, length, |
           |         | <= 10000 extents per RPC    |      |  exists}         |
           |         +--------+-----------+--------+      +------------------+
           |                  | None      | list
           |                  v           v
           |          +-------------+  +-----------------------------+
           |          | re-bootstrap|  | CBTVolumeFileWrapper(       |
           |          | dense full  |  |   device_file, extents,     |
           |          | scan, fresh |  |   ref, backend)             |
           |          | ref, device |  +--------------+--------------+
           |          | unwrapped   |                 |
           |          +------+------+                 |
           |                 |                        |
           v                 v                        v
    +---------------------------------------------------------------------+
    | ChunkedBackupDriver.backup(backup, volume_file)   Swift/S3/GCS/NFS  |
    |                                                                     |
    | hasattr(volume_file, 'get_cbt_extents')?                            |
    |   yes: _backup_cbt(): read and store only the listed extents,       |
    |        write no SHA256 file; _save_cbt_metadata(ref) on the backup  |
    |   no:  today's path: full read, or SHA256 comparison against the    |
    |        parent backup's SHA256 file                                  |
    +----------------------------------+----------------------------------+
                                       |
                                       v
                         +-------------+-------------+    delete_cbt_snapshot()
                         | after backup():           |---->+------------------+
                         | success: delete the       |     | backend snapshot |
                         |   parent's reference      |     | removed          |
                         | error/cancel: delete ref  |     +------------------+
                         | adopted snapshot: via the |
                         | snapshot API instead      |
                         +---------------------------+

If no diff can be obtained, the device is passed through unwrapped and
the existing path reads it (see Fallback Behavior).

**Reference Point Management**:

A reference point is created on the source volume (or, for an in-use
volume, adopted) at the *start* of a backup and recorded in the backup's
metadata immediately, so its identifier is on the backup record from the
outset and a backup that is aborted still names it for cleanup. It
serves as the reference point for the next incremental backup.
References are established only for full backups and CBT incrementals,
never on a SHA-diff incremental: an incremental whose parent has no
reference point uses the SHA-diff path as today, and the chain moves to
CBT at its next full backup. ``supports_cbt()`` is the first check,
before any reference is created or adopted, so references exist only on a
backend whose driver sets ``SUPPORTS_CBT``. With a non-chunked backup
driver the path is never entered and no reference point is created at
all, since nothing would ever consume it.

A reference point is likewise released when the volume it belongs to is
deleted or unmanaged, since nothing could consume it afterwards either
(see Volume lifecycle under Implementation Approach).

A reference point is deliberately not a Cinder snapshot. On the
backend it is the same kind of object ``create_snapshot()`` makes (an
RBD snap, a thin-LVM snapshot LV, an array snapshot); the difference is
entirely Cinder's bookkeeping. A live chain always carries one
reference, until the next successful backup supersedes it, its backup
is deleted, or the volume goes. As a Cinder snapshot it would be listed
to the user for the life of the chain, be deletable by the user (which
costs the next backup its CBT path), and, if it were made undeletable,
block volume delete, unmanage and migrate through the dependent-snapshot
check. Its owner is the backup, so the backup record is where it is
tracked: no new table, no new API and no quota handling, and the same
idea the Ceph backup driver has used for years with its backend-only
``backup.<id>.snap.<ts>`` RBD snapshots, which this spec generalises
while recording the identifier instead of discovering it by name
pattern. The one exception is the in-use volume, whose temporary backup
snapshot is adopted as the reference (see Snapshot lifecycle); it stays
a Cinder snapshot, owned by Cinder rather than the user, and is handled
as described under Volume lifecycle.

**Fallback Behavior**:

CBT is skipped, and the backup reads data by another method, in three
distinct situations:

* The configured backup driver is not a ``ChunkedBackupDriver`` — the CBT
  path is not entered, and no reference snapshot is created or adopted.
* The parent backup has no reference point at all (e.g. it predates CBT,
  or CBT was never enabled for that chain) — the existing SHA-diff
  incremental approach is used, as today, and no reference snapshot is
  created; the chain moves to CBT at its next full backup.
* The parent backup has a reference point, but the CBT diff can't be
  computed against it (e.g. the reference snapshot was removed
  out-of-band, or the backend API call failed) — a one-off *dense* full
  scan is performed *and* a fresh reference snapshot is created and
  recorded, so the next backup can resume CBT.

The three cases above all assume a CBT-capable backend. When the volume's
driver does not set ``SUPPORTS_CBT``, or ``cinder-volume`` is still on an
older RPC version, no reference snapshot is created or adopted at all and
the backup runs exactly as today.

In all three cases there is no user impact; a recovering chain pays the
cost of reading the full volume once, and a chain without a reference
point keeps today's SHA-diff cost until its next full backup.


Implementation Approach
-----------------------

This feature involves two sides:

* **Volume driver side** (``cinder/volume/drivers/rbd.py`` etc.): implement
  ``create_cbt_snapshot()``, ``get_cbt_extents()``, and
  ``delete_cbt_snapshot()`` using backend-native APIs. The base class
  (``cinder/volume/driver.py``) provides default stubs returning ``None``.
  ``cinder/backup/manager.py`` calls these via RPC and wraps ``volume_file``
  with ``CBTVolumeFileWrapper``. No changes to ``os-brick`` are required.
* **Backup driver side** (``cinder/backup/chunkeddriver.py``): detect the
  presence of ``get_cbt_extents`` on ``volume_file`` and use CBT path
  instead of the full-scan path.

Since all backup drivers (Swift, S3, GCS, NFS) inherit from
``ChunkedBackupDriver``, adding CBT support to ``chunkeddriver.py`` benefits
all of them without per-driver changes.

**Reference Point Management**:

A reference point is a backend snapshot created via ``create_cbt_snapshot()``
on the source volume at the start of a backup. Its identifier is stored
verbatim in ``cbt_metadata.reference_snapshot`` (see Data model impact) and
passed back as ``from_snapshot`` to the next incremental backup's
``get_cbt_extents()`` call. Because the exact identifier is always read
from this metadata, there is no need to discover reference snapshots by
naming pattern.

For Ceph RBD, the reference implementation names snapshots
``backup.{backup_id}.snap.{timestamp}`` (e.g.
``backup.550e8400-e29b-41d4-a716-446655440000.snap.1746123456.789``); other
backends are free to use their own identifier scheme, since the framework
only ever treats it as an opaque string round-tripped through
``cbt_metadata``.

Snapshot lifecycle:

* **Creation**: the backup manager calls ``create_cbt_snapshot()`` to
  establish this backup's reference point *before* calling
  ``get_cbt_extents()`` to diff against the parent's reference point.
  Keeping creation and diffing as separate driver methods (rather than
  folding creation into ``get_cbt_extents()``, as the existing Ceph-to-Ceph
  backup driver does in ``CephBackupDriver._backup_rbd()``) means a backend
  with no existing snapshot-chain machinery (e.g. an array-backed driver)
  can still bootstrap its very first reference point on a full backup,
  rather than only gaining CBT after a second CBT-aware backup has run.

  The backend identifier the driver returns is written to the backup's
  ``cbt_metadata`` immediately, as a provisional record; the chunked
  driver replaces it with the final record when the backup completes.
  A backup that errors or is cancelled, or is reset to ``error`` when
  ``cinder-backup`` restarts mid-way, therefore still names the
  snapshot it created, and deleting that backup -- or the restart
  cleanup itself -- releases it like any other reference.

  For an **in-use volume** the reference is not newly created.
  ``cinder-backup`` already freezes a temporary snapshot to read a consistent
  image, and the framework **adopts** it instead of creating a second
  snapshot on the live volume: it uses the snapshot's ``provider_id`` as the
  reference identifier, records the Cinder snapshot ID, and clears
  ``temp_snapshot_id`` so temp cleanup does not delete it. That clearing must
  happen only *after* the reference is durably recorded, or an interrupted
  backup leaks the snapshot.

  A reference therefore has one of two provenances, driver-created or
  adopted, and the framework tracks which because cleanup differs. A
  user-supplied source snapshot is neither and is never used as a reference.

  An adopted reference is a Cinder snapshot that Cinder itself created,
  and it keeps ``use_quota=False`` (no user-created snapshot has that).
  It is the backup's own temporary snapshot living longer: the user did
  not ask for it and should not need snapshot quota to take a backup.
  Charging it would make a backup fail, or quietly lose CBT, whenever the
  snapshot quota is exhausted, while the chain's space is already
  accounted on the backup quota it consumes. It also keeps parity with a
  driver-created reference on a detached volume, which has no Cinder
  object and is invisible to quota either way. It stays listed and the
  user may delete it, which only costs the next backup one dense full
  read. It is identified by the backup record
  (``reference_snapshot_cinder_id``), not by ``use_quota`` alone (a
  failed revert's recovery snapshot has that too); before releasing it,
  ``cinder-volume`` additionally checks that the snapshot belongs to the
  volume and has ``use_quota=False``. It is released with the volume
  (see Volume lifecycle).

* **Cleanup**: the backup manager, not the volume driver, decides which
  reference snapshot to remove after each backup attempt, in backend-neutral
  terms. Cinder incremental chains are linear, so at any point only two
  reference snapshots can be relevant: the parent's (about to be superseded)
  and the one established for this backup. Exactly one of them is removed:

  * **On success**: the parent's reference snapshot is now superseded by
    the one just established, and has no other consumer, so it is deleted.
  * **On cancellation or error**: the snapshot established for this
    backup is no longer needed, so it is deleted using its provisional
    metadata record; the parent's reference snapshot is left untouched
    since it is still needed by the next retry.

  Which *call* removes it depends on provenance: a driver-created reference
  goes through ``delete_cbt_snapshot()``, an adopted one is a Cinder
  snapshot object and goes through the snapshot API. A driver-created
  reference has no Cinder snapshot object, so there is nothing for that
  API to delete; ``delete_cbt_snapshot()`` takes the backend identifier
  instead. A user-supplied source snapshot is never removed by CBT
  cleanup.

  ``delete_cbt_snapshot()`` treats an already-absent snapshot as success;
  any other failure raises so ``cinder-volume`` can report it, but it
  must not fail the backup itself — cleanup is best-effort, logged at
  ``LOG.warning`` if it fails. A backend driver may
  still map this onto its own internal retention mechanism (e.g. Ceph RBD
  snapshot housekeeping), but the framework contract itself does not
  depend on any backend-specific configuration option.

* **Volume lifecycle**: deleting, unmanaging or migrating a volume
  releases every reference its backups still hold, before the driver
  acts; none of them blocks the operation. Refusing instead would block
  it on an object the user cannot see and could clear only by deleting
  the backups that hold it. A driver-created reference is a
  backend-only object: it is invisible to the dependent-snapshot check
  that guards volume delete, unmanage and migrate, and its only
  consumer is the next incremental backup of the same volume (restore
  never reads it). Once the volume is deleted or unmanaged no further
  backup of that volume can be taken, so the reference has no remaining
  consumer. Outside a backup attempt the decision thus passes from the
  backup manager to the volume manager; it never rests with the driver:

  * ``cinder-volume`` releases every driver-created reference recorded
    on the volume's backups -- the ``reference_snapshot`` of each backup
    of the volume whose ``cbt_metadata`` carries no
    ``reference_snapshot_cinder_id`` -- by calling the driver's
    ``delete_cbt_snapshot()`` in-process, *before* ``delete_volume()``
    or ``unmanage()``. The order matters: once a volume leaves Cinder
    its backend name is no longer Cinder's. A driver may rename the
    backend volume on unmanage or on a later manage, and a backend may
    rename the volume's snapshots with it, after which the recorded
    identifier names nothing on the backend and no later release
    through the backup record can find it. The same release runs for a
    cascade delete, for a group delete, for a generic migration on the
    source volume before the source and destination records are
    swapped (the source is deleted afterwards under the destination's
    id, where no backup would be found), and before a driver-assisted
    migration, whose driver may delete or rename the source itself.
    All backups of the volume are walked, not only the latest: every
    full backup starts a new chain whose tip holds a live reference of
    its own.
  * An adopted reference -- the temporary snapshot of an in-use volume
    -- is a snapshot whose id a backup of the volume records as
    ``reference_snapshot_cinder_id``. Only those are left out of the
    dependent-snapshot checks and deleted by ``cinder-volume`` in the
    same step, so an in-use volume with a backup chain can still be
    deleted, unmanaged, migrated or retyped. Any other snapshot,
    including a failed revert's recovery snapshot, blocks as before.
  * On revert, the latest-snapshot check ignores recorded adopted
    references, and ``cinder-volume`` releases the volume's references
    right before the driver reverts (never the revert target), since
    the old reference no longer describes the volume. The next backup
    reads the whole volume once, stays incremental, and records a fresh
    reference.
  * After a migration the next backup finds no reference on the new
    backend and re-bootstraps with a dense full read while keeping its
    parent (see Fallback Behavior); if the new backend does not support
    CBT at all, that backup is promoted to a full backup with a SHA256
    file and the chain continues on the existing path.
  * The release is best-effort, like every other reference cleanup: a
    failure is logged at ``LOG.warning`` and never fails or blocks the
    operation. A reference that survives (for example because the
    backend was unreachable) is still released when its owning backup
    is deleted, because the backup manager resolves soft-deleted volume
    rows for exactly that purpose, or by the operator tooling described
    under Other deployer impact. The backup records themselves are not
    modified and the chain stays fully restorable.
  * On successful cleanup, an unmanaged volume carries no Cinder-owned
    reference snapshots, and whoever takes the backend volume over does
    not inherit objects that only Cinder could account for.

**Fallback Behavior**:

Distinct fallback situations are recognized separately, since collapsing them
into a single "full scan" would permanently degrade a chain that loses its
reference snapshot.

One invariant governs all of them: **a sparse allocation-map backup is only
permitted when the backup has no** ``parent_id``. A backup that keeps a
parent is layered on the parent chain at restore, so any region the sparse
map omits keeps whatever the parent wrote there — including regions
deallocated since the parent by guest ``fstrim``/discard. That is silent
corruption, so a backup with a parent must ship every block.

* **Backup driver is not chunked**: the CBT path is not entered at all. No
  reference snapshot is created or adopted, and the backup proceeds exactly
  as it does today.
* **No parent backup** (a true first backup): if the driver supports CBT,
  create a reference snapshot and attempt
  ``get_cbt_extents(volume, None, to_snapshot)`` to get the volume's
  allocation map, making this full backup sparse (only written extents
  are read and stored). If ``get_cbt_extents()`` returns ``None``, fall
  back to a dense full scan of the whole volume; the reference snapshot is
  still recorded so the next backup can be a CBT incremental. If the
  driver doesn't support CBT, no reference snapshot is created and the
  backup is a dense full scan, as today.
* **Parent backup has no reference point** (predates CBT, or CBT was
  never enabled for that chain): use the existing SHA-diff incremental
  approach. No CBT API call is attempted and no reference snapshot is
  created; CBT starts at the chain's next full backup.
* **Parent backup has a reference point, but the CBT diff cannot be
  computed against it** (reference snapshot removed out-of-band, decode
  error, or backend API failure): re-bootstrap — create a fresh reference
  snapshot and perform a **dense** full scan. The backup keeps its
  ``parent_id``, so by the invariant above it must not attempt
  ``get_cbt_extents(volume, None, to_snapshot)`` first. Record the fresh
  reference snapshot so the next backup can resume CBT.

Whenever a chunked backup driver is configured and the volume's driver
supports CBT, a full backup, a CBT incremental and a re-bootstrap each
establish a new reference snapshot at the start of the backup and record
it in backup metadata, regardless of which method is then used to read
the volume data, so such a chain can use CBT from its next backup. A
SHA-diff incremental creates none; its chain moves to CBT at its next
full backup.

In all cases, there is no user-facing failure. Log the reason as follows:

* CBT enabled and in use:
  ``LOG.info("CBT incremental backup: %(count)s extents, %(size)s bytes "``
  ``"to read vs %(total)s bytes total")``
* Sparse full/bootstrap backup using the allocation map
  (``from_snapshot=None``):
  ``LOG.info("CBT sparse full backup: %(count)s extents, %(size)s bytes "``
  ``"to read vs %(total)s bytes total")``
* No reference point (SHA-diff or dense full-backup path):
  ``LOG.info("No CBT reference point found for backup %(backup)s, "``
  ``"using SHA-diff incremental")``
* CBT diff failed against existing reference point (re-bootstrap path):
  ``LOG.info("CBT diff failed for volume %(volume)s, reference snapshot "``
  ``"%(snapshot)s unusable: %(reason)s. Performing one-off full scan and "``
  ``"creating a new reference point")``

**Restore Path**:

Restore gains one step: a sparse full backup stored no objects for the
volume's holes, so restoring one onto a pre-existing volume zeroes those
ranges (see Sparse extent handling above). Restore is otherwise unchanged and
works identically regardless of whether CBT was used during backup.

The existing ``ChunkedBackupDriver.restore()`` already handles the full
incremental chain:

1. **Chain reconstruction**: walks ``parent_id`` links from the requested
   backup back to the full backup, building an ordered list.
2. **Ordered application**: applies each backup in order (full first, then
   incrementals) by writing each chunk to ``obj['offset']`` in the volume.
3. **Integrity**: each chunk has an MD5 checksum stored at backup time and
   verified on restore.
4. **Cross-backend**: since chunk offset/length are stored in the backup
   object metadata on the backup storage (S3, Swift, NFS, etc.), restore
   works regardless of the volume backend.

**Driver Responsibilities**:

Volume drivers implementing ``create_cbt_snapshot()``, ``get_cbt_extents()``,
and ``delete_cbt_snapshot()`` must follow these rules, so vendor drivers
have a single source of truth and the framework's fallback/cleanup
contracts hold regardless of backend:

* ``create_cbt_snapshot()`` and ``get_cbt_extents()`` return ``None`` on
  failure. ``delete_cbt_snapshot()`` treats an already-absent reference as
  success, but raises on a real deletion failure so the volume service can
  report it to the caller. The manager logs the failure and keeps cleanup
  best-effort; a failed release at backup deletion also records a user
  message (see Other deployer impact).
* A reference snapshot created by ``create_cbt_snapshot()`` must persist
  until removed by a ``delete_cbt_snapshot()`` call from the framework —
  it must not be auto-expired by the backend or driver. An unexpectedly
  missing reference snapshot is indistinguishable from data loss and
  forces the framework's re-bootstrap path.
* ``create_cbt_snapshot()`` receives only a name hint and must return a
  resolvable backend snapshot identifier, in the same form an ordinary
  snapshot carries in ``provider_id``. ``get_cbt_extents()`` and
  ``delete_cbt_snapshot()`` consume those backend identifiers rather than
  Cinder snapshot UUIDs, so the values passed as ``from_snapshot`` and
  ``to_snapshot`` must be consistent with ``provider_id``.
  The same holds for ordinary snapshots: ``create_snapshot()`` must
  return a resolvable ``provider_id`` for a backend's snapshots to be
  usable with ``os-list_changed_blocks``; a snapshot without one cannot
  be compared and is answered with ``409``.
* Those identifiers form a single namespace regardless of provenance. One
  ``get_cbt_extents()`` call may receive a ``create_cbt_snapshot()`` return
  value as ``from_snapshot`` and an adopted snapshot's ``provider_id`` as
  ``to_snapshot`` (see Snapshot lifecycle), so drivers must resolve both
  identically and must not accept only identifiers they minted themselves.
* ``offset`` is a position in the volume as the attached device presents it,
  not in any internal backend object holding the volume.
  Extents may lie anywhere within ``to_snapshot``, including the range
  an extend added to the volume after ``from_snapshot`` was taken; a
  block written there is reported like any other change. Callers learn
  both sizes from the snapshots themselves.
* ``delete_cbt_snapshot()`` must be idempotent: deleting an already-absent
  snapshot is success, not an error. The framework does not require the
  snapshot to be gone from the backend by the time the call returns — if
  immediate deletion isn't possible (e.g. the backend rejects it
  transiently), the driver may mark it for removal and reclaim it later
  through its own mechanism (e.g. a soft-delete plus a periodic retry).
  Any other deletion failure raises to the manager, which logs it without
  failing or blocking the backup; how and when a snapshot marked for
  removal is actually reclaimed is left to the driver.
* ``delete_cbt_snapshot()`` must only ever remove a snapshot *of* the
  volume it is passed. The identifier is read back from backup
  metadata, so the driver ties it to the volume first — by its naming
  scheme or by looking the snapshot up — and leaves an identifier it
  cannot tie to the volume alone, with a warning, never deleted.
* If ``get_cbt_extents()`` cannot compute a diff against the given
  ``from_snapshot`` (e.g. it no longer exists on the backend), return
  ``None``. Never return a partial or guessed diff — that is the one path
  that leads to silent data corruption on restore.
* Drivers should consolidate adjacent extents before returning, to bound
  the size of the extent list serialized over RPC.
* A driver must **never silently truncate** its result. A short list is
  indistinguishable from a complete one — ``changed_blocks_next_marker``
  is only computed when the framework applies the limit — so the caller
  treats the missing extents as unchanged and writes a corrupt
  incremental. Return the requested page via
  ``volume_utils.window_cbt_page``, or raise ``CBTPagingRequired`` if even
  that is more than the backend can answer; never a prefix of a larger
  answer.


Data model impact
==================

No database schema changes required. CBT reference information is stored
in the existing ``Backup.metadata`` field (a ``DictOfStringsField``), under
the ``cbt_metadata`` key, as a JSON-encoded string.

Storing it in ``Backup.metadata`` rather than as a side file in the backup
storage (S3, Swift, NFS, etc.) is deliberate:

* The backup manager needs the parent's reference point to plan the next
  incremental *before* a backup even starts. Reading it from the database
  avoids an extra round-trip to the backup target (and a dependency on
  that target's credentials/availability) at that point.
* It is written transactionally with the rest of the backup record via
  the existing ``Backup`` object, rather than as a separate object in the
  backup store that could end up orphaned or partially written.
* It is queryable and travels with the backup record through normal
  Cinder mechanisms.

**CBT Metadata Schema**:

When CBT is enabled for a backup, ``cbt_metadata`` (the key is defined once
as ``cinder.common.constants.CBT_METADATA_KEY``) holds::

    backup.metadata['cbt_metadata'] = json.dumps({
        'reference_snapshot': 'backup.<backup_id>.snap.<timestamp>',
        'cbt_backend': 'ceph',
        'reference_snapshot_cinder_id': '<snapshot uuid>',   # in-use volumes only
    })

**Field Descriptions**:

* ``reference_snapshot``: backend-specific identifier of the reference
  snapshot created for this backup (via ``create_cbt_snapshot()``), used
  as ``from_snapshot`` by the next incremental backup's
  ``get_cbt_extents()`` call
* ``cbt_backend``: storage backend name (``"ceph"``, etc.) that produced
  the reference snapshot
* ``reference_snapshot_cinder_id``: present only when the reference point is
  an adopted Cinder snapshot (the temporary snapshot of an in-use volume);
  the framework deletes it through the snapshot API rather than
  ``delete_cbt_snapshot()``
* ``state``: ``pending`` while the backup that created the reference is
  still in progress; absent from the final record.

**Storage Location**:

* Stored in ``Backup.metadata`` (Cinder database).
* Written by merging into the existing metadata dict (rather than
  replacing it outright), so other metadata keys are preserved::

      meta = dict(backup.metadata) if backup.metadata else {}
      meta['cbt_metadata'] = json.dumps(...)
      backup.metadata = meta
      backup.save()

* Reserved key. ``Backup.metadata`` is user-writable through the backup
  update API (microversion 3.43+), and the backup record saves metadata with
  delete-on-omit semantics, so a user replacing their own keys would
  otherwise drop ``cbt_metadata`` and break the chain. The backup API
  therefore treats ``cbt_metadata`` as reserved: an update preserves the
  stored value and ignores any value supplied for the key. The key remains
  visible in reads. As defence in depth, the chunked driver promotes an
  incremental to a full backup if the parent's SHA256 file turns out to be
  unreadable, rather than failing the backup.

* Read by the backup manager from the parent backup's record before
  planning the next incremental backup, and by the volume manager from
  every backup of a volume when that volume is deleted, unmanaged,
  migrated or reverted, to release the references they record.
* Not required for restore operations.


Performance Impact
==================

**Positive Impact**:

* **Reduced I/O**: Only changed blocks are read for volumes with sparse changes
* **Faster backups**: Backup time scales with actual data churn rather than
  total volume size
* **Reduced CPU**: Eliminating SHA256 hashing of entire volumes reduces CPU
  usage
* **Low overhead for array-backed volumes**: Hardware storage arrays (e.g.
  Pure Storage FlashArray) implement CBT in hardware, resulting in near-zero
  overhead for change tracking compared to software-defined backends

**Negative Impact**:

Minimal overhead for CBT capability detection and API calls.

**Expected Characteristics**:

The following table shows expected performance characteristics for a 10 TB
volume with varying data change rates:

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Changed (10 TB)
     - Without CBT
     - With CBT
   * - 1%
     - 10 TB read + hash
     - ~100 GB read + CBT API
   * - 10%
     - 10 TB read + hash
     - ~1 TB read + CBT API
   * - 100%
     - 10 TB read + hash
     - 10 TB read + hash (fallback)


REST API impact
===============

``get_cbt_extents()`` is driven internally by ``cinder-backup`` over RPC,
but that RPC channel is only reachable from other Cinder services — an
external backup tool that does not run as ``cinder-backup`` has no way to
ask "what changed between these two snapshots?". Add a new volume action,
``os-list_changed_blocks``, gated by a new microversion, so any
Cinder API consumer (not just ``cinder-backup``) can query CBT
information directly:

* **Request**: ``target_snapshot_id`` (required), ``base_snapshot_id``
  (optional — omitted or ``null`` requests the volume's full allocation
  map, i.e. a diff against an empty baseline, the same semantics
  ``get_cbt_extents(volume, None, to_snapshot)`` uses internally for a
  sparse full backup). Optional ``offset`` and ``length`` restrict the
  query to a byte window, and ``marker``/``limit`` paginate the result.
  ``limit`` defaults to the ``changed_blocks_max_limit`` option
  (default 1000) and may not exceed it, so omitting it does not return
  the whole list: a large or heavily fragmented diff is always
  paginated, and callers retrieve the rest with the returned
  ``changed_blocks_next_marker``.
* **Response**: ``changed_blocks``, a list of ``{offset, length, exists}``
  extents, using the same shape as the driver interface, plus
  ``changed_blocks_next_marker`` — the byte offset to resume from when
  more extents remain beyond ``limit``, or ``null`` when the page is the
  last one.
  Extents are returned in ascending ``offset`` order; adjacent extents
  may be returned unmerged. Each page's first extent starts at or after
  the ``changed_blocks_next_marker`` of the previous page, so the pages
  of one walk never overlap.
* **Errors**: ``400 Bad Request`` if either snapshot is not an
  ``available`` snapshot of the volume, if ``base_snapshot_id`` equals
  ``target_snapshot_id``, or if the base snapshot was created after the
  target (equal creation times are accepted; no other lineage check is
  made). ``404 Not Found`` if the volume or a snapshot does not exist;
  ``403 Forbidden`` under the new policy target. ``409 Conflict`` if the
  volume's backend does not support CBT or the requested snapshots cannot
  be compared (``get_cbt_extents()`` returned ``None``, or a snapshot has
  no backend identifier). ``413 Request Entity Too Large`` if the backend
  cannot answer even the requested page (``CBTPagingRequired``), so the
  caller can retry with a smaller ``limit``. The ``413`` carries the page
  size when the driver can state one: ``CBTPagingRequired`` accepts a
  ``suggested_limit``, and the API appends "A limit of N or fewer extents
  is supported for this volume." to the error. Without a suggestion the
  client halves ``limit``; since ``limit`` is capped by
  ``changed_blocks_max_limit`` (default 1000), that converges within ten
  retries. No in-tree driver raises it today; it exists for a backend
  whose diff call is synchronous and request-limited.
  ``503 Service Unavailable`` if the volume service could not be reached
  (RPC timeout or version mismatch); the caller retries later instead of
  treating CBT as unsupported. A window or ``marker`` starting at or
  beyond the target snapshot's size returns an empty ``changed_blocks``
  list and a ``null`` marker without consulting the driver.

The requested window is passed down to the driver's ``get_cbt_extents()``
(via a shared ``volume_utils.window_cbt_page`` helper that fetches one
extent past ``limit`` so the API can detect further pages), so pagination
bounds the extent list held in memory and crossing RPC, not just the
HTTP response.

This reuses the same driver methods and ``exists`` semantics defined for
the backup path; no new driver interface is introduced.

The action's model matches the CSI ``SnapshotMetadata`` service of
KEP-3314: ``GetMetadataAllocated`` is ``base_snapshot_id`` omitted,
``GetMetadataDelta`` is both ids, ``starting_offset`` is ``marker``,
``max_results`` is ``limit``, and the extents are ``VARIABLE_LENGTH``
block metadata. A CSI driver can therefore implement that service over
this action; it reads the volume id and the capacity from the target
snapshot, which is why neither is repeated in the response.

**Scope**: the action returns only the changed-block *map*, never the
block data itself. Reading the changed bytes stays on the normal Cinder
data path (create volume from snapshot → attach → read). A first-class
"read snapshot region" data API is deliberately out of scope for this
spec.

**Capability discovery**: this spec defines ``409 Conflict`` on use as
the contract — a consumer probes CBT availability by calling the action
and handling a ``409``, rather than checking an advertised flag. A
``413`` is not such a signal: it means CBT works but the requested page
is too large, and the consumer should retry with a smaller ``limit``.
Nor is a ``503``: it means the volume service could not be reached and
the query should be retried. ``409`` is the only permanent signal.

Detection is the driver's ``SUPPORTS_CBT`` attribute (see CBT Interface),
which a driver sets only together with the three methods. That is also its
limit: a driver that sets it may still be unable to serve CBT for
configuration reasons (thick-provisioned LVM, an unlicensed array diff API),
and a class attribute cannot express "implemented, but unavailable right
now".

Closing that gap needs a public capability. Its carrier, and whether it may
only narrow the ``SUPPORTS_CBT`` result, are left to the separate follow-up
recorded under Work Items. ``409``-on-use remains the contract regardless,
since a capability read in advance can go stale before the call.

**Revert to snapshot**: the latest-snapshot check of the revert action
ignores recorded adopted references. No new microversion: such
references only exist with this feature.


Security impact
===============

The new ``os-list_changed_blocks`` volume action is gated by a policy
target, following the existing pattern for other volume actions, so
deployers can restrict who may query changed-block information for a
volume.

Releasing reference snapshots on volume delete and unmanage reads
identifiers from ``Backup.metadata`` and hands them to the driver's
``delete_cbt_snapshot()``. That method must refuse any identifier it
cannot tie to the volume (see Driver Responsibilities), so a forged or
stale ``cbt_metadata`` value cannot make a delete or unmanage remove a
snapshot of another volume. The release runs in ``cinder-volume`` under
the manager's elevated context and adds no policy target: whoever may
delete or unmanage a volume may also remove the backend objects that
exist only to back it up.


Active/Active HA impact
=======================

None.


Notifications impact
====================

None.


Other end user impact
=====================

None. Users will experience faster backups transparently when CBT is available,
with no impact when unavailable.

**Volumes that belong to a group**: unaffected. Cinder has no group-level
backup API — ``backup create`` is per-volume — so group membership does not
change what a backup means. A CBT reference is a per-volume snapshot, is not
part of any ``group_snapshot``, and this spec claims no cross-volume
consistency; application-consistent backup across a group is out of scope,
as it is today. If a backend restricts snapshots on a group member,
``create_cbt_snapshot()`` returns ``None`` and the existing path is used; if
a group operation removes a reference out of band, the ordinary
lost-reference re-bootstrap applies.


Other deployer impact
=====================

Two new configuration options, both optional:

* ``changed_blocks_max_limit`` (integer, default 1000): the maximum number
  of changed-block extents ``os-list_changed_blocks`` returns in one
  response, and the page size used when the caller passes no ``limit``.
  Raising it trades larger responses for fewer round trips; a backend
  whose CBT API is synchronous or itself paginated may need it left low.
* ``changed_blocks_rpc_timeout`` (integer seconds, defaults to
  ``rpc_response_timeout``): timeout for the RPC that asks a volume driver
  for changed-block extents. Computing a diff can take longer than a
  typical RPC on backends whose CBT API is synchronous, where the default
  would report a failure for a query that would otherwise have succeeded.

Reference snapshot cleanup needs no configuration. It is handled
automatically by the backup manager (see Cleanup under Snapshot
lifecycle) — normally at most two reference snapshots per backup chain exist at
once (the parent's, and the one just created for the backup in progress),
and the older of the two is removed as soon as the backup attempt
finishes.

When a volume is deleted or unmanaged, ``cinder-volume`` releases the
driver-created references its backups still hold before the driver
acts, so successful cleanup leaves no Cinder-owned reference snapshots
behind on the backend (see Volume lifecycle under Implementation Approach).

Live references are visible in the ``cbt_metadata`` key of a backup's
metadata. A release that fails is logged at ``LOG.warning`` and, when
it fails while the backup is being deleted, is also recorded as a user
message against the backup (``cinder message-list``); a repeated
release of a reference that is already gone is a silent no-op, so the
warning marks a real leftover. ``cinder-manage backup
cleanup_cbt_references [--volume-id <id>] [--include-deleted]
[--dry-run]`` walks the records of live and, on request, deleted
backups (``backup_destroy`` soft-deletes a backup's metadata, so the
identifiers stay readable until ``cinder-manage db purge``) and asks
each owning volume service to delete the snapshots again, reporting
what was released and what still failed. On the backend a reference is
recognisable by name -- ``backup.<backup_id>.snap.<ts>`` on RBD,
``cbt-<sha1>`` thin LVs on LVM, ``<volume>.cbt-<sha1>`` on FlashArray --
and the RBD and FlashArray drivers report them as not safe to manage.


Upgrade impact
==============

Existing backups created before this feature are fully compatible with
restore operations. However, since they have no ``cbt_metadata`` in
their metadata, an incremental backup on top of an existing backup uses
the existing SHA-diff incremental approach (no reference point means no
CBT API call is attempted). As described in the Fallback Behavior
section above, that SHA-diff incremental creates no reference snapshot;
CBT starts at the chain's next full backup.

A chain may therefore contain both kinds of backup, and that is safe by
construction. The chunked driver decides per backup from the parent: a
parent with a SHA256 file gets a SHA-diff incremental; a parent with a
reference point gets a CBT incremental, or a dense re-bootstrap if that
reference cannot be diffed (see Fallback Behavior); and a CBT parent
when CBT is no longer available is promoted to a full backup, because a
CBT backup writes no SHA256 file. The stored format (chunk objects,
per-backup metadata, restore order) is unchanged, so restore does not
care how each backup selected its data.

Snapshots created before the backend recorded a backend identifier
(``provider_id``) for its snapshots cannot be compared by
``os-list_changed_blocks`` and are answered with ``409``; the first
changed-block query after the upgrade therefore reads a full copy from a
new snapshot, and diffs between post-upgrade snapshots are incremental.

API clients request the new microversion or later. A deployment whose
maximum microversion is lower rejects the request with ``406``; one that
accepts the version but does not have the action answers ``404`` with
no body.

This feature bumps the ``cinder-volume`` RPC API to the next available
``cinder-volume`` RPC version, following Cinder's standard upgrade
ordering: ``cinder-volume`` services must be upgraded before
``cinder-backup`` services. Each new RPC client call is guarded with
``@rpc.assert_min_rpc_version`` for that version, so a
``cinder-backup`` service that has already been upgraded, while still
talking to a not-yet-upgraded ``cinder-volume`` service, gets a clean
version mismatch instead of an RPC error — which the backup manager
treats the same as CBT being unsupported, falling back to the existing
SHA-diff incremental path with no user impact.

The release of reference snapshots on volume delete and unmanage is
local to ``cinder-volume``; the ``delete_volume`` RPC signature is
unchanged.

A ``cinder-backup`` from this release talking to a ``cinder-volume``
from before it cannot tell a failed release from a successful one (the
older volume service reports neither) and so records no message for
it; ``cinder-manage backup cleanup_cbt_references`` covers that window.


Developer impact
================

This feature requires changes on two sides:

**Volume driver side** (e.g., ``cinder/volume/drivers/rbd.py``):

* Set ``SUPPORTS_CBT = True`` and implement
  ``create_cbt_snapshot(volume, snapshot)``,
  ``get_cbt_extents(volume, from_snapshot, to_snapshot)``, and
  ``delete_cbt_snapshot(volume, snapshot)`` together using backend-native
  APIs — see Driver Responsibilities. ``cinder-volume`` logs a warning at
  start-up if the attribute and the implemented methods disagree; none of
  the base class stubs need touching otherwise.
* ``get_cbt_extents()`` returns a list of extents with ``offset``,
  ``length``, and ``exists`` fields, or ``None`` if the diff can't be
  computed (default base class behavior when CBT isn't supported at all).
  Drivers consolidate adjacent extents and honour the
  ``offset``/``length``/``marker``/``limit`` window, which bounds the REST
  action to ``changed_blocks_max_limit`` extents per RPC reply. The backup
  path uses the same window to fetch the diff in pages of at most 10000
  extents (about 600 KB serialized), concatenating them before the copy
  starts, so no single RPC reply carries more than that however
  fragmented the diff is.

**Backup driver side** (``cinder/backup/chunkeddriver.py``):

* Detect ``get_cbt_extents`` on ``volume_file`` and branch into CBT path
* Implement ``_backup_cbt()`` (ships only the reported extents, validating
  each lies within the volume) and ``_save_cbt_metadata()`` (records the
  reference point the wrapper exposes via ``get_cbt_reference_point()``)
* Implement fallback to full scan for all failure scenarios
* Store and retrieve CBT metadata in backup object metadata

Volume drivers that wish to add CBT support need to set ``SUPPORTS_CBT``
and implement all three methods together (see Volume driver side above).
No changes to individual backup drivers are required — CBT support in
``chunkeddriver.py`` benefits every backup driver that inherits from
``ChunkedBackupDriver``.


Implementation
==============

Assignee(s)
-----------

Primary assignee:
  simondodsley

Other contributors:
  hong-p

Work Items
----------

* Add ``create_cbt_snapshot(volume, snapshot)``,
  ``get_cbt_extents(volume, from_snapshot, to_snapshot)``, and
  ``delete_cbt_snapshot(volume, snapshot)`` stubs to
  ``cinder/volume/driver.py`` base class (returning ``None``/no-op by
  default)
* Implement all three in the Ceph RBD volume driver
  (``cinder/volume/drivers/rbd.py``) using ``rbd_image.create_snap()``,
  ``rbd_image.diff_iterate()``, and ``rbd_image.remove_snap()``, and set
  ``SUPPORTS_CBT`` there
* (Optional, not required for this spec's merge) implement the same
  three methods in a second, non-Ceph volume driver (e.g. an
  array-backed driver via its native diff API) to validate that the
  interface is backend-agnostic in practice, not just in theory
* Add ``supports_cbt()``, ``get_cbt_extents()``, ``create_cbt_snapshot()``,
  and ``delete_cbt_snapshot()`` RPC methods to ``cinder/volume/manager.py``
  and ``cinder/volume/rpcapi.py``, bumping the ``cinder-volume`` RPC API
  to the next available version and guarding each new client call with
  ``@rpc.assert_min_rpc_version`` for that version
* Add ``SUPPORTS_CBT = False`` to the base volume driver class, in the
  style of ``SUPPORTS_ACTIVE_ACTIVE``; ``supports_cbt()`` returns the
  driver's attribute, and ``cinder-volume`` logs one warning at start-up
  if the attribute and the overridden CBT methods disagree
* Extend ``cinder/backup/manager.py`` to call ``volume_rpcapi.supports_cbt()``
  and wrap ``volume_file`` with ``CBTVolumeFileWrapper`` when supported
* Fetch a backup's diff in pages of at most 10000 extents with
  ``marker``/``limit``, concatenated before the copy starts
* Extend ``chunkeddriver.py`` with CBT support: ``_backup_with_cbt()``,
  ``_get_cbt_reference_point()``, ``_save_cbt_metadata()``
* Gate the CBT path on the configured backup driver being a
  ``ChunkedBackupDriver``
* Implement provenance-aware reference handling: adopt the temporary
  snapshot for in-use volumes (clearing ``temp_snapshot_id`` only after the
  reference is recorded) and route cleanup according to provenance
* Release driver-created references in ``cinder-volume`` when a volume
  is deleted (plain, cascade or group), unmanaged, migrated (generic
  or driver-assisted) or reverted: read every backup of the volume, parse
  ``cbt_metadata`` and call ``delete_cbt_snapshot()`` in-process before
  the driver acts; best-effort, never failing the operation
* Record the reference identifier on the backup as soon as the driver
  returns it, and release it from the restart cleanup of an incomplete
  backup
* Identify adopted references by the backup record, with
  ``use_quota=False`` checked as an extra guard before release; leave
  only those out of the dependent-snapshot checks and the revert
  latest-snapshot check, and release them with the driver-created
  references, including before a revert
* Have the volume service's ``delete_cbt_snapshot`` handler report
  whether the driver could delete the reference, and record a user
  message when a release fails at backup deletion
* Add ``cinder-manage backup cleanup_cbt_references`` and the DB query
  it needs to read the ``cbt_metadata`` of live and deleted backups
* Implement automatic fallback behavior, including a **dense** re-bootstrap
  whenever the backup retains a ``parent_id``
* Handle large extent lists that may exceed Oslo RPC default message size
  limits (~128MB) — **done**: pagination is pushed down to the driver, so
  no call materializes or transfers more than one page, and the backup
  path fetches the diff in pages of at most 10000 extents
* (Optional) evaluate compact extent representation (e.g. tuples instead
  of dicts) to reduce RPC message size for large volumes — no longer
  required for correctness at scale (windowing, the backup path's
  10000-extent pages and adjacent-extent consolidation already bound each
  RPC payload); remains a possible future optimization
* Add the ``os-list_changed_blocks`` volume action (new microversion,
  schema, and policy target) so external tools can query CBT information
  directly, not just ``cinder-backup``
  (``409`` for permanent causes, ``503`` for an unreachable volume
  service)
* **Follow-up, separate spec change**: public advertisement of CBT support,
  so consumers can discover availability without provoking a ``409``. See
  Capability discovery under REST API impact.
* Unit tests for CBT detection and fallback
* Unit tests for CBT API integration (mocked backends)
* Unit tests asserting a non-chunked backup driver creates no reference
  snapshot
* Unit tests for cleanup of both adopted and driver-created references
* Unit tests asserting that volume delete, cascade delete, unmanage,
  group delete and migration release driver-created references before
  the driver call, that adopted references are released with the
  volume while other snapshots still block, that revert ignores and
  releases them, that a provisional reference record is written at
  creation and released by the restart cleanup, that a failed release
  produces a user message, and that
  ``cinder-manage backup cleanup_cbt_references`` releases recorded
  references, including those of deleted backups
* Unit tests asserting the lost-reference re-bootstrap is dense, never a
  sparse allocation map
* Unit tests for the ``os-list_changed_blocks`` volume action
* Functional tests for backup → restore chain
* Update documentation


Dependencies
============

* All changes are within the Cinder project only. No ``os-brick`` changes
  required.
* No new library dependencies. RBD Python bindings (``rbd``, ``rados``) are
  already a dependency of the existing Ceph volume driver.
* Storage backend-specific requirements:
  * Ceph: RBD diff capabilities (available in modern Ceph releases)


Testing
=======

**Unit Tests**:

* CBT capability detection logic
* Reference point validation
* Reference provenance: adoption of an in-use volume's temporary snapshot,
  and the matching cleanup path for each provenance
* Fallback behavior for all failure scenarios, including the non-chunked
  backup driver case
* CBT metadata storage and retrieval
* Volume lifecycle: delete, cascade delete, unmanage, group delete,
  migration and revert release references before the driver call;
  snapshots not recorded as references still block

**Functional Tests**:

* Full backup → incremental backup → restore chain
* Reference point loss and recovery, asserting the re-bootstrap backup is
  dense (restores correctly over regions deallocated since the parent)
* Fallback triggers and behavior
* Full backup → unmanage → re-manage → full backup → restore, asserting
  no reference snapshot of the first chain survives on the backend and
  that an in-use volume's adopted reference did not block the unmanage
* Full backup → migrate → incremental backup (dense re-bootstrap) →
  restore

**Backend-Specific Tests**:

* Ceph RBD: Verify ``diff_iterate`` functionality

**Performance Tests**:

* Measure read range reduction vs full scan for various scenarios


Documentation Impact
====================

API reference:

* ``os-list_changed_blocks`` volume action: request/response, ``exists``
  semantics, ordering guarantee, pagination (``offset``/``length``,
  ``marker``/``limit``, ``changed_blocks_next_marker``), and the
  ``400``/``404``/``409``/``413``/``503`` behavior

Admin guide:

* Explanation of CBT optimization and benefits
* Configuration options for enabling/disabling CBT
* Prerequisites for Ceph RBD
* Troubleshooting guide for CBT-related issues
* "Consuming CBT from the REST API" guide for external tools
* Guidance for external tools: the reference snapshots recorded in
  ``cbt_metadata`` (including the adopted ``backup-snap-*`` Cinder
  snapshot) belong to the backup chain and are released when superseded;
  a tool diffs only its own snapshots and retains its own base

Release notes:

* New feature announcement
* Performance improvements
* Configuration requirements


References
==========

.. _Ceph RBD diff_iterate API: https://docs.ceph.com/en/latest/man/8/rbd/#differential-io

* `Ceph RBD diff_iterate API`_
* CBT driver contract and ``os-list_changed_blocks`` API:
  https://review.opendev.org/c/openstack/cinder/+/990923
* CBT consumption in ``cinder-backup``:
  https://review.opendev.org/c/openstack/cinder/+/1000747
* Changed-blocks paging (``changed_blocks_max_limit``,
  ``CBTPagingRequired``):
  https://review.opendev.org/c/openstack/cinder/+/1001037
* Prerequisite — fix data-to-zero corruption restoring an incremental
  backup chain:
  https://review.opendev.org/c/openstack/cinder/+/999911
* Ceph RBD CBT support:
  https://review.opendev.org/c/openstack/cinder/+/1002961
* Reference CBT volume driver for vendors:
  https://review.opendev.org/c/openstack/cinder/+/995703
* LVM CBT support for thin-provisioned volumes:
  https://review.opendev.org/c/openstack/cinder/+/995738
* Pure Storage FlashArray CBT support:
  https://review.opendev.org/c/openstack/cinder/+/990982
* api-ref and admin guide for ``os-list_changed_blocks``:
  https://review.opendev.org/c/openstack/cinder/+/995964
* CBT scenario tests (worst-case fragmentation):
  https://review.opendev.org/c/openstack/cinder-tempest-plugin/+/995741
* KEP-3314, CSI Changed Block Tracking:
  https://github.com/kubernetes/enhancements/tree/master/keps/sig-storage/3314-csi-changed-block-tracking
* CSI ``SnapshotMetadata`` service:
  https://github.com/container-storage-interface/spec/blob/master/spec.md
* cloud-provider-openstack issue 3082 (SnapshotMetadata over this
  action in cinder-csi):
  https://github.com/kubernetes/cloud-provider-openstack/issues/3082

# Per-Tenant Backup Format

This page describes what a per-tenant backup actually contains, so operators
can inspect, verify, or migrate one by hand. It documents the current
implementation in `src/tenants/backup.ts`; if the code and this page ever
disagree, the code wins.

## Archive contents

A backup is a single gzipped tar archive (`.tar.gz`) of the tenant's whole
state directory (`<stateDir>/tenants/<tenantId>/`, for example
`~/.openclaw/tenants/demo/`). The archive is created with `portable: true`
from the `.` entry of that directory, so paths inside the archive are
relative to the tenant state directory root:

```bash
tar -tzf demo-2026-12-17T14-07-32-433Z.tar.gz
# ./
# ./openclaw.json
# ./workspace/
# ./agents/
# ./memory/
# ...
```

Everything under the state directory at backup time is included: the tenant
config overlay, workspace, agent sessions, memory, plugins, sandboxes,
credentials, and cron data. There is no allow-list or exclusion list.

What is **not** in the archive:

- No manifest file.
- No checksum or signature of the archive contents.
- No backup-history file. `resolveTenantBackupsPath` (`backups.json` in the
  tenant state directory) is defined in `src/tenants/paths.ts`, but nothing
  writes it; backup history lives in the object store listing, not on disk.
- Nothing outside the tenant state directory: the tenant registry
  (`tenants.json`), other tenants, and gateway-level configuration are not
  part of a per-tenant backup.

Because credentials under the state directory are included as-is, treat a
backup archive as a secret: anyone who can read it can read the tenant's
stored tokens.

## Object key layout

Backups are stored in an S3-compatible bucket. The default object key is:

```text
<prefix>/<tenantId>/<tenantId>-<timestamp>.tar.gz
```

- `<prefix>` defaults to `backups` (`DEFAULT_TENANT_BACKUP_PREFIX`) and can
  be set per backup configuration; trailing slashes are stripped.
- `<timestamp>` is the UTC time the backup started, in ISO form with `:`
  and `.` replaced by `-`, for example `2026-12-17T14-07-32-433Z`.

Example with the default prefix:

```text
backups/demo/demo-2026-12-17T14-07-32-433Z.tar.gz
```

An admin caller can pass an explicit key instead of the default. A tenant
token restoring its own backup is restricted to keys directly under its own
`<prefix>/<tenantId>/` prefix naming a single `.tar.gz` file (no further
path segments, no `..`); see `isTenantBackupKey` in `src/tenants/backup.ts`.

## Object metadata

Each uploaded object carries:

- `ContentType: application/gzip`
- User metadata `tenantId`: the tenant the backup belongs to.
- User metadata `timestamp`: the same timestamp string used in the file
  name.
- User metadata `version: "1"`: the backup format version.

There is no other metadata. In particular, restore does not verify the
metadata, a manifest, or a checksum before extracting; it trusts the object
it was pointed at, subject to the extraction protections below.

## Listing backups

Listing reads the objects under `<prefix>/<tenantId>/` and returns, for each
object, its key, size, last-modified time, tenant ID, and a timestamp parsed
back out of the file name (falling back to the object's last-modified time
when the name does not match the expected pattern). Results are sorted by
last-modified time, newest first. Pruning keeps the newest N backups in
that order and deletes the rest.

## Restore behaviour

Restoring a tenant from a backup:

1. Creates the tenant first if it does not exist, unless
   `createIfMissing: false` is passed, in which case a missing tenant is an
   error.
2. Downloads the archive object to a temporary file.
3. Empties the tenant state directory: every existing entry is removed.
   This is destructive and happens before extraction, so a failed extract
   does not leave the previous state in place.
4. Extracts the archive into the state directory with these protections:
   - Absolute paths in the archive are not preserved.
   - File permissions and modification times from the archive are not
     applied.
   - Entries that would land outside the state directory are rejected.
   - Symbolic and hard links whose target resolves outside the state
     directory are rejected; links that stay inside are kept.

To restore by hand without the gateway, download the object and extract it
into an empty tenant state directory:

```bash
mkdir -p ~/.openclaw/tenants/demo
tar -xzf demo-2026-12-17T14-07-32-433Z.tar.gz -C ~/.openclaw/tenants/demo
```

Note that a manual extract does not apply the link and path protections
above; only extract archives from a bucket you trust.

## Comparison with upstream `openclaw backup`

Upstream OpenClaw now ships its own backup tooling (`openclaw backup
create`, with `--verify` and archive manifests; see the
[upstream backups documentation](https://docs.openclaw.ai/install/backups)).
The per-tenant format described here predates that and is simpler: a plain
tar.gz of one tenant's state directory plus object metadata, with no
manifest and no verification step. The two formats are not interchangeable.

If tenants become separate upstream gateways
([#10](https://github.com/deputyos/openclawmu/issues/10)), adopting the
upstream archive format per tenant is the planned direction; see
[#18](https://github.com/deputyos/openclawmu/issues/18) for the planned
changes to this format.

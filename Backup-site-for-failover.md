## Goal

Be able to switch to a backup server which is as recent as possible.

The switch and DNS change should be done manually.

The solution must work out of the box and be _good enough_ to enable a standby with minimal or acceptable data loss.

## Proposal

Sites:

 * Production site and backup site on different machines / data centers
 * Backup site is in the DTAP status `backup`
 * Backup site is not running
 * Production site reachable via DNS
 * Shared secret between the two sites

Module in `zotonic_status`:

 * Separate module `zotonic_site_backup` in the `zotonic_status` site
 * Show site as being in `backup` (aka standby) status
 * A `backup` site can be switched to another status iff the DNS resolves to the current machine
 * The _live_ site can only be started if the DNS resolves to the current machine (and will be stopped if the DNS stops resolving).
 * The module periodically polls the `production` site for:
   1. SQL dump (for pg_restore)
   2. Files directory sync (send complete dir to remote, receive diffs as stream)
   3. Config sync - syncs the `config` and `config.d/*` files from production to backup
   4. Git tag sync - update the local git checkout with the remote (run make afterwards)
 * Show time of last sync in interface
 * Command to completely replace the local (`backup`) copy with the remote (_live_) copy (for setup or re-sync after an outage)

## Postgres WAL support

If the psql versions match then we can also ship the WAL files to have a more recent backup. This needs some extra development and research. It would enable a backup system that is only a couple of seconds behind the current production system.

If the WAL is used then we also need to sync the other parts (files/config/git-tag) more frequently.

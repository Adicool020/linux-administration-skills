---
name: linux-backup-restore
description: "Backups you have actually restored."
---

# Linux Backup and Restore

Backups you have actually restored.

## Workflow

1. Back up data and config, not just the whole disk image.
2. Keep one copy off the machine and one offline or immutable.
3. Encrypt backups that leave the host.
4. Restore into a scratch location regularly and verify checksums.
5. Document the restore steps where a tired human can find them.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

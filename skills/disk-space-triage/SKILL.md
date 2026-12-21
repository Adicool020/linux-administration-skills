---
name: disk-space-triage
description: "Free disk space without deleting the wrong thing."
---

# Disk Space Triage

Free disk space without deleting the wrong thing.

## Workflow

1. Start with df -h, then du on the largest directories.
2. Find deleted-but-open files with lsof when space does not come back.
3. Rotate and cap logs instead of deleting them by hand.
4. Check old kernels, package caches, and container images.
5. Alert at 80 percent so triage is planned, not panic.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

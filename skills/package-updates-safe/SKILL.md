---
name: package-updates-safe
description: "Update small servers without surprise downtime."
---

# Safe Package Updates

Update small servers without surprise downtime.

## Workflow

1. Snapshot or back up before major upgrades.
2. Read the changelog for config or default changes.
3. Update in a maintenance window and watch service health after.
4. Reboot when the kernel or libc changes, on your schedule.
5. Keep automatic security updates on for internet-facing hosts.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

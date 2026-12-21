---
name: users-permissions-linux
description: "Give every person and service only the access it needs."
---

# Users and Permissions on Linux

Give every person and service only the access it needs.

## Workflow

1. Create named users; never share one login between people.
2. Use sudo for elevation and review who is in the sudo group.
3. Set file permissions deliberately: 644 files, 755 directories, 600 secrets.
4. Run services as dedicated unprivileged users.
5. Audit accounts regularly and remove stale ones.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

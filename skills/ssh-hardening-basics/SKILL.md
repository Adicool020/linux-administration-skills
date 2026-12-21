---
name: ssh-hardening-basics
description: "Make remote access boring and safe."
---

# SSH Hardening Basics

Make remote access boring and safe.

## Workflow

1. Use key authentication and disable password login once keys work.
2. Keep a second session open while changing SSH config.
3. Limit who can log in with AllowUsers or groups.
4. Keep the system patched; SSH is the front door.
5. Test login from a fresh connection before closing the old one.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

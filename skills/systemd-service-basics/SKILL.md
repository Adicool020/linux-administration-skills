---
name: systemd-service-basics
description: "Run services that restart cleanly and log usefully."
---

# Systemd Service Basics

Run services that restart cleanly and log usefully.

## Workflow

1. Write a unit file with a clear Description, ExecStart, and Restart policy.
2. Run systemctl daemon-reload after editing units, then enable and start.
3. Read failures with systemctl status and journalctl -u service.
4. Set a working directory and environment explicitly; do not rely on shell profiles.
5. Test a reboot or service restart before calling it production-ready.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

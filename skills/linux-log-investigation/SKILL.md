---
name: linux-log-investigation
description: "Find the real error in the noise."
---

# Linux Log Investigation

Find the real error in the noise.

## Workflow

1. Start with journalctl --since and narrow by unit and priority.
2. Look for the first error in time, not the loudest last one.
3. Correlate timestamps across app, system, and auth logs.
4. Check disk, memory, and OOM kills before blaming the application.
5. Write down the timeline so the next incident starts smarter.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

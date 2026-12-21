---
name: network-diagnosis-linux
description: "Tell DNS, routing, and firewall problems apart."
---

# Network Diagnosis on Linux

Tell DNS, routing, and firewall problems apart.

## Workflow

1. Test in order: link, IP, gateway, DNS, then the service port.
2. Use ss -tlnp to see what is actually listening.
3. Check firewall rules before assuming the app is down.
4. Use curl -v and dig to separate name, TLS, and HTTP failures.
5. Record what worked so the next outage is faster.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.
- Document what was actually done, with dates and versions, so results stay reproducible.

# linux-administration-skills

Practical Linux administration skills: users and permissions, systemd services, logs, backups, and safe updates on small servers. Written from hands-on practice; honest scope, no inflated claims.

## Skills

| Skill | What it covers |
|---|---|
| [users-permissions-linux](skills/users-permissions-linux/SKILL.md) | Give every person and service only the access it needs. |
| [systemd-service-basics](skills/systemd-service-basics/SKILL.md) | Run services that restart cleanly and log usefully. |
| [linux-log-investigation](skills/linux-log-investigation/SKILL.md) | Find the real error in the noise. |
| [package-updates-safe](skills/package-updates-safe/SKILL.md) | Update small servers without surprise downtime. |
| [disk-space-triage](skills/disk-space-triage/SKILL.md) | Free disk space without deleting the wrong thing. |
| [ssh-hardening-basics](skills/ssh-hardening-basics/SKILL.md) | Make remote access boring and safe. |
| [cron-and-timers](skills/cron-and-timers/SKILL.md) | Schedule jobs that fail loudly, not silently. |
| [linux-backup-restore](skills/linux-backup-restore/SKILL.md) | Backups you have actually restored. |
| [network-diagnosis-linux](skills/network-diagnosis-linux/SKILL.md) | Tell DNS, routing, and firewall problems apart. |

## Use

Each skill is a self-contained `SKILL.md` playbook. Load the one matching your task, follow its workflow, and apply its falsifiers before claiming a result.

## Safety

Work with least privilege, back up before destructive changes, and never expose a service to the internet before its firewall and updates are in place.

## License

MIT. See [LICENSE](LICENSE).

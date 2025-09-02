# CrowdSec Proxmox Backup Server (PBS) Support

This repository provides a CrowdSec **parser** and **scenario** to detect brute force attacks against the **Proxmox Backup Server (PBS) Web-GUI** (`proxmox-backup-api`).

Author: **memurame**

---

## Parser: `memurame/proxmox-backup-logs`

Parses PBS authentication failures from `proxmox-backup-api` logs.

### Example log line

```
Sep 02 22:23:00 mypbs proxmox-backup-api[666]: authentication failure; rhost=[::ffff:178.197.206.67]:59661 user=zzzz@pam msg=user account disabled or expired.
```

Extracted fields:

- `client_ip`: `178.197.206.67`
- `client_port`: `59661`
- `source_user`: `zzzz`
- `realm`: `pam`
- `auth_msg`: `user account disabled or expired.`
- `Meta.log_type`: `pbs_failed-auth`
- `Meta.service`: `proxmox-backup-api`
- `Meta.source_ip`: `178.197.206.67`

---

## Scenario: `memurame/pbs-auth-bf`

A **leaky bucket** scenario detecting brute force attempts against the PBS Web-GUI.

- Group by: `source_ip`
- Trigger: 5 failed logins within 10 minutes
- Action: generates a `ban` decision (default 4h, handled by CrowdSec profiles)

Labels:

- `remediation: true`
- `service: proxmox-backup-api`
- `classification: attack.T1110`

---

## Installation

You can use this repo directly with `cscli` or by manual copy.

### Option 1: Install from this repository

```bash
cscli hub add memurame https://github.com/memurame/crowdsec-proxmox-backup.git
cscli hub update
cscli hub install memurame/proxmox-backup-logs
cscli hub install memurame/pbs-auth-bf
```

### Option 2: Manual installation

```bash
git clone https://github.com/memurame/crowdsec-proxmox-backup.git
cd crowdsec-proxmox-backup

sudo cp parsers/s01-parse/memurame-proxmox-backup-logs.yaml /etc/crowdsec/parsers/s01-parse/
sudo cp scenarios/memurame-pbs-auth-bf.yaml /etc/crowdsec/scenarios/

sudo crowdsec -c /etc/crowdsec/config.yaml -t -error
sudo systemctl restart crowdsec
```

---

## Acquisition Example

To feed PBS logs into CrowdSec via journald:

```yaml
# /etc/crowdsec/acquis.d/pbs.yaml
---
journalctl_filter:
  - _SYSTEMD_UNIT=proxmox-backup.service
  - SYSLOG_IDENTIFIER=proxmox-backup-api
labels:
  type: syslog
```

---

## License

MIT — feel free to use, modify and contribute.

# Security Baseline

The security controls implemented across the mission network.
Each control maps to a real-world requirement relevant to
DoD/STIG-aligned Linux environments.

---

## Controls Applied to All Hosts

| Control | Implementation | Why It Matters |
|---------|---------------|----------------|
| SELinux Enforcing | `getenforce` returns `Enforcing` | Mandatory Access Control prevents compromised services from escaping their resource boundaries |
| firewalld enabled | `systemctl is-active firewalld` | Host-based firewall is the last layer of defense before the kernel network stack |
| auditd enabled | `systemctl is-active auditd` | Provides the audit trail required by STIG/compliance — records privileged command use, identity changes |
| SSH key-based | `PasswordAuthentication no` | Eliminates brute-force attack surface; requires attacker to have the private key |
| chrony enabled | `systemctl is-active chronyd` | Time sync required for Kerberos, TLS, and log correlation |

---

## Controls Per Host Role

### monitor01 (servera)

| Control | Configuration |
|---------|-------------|
| rsyslog receiver | TCP/UDP 514 open in firewalld; receives logs from fleet |
| Prometheus | Port 9090 open; Cockpit socket masked to avoid conflict |
| Grafana | Port 3000 open; admin password set, anonymous login disabled |
| Cockpit | Masked (`systemctl mask cockpit.socket`) to release port 9090 |

### app servers (serverb, serverc)

| Control | Configuration |
|---------|-------------|
| Mission app | Port 8080 open in firewalld |
| SELinux port | `http_port_t` applied to TCP 8080 via `semanage port` |
| SELinux file | `httpd_sys_content_t` applied to `/var/www/mission-app/` |
| httpd disabled | Stopped and disabled to avoid port conflicts |

### repo01 (serverd)

| Control | Configuration |
|---------|-------------|
| ISO repo | `/mnt/repo` mounted read-only from `/dev/sr0` |
| No outbound app ports | Only SSH and rsyslog forwarding; no listening ports added |

---

## What Is Missing for a Production Environment

These items are intentionally out of scope for the lab but would
be required before promoting to production:

| Gap | Production Requirement |
|-----|----------------------|
| Root SSH disabled | `PermitRootLogin no` + dedicated admin user |
| sudo policy | Passwordless sudo only for specific admin group |
| TLS on rsyslog | `imtls`/`omfwd StreamDriver=gtls` — encrypt log forwarding |
| Prometheus/Grafana auth | TLS certs + proper admin credentials rotation |
| AIDE or tripwire | File integrity monitoring for mission-critical binaries |
| Kernel parameters | STIG-required sysctl values (network hardening, core dump disable) |
| FIPS mode | Required for some DoD environments |
| Log retention | `logrotate` configuration for `/var/log/mission-network/` |

---

## Deviations from Lab 1 Baseline

The mission network lab reuses the same four managed hosts as
`rhel-oe-build-lab`. The following temporary deviations were
introduced during incident simulation (INC-003) and should be
verified as restored:

- `httpd` was installed on serverb and serverc for INC-003 and
  has been stopped and disabled. Confirm: `systemctl is-active httpd`
  should return `inactive`.
- The SELinux port `http_port_t` TCP 8888 was added and removed
  during INC-003. It is not present in the current configuration.

Run `ansible-playbook playbooks/01-deploy-baseline.yml` from
`rhel-oe-build-lab/` and `playbooks/03-validation.yml` to
confirm full Lab 1 baseline compliance.

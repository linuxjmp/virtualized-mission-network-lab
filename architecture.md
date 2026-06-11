# Architecture

## System Overview

The `virtualized-mission-network-lab` simulates a multi-tier
mission systems network. The existing four-host fleet is partitioned
into logical roles using firewalld zones, with rsyslog forwarding
logs from every managed host to a central receiver.

```
Physical hosts (all run RHEL-compatible OS)
+-------+----------+--------+----------+
|       |  servera  | serverb | serverc  | serverd
| Role  | monitor01 |  app01  |  app02   | repo01
| Zones | mgmt      | mgmt    | mgmt     | mgmt
|       | log (rcv) | app     | app      |
+-------+-----------+---------+----------+--------+

Log forwarding
  serverb:rsyslog → TCP 514 → servera
  serverc:rsyslog → TCP 514 → servera
  serverd:rsyslog → TCP 514 → servera

Application tier
  http://serverb:8080/ → nginx mission-app
  http://serverc:8080/ → nginx mission-app
  (load balanced or A/B deployment pattern)
```

---

## Host Roles

| Host | Logical Role | Services |
|------|-------------|---------|
| servera | monitor01 | Prometheus, Grafana, rsyslog receiver, node_exporter |
| serverb | app01 | nginx :8080, node_exporter, rsyslog forwarder |
| serverc | app02 | nginx :8080, node_exporter, rsyslog forwarder |
| serverd | repo01 | local RHEL ISO repo (/mnt/repo), rsyslog forwarder |

---

## Network Zone Design

firewalld zones model the three logical networks without requiring
separate physical interfaces or VLANs. This is the correct approach
for a single-NIC lab environment that still demonstrates production
network-security thinking.

| Zone | firewalld zone | Ports open | Purpose |
|------|---------------|-----------|---------|
| mgmt-net | trusted | ssh | Ansible, admin SSH |
| app-net | public | ssh, 8080/tcp | Mission app HTTP |
| log-net | internal | ssh, 514/tcp, 514/udp | rsyslog receive |

**Why firewalld zones instead of separate VLANs?**
In a production environment with physical switches or a hypervisor
(Proxmox, KVM), you would create separate network interfaces and
assign them to different VLANs. In this lab, zones serve the same
policy purpose and demonstrate the same reasoning: traffic to the
app tier uses different rules than traffic to the management or
logging tier. The concept is identical; the implementation layer
differs.

---

## Centralized Logging Flow

```
serverb/serverc/serverd
  /etc/rsyslog.d/10-forward-mission.conf
  action(type="omfwd" target="servera" port="514" protocol="tcp")
          |
          | TCP 514
          v
servera
  /etc/rsyslog.d/10-receive-mission.conf
  module(load="imtcp") input(type="imtcp" port="514")
  → /var/log/mission-network/%HOSTNAME%.log
```

Logs are written to per-host files on the receiver, making it
easy to grep for activity from a specific host or correlate events
across the fleet.

---

## Application Deployment Pattern

The mission app (`nginx :8080`) is a placeholder that represents
any stateless web-based mission system. The deployment demonstrates:

1. Package installation via dnf (controlled by Ansible)
2. Custom document root with correct SELinux file type
   (`httpd_sys_content_t`)
3. Custom port with correct SELinux port type (`http_port_t`)
4. systemd service management (enable + start)
5. Firewalld port exception for application traffic

The SELinux steps are what distinguish a production RHEL deployment
from a naive install. Without them, nginx on a non-standard port
or custom document root will fail silently or trigger AVC denials.

---

## Security Posture

| Control | All hosts | app servers | monitor |
|---------|-----------|-------------|---------|
| SELinux | Enforcing | Enforcing | Enforcing |
| firewalld | Active | Active | Active |
| auditd | Active | Active | Active |
| SSH | Key-based | Key-based | Key-based |
| App port | — | 8080 (http_port_t) | — |
| Log receive | — | — | TCP/UDP 514 |

---

## What This Lab Does Not Include (and Why)

- **Separate physical VLANs**: requires a hypervisor or managed
  switch. The zone-based approach demonstrates the same security
  policy reasoning with available hardware.
- **TLS for rsyslog**: rsyslog supports TLS-encrypted forwarding.
  Not configured here; in production, add `imtls` and
  `omfwd ... StreamDriver=gtls`.
- **Log retention policy**: logs accumulate in
  `/var/log/mission-network/`. In production, configure
  `logrotate` for this directory.
- **Application redundancy/load balancing**: only one nginx per
  app server, no load balancer. The two app servers demonstrate
  the deployment pattern; adding HAProxy or nginx upstream block
  is a natural extension.

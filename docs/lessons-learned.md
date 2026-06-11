# Lessons Learned

Accumulated findings from building the `virtualized-mission-network-lab`.

---

## Deployment

### httpd conflicts with nginx on port 80

**What happened:** The INC-003 simulation in `linux-monitoring-ir-lab`
installed `httpd` on serverb and serverc and left it enabled. When the
mission app deployment tried to start nginx, it failed because httpd
was already holding port 80 — even though the mission app was
configured for port 8080. nginx's default config listens on port 80
and was loaded before the custom `mission-app.conf` took effect.

**Fix applied:** The `03-deploy-app.yml` playbook now explicitly stops
and disables `httpd` before starting nginx, and removes the default
nginx port-80 server block.

**Lesson:** Cross-lab dependencies are invisible until they cause
failures. When reusing managed hosts across multiple labs, add an
explicit "clean state" step at the beginning of each deployment
playbook that removes conflicting services.

---

### Port conflict debugging order

When a service fails to start, investigate ports in this order:

1. `ss -tlnp | grep <port>` — who holds the port right now?
2. `systemctl list-units | grep socket` — which socket units are
   active?
3. `firewall-cmd --list-all` — is the port even allowed in?
4. `journalctl -u <service> -n 20` — what did the service say?
5. `ausearch -m AVC -ts recent` — is SELinux blocking the bind?

Starting with SELinux (#5) when a port is held by another process
wastes time. Start with `ss`.

---

## Network Zone Design

### Simulating VLANs with firewalld zones

**What happened:** The design spec calls for three separate networks
(mgmt-net, app-net, log-net). The lab infrastructure has single-NIC
hosts, so physical VLANs are not feasible.

**Solution:** firewalld zones model the same access-control policy:
different rules for admin access, application traffic, and log
forwarding. The concept is identical; the implementation layer differs.

**Lesson for interviews:** "We used firewalld zones to model network
separation because our lab hardware doesn't support separate physical
interfaces. In production on Proxmox or a hypervisor, I'd use
separate bridge interfaces and assign each VM to the correct VLAN.
The firewall policy and zone names would be identical."

---

## Centralized Logging

### rsyslog TCP is more reliable than UDP for forwarding

The rsyslog forwarding config uses TCP with a queue (`queue.type=
"LinkedList"`, `queue.saveOnShutdown="on"`). This means:

- Logs are buffered if the receiver is temporarily unreachable
- Logs are saved to disk if rsyslog is stopped before the queue
  is flushed
- TCP provides delivery confirmation; UDP does not

For a production mission system where audit trail completeness is
required (DoD, HIPAA, PCI-DSS), always use TCP forwarding with
persistent queues.

---

## SELinux in Application Deployment

### Two SELinux steps, not one

A full nginx deployment on a non-standard path and port requires
two distinct SELinux operations:

1. **Port label** (`semanage port -a -t http_port_t -p tcp 8080`) —
   allows nginx to bind to the port
2. **File context** (`semanage fcontext` + `restorecon`) — allows
   nginx to read files from the custom document root

Missing either one causes a different failure mode. The port label
is the more commonly forgotten step because nginx's error message
("no listening sockets available") doesn't mention SELinux at all.

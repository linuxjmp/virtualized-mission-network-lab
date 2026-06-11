# Troubleshooting Runbook

Field guide for the mission network environment. Each section:
symptom → diagnostic commands → fix.

---

## Ansible / Connectivity

### Symptom: `UNREACHABLE!` from ansible ping

```bash
ansible -i inventory mission_network -m ping -vvv 2>&1 | grep -E "ssh|error|refused"
```

Common causes and fixes:

| Error | Cause | Fix |
|-------|-------|-----|
| `Permission denied (publickey)` | SSH key not installed | `ssh-copy-id root@<host>` |
| `Connection refused` | sshd not running | Console access → `systemctl start sshd` |
| `Host key mismatch` | Host was reimaged | `ssh-keygen -R <host>` |
| `No route to host` | Network issue | `ping <host>`; check firewall/routing |

---

## firewalld

### Symptom: Service is running but port is closed from outside

```bash
# Check what zones and ports are active
firewall-cmd --list-all
ss -tlnp | grep <port>

# If the service is listening but firewalld blocks it:
firewall-cmd --permanent --add-port=<port>/tcp
firewall-cmd --reload

# Encode the fix in the playbook so it's repeatable
```

### Symptom: Firewall change locked out SSH

From the console (not SSH):

```bash
firewall-cmd --set-default-zone=public
firewall-cmd --add-service=ssh --permanent
firewall-cmd --reload
```

---

## rsyslog

### Symptom: Logs not arriving on monitor (servera)

**Step 1: Confirm rsyslog is running on forwarders:**

```bash
ansible app_servers,repo -m shell -a 'systemctl is-active rsyslog'
```

**Step 2: Confirm the forwarding config exists:**

```bash
ansible app_servers,repo -m shell \
  -a 'cat /etc/rsyslog.d/10-forward-mission.conf'
```

**Step 3: Confirm monitor is listening:**

```bash
ansible monitor -m shell -a 'ss -tlnp | grep 514'
```

**Step 4: Send a test message and check:**

```bash
ansible serverb -m shell -a 'logger -t test "connectivity check"'
sleep 2
ansible monitor -m shell -a 'grep "connectivity check" /var/log/mission-network/serverb.log'
```

**Step 5: Check firewall on monitor:**

```bash
ansible monitor -m shell -a 'firewall-cmd --list-ports | grep 514'
```

If 514 is missing: `firewall-cmd --permanent --add-port=514/tcp --add-port=514/udp && firewall-cmd --reload`

---

## nginx / Mission App

### Symptom: nginx fails to start

```bash
# Check the error
journalctl -u nginx -n 20 --no-pager

# Common causes:
# 1. Port conflict (another service holds the port)
ss -tlnp | grep <port>

# 2. SELinux blocking port bind
ausearch -m AVC -ts recent | grep nginx

# 3. Config syntax error
nginx -t
```

### SELinux blocks nginx on port 8080

```bash
# Check current http_port_t labels
semanage port -l | grep http_port_t

# If 8080 is missing, add it:
semanage port -a -t http_port_t -p tcp 8080
systemctl start nginx
```

### Custom document root access denied (403)

```bash
# Check file context
ls -Z /var/www/mission-app/

# Should show httpd_sys_content_t
# If not, apply and restore:
semanage fcontext -a -t httpd_sys_content_t "/var/www/mission-app(/.*)?"
restorecon -Rv /var/www/mission-app/
```

---

## SELinux (General)

### Standard SELinux investigation sequence

Always run this before assuming a config bug when a service fails:

```bash
# 1. Is SELinux the cause?
getenforce            # must be Enforcing for SELinux to block

# 2. What was denied?
ausearch -m AVC -ts recent 2>/dev/null | head -20

# 3. What does it mean?
sealert -a /var/log/audit/audit.log 2>/dev/null | head -40

# 4. Fix options (in order of preference):
#    a. semanage port / semanage fcontext (structured fixes)
#    b. restorecon (fix mislabeled files)
#    c. audit2allow -M (custom policy module — last resort)
#    NEVER: setenforce 0 in production
```

---

## Port Conflict: Cockpit on 9090

Symptom: Prometheus fails to start; `ss -tlnp` shows systemd
holding port 9090.

```bash
systemctl is-active cockpit.socket
# If active:
systemctl stop cockpit.socket
systemctl mask cockpit.socket
systemctl start prometheus
```

This conflict is handled by the `02-deploy-monitoring-stack.yml`
playbook in `linux-monitoring-ir-lab`. If you deploy that lab on
a new host, the playbook handles it automatically.

---

## Container Services (Quadlet)

### Symptom: Quadlet service fails to start after writing `.container` file

```bash
# Trigger Quadlet generator
systemctl daemon-reload

# Check if service was generated
systemctl list-unit-files | grep <service-name>

# If not listed: check the Quadlet file for syntax errors
# All Exec= directives must be a single line
cat /etc/containers/systemd/<service>.container
```

### Symptom: Container restarts repeatedly

```bash
# Check the failure reason
journalctl -u <service> -n 30 --no-pager | grep -E "error|failed|Error"

# Check if port is already in use
ss -tlnp | grep <port>

# Check if volume mount exists and has correct SELinux context
ls -Zd <volume-path>
```

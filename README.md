# virtualized-mission-network-lab

**Virtualized Secure Mission Network with Automated Linux Deployment**

A portfolio home lab that deploys and operates a simulated
mission-systems network across four Linux hosts with firewalld
zone-based network separation, centralized rsyslog logging, a
mission application tier, and Ansible-automated deployment and
validation.

---

## Purpose

Demonstrate infrastructure engineering skills for a mission-systems
context:

- Multi-host Linux network deployment and configuration
- Network separation via firewalld zones
- Centralized log aggregation with rsyslog
- Application deployment (nginx mission app)
- Ansible-driven automation for repeatable deployments
- End-to-end environment validation
- Change management documentation

---

## Architecture

```
                    +------------------+
                    | servera          |
                    | monitor01        |
                    | Prometheus/Grafana (from Lab 2)
                    | rsyslog receiver |
                    +--------+---------+
                             |
                    mgmt zone (SSH + admin)
                             |
          +------------------+------------------+
          |                                     |
+---------+--------+                 +----------+---------+
| serverb          |                 | serverc            |
| app01            |                 | app02              |
| nginx :8080      |                 | nginx :8080        |
| node_exporter    |                 | node_exporter      |
+---------+--------+                 +----------+---------+
          |                                     |
          +-------------+   +------------------->
                        |   |
                  +-----+---+------+
                  | serverd        |
                  | repo01         |
                  | local pkg repo |
                  +----------------+

Log flow: serverb/serverc/serverd → rsyslog TCP 514 → servera
```

See [architecture.md](architecture.md) for the full network and
security posture diagram.

---

## Network Zones

| Zone | Purpose | Hosts |
|------|---------|-------|
| mgmt-net (trusted) | SSH, Ansible admin access | all |
| app-net (public) | Mission app HTTP traffic | serverb, serverc |
| log-net (internal) | rsyslog forwarding to monitor | servera receiver |

Implemented via firewalld zones; each host only exposes ports
appropriate to its role.

---

## Technologies

- RHEL / Rocky / AlmaLinux
- Ansible (deployment, validation, change management)
- firewalld (zone-based access control)
- rsyslog (centralized logging)
- nginx (mission application placeholder)
- SELinux enforcing (all hosts)

---

## Repository Layout

```
virtualized-mission-network-lab/
├── README.md
├── architecture.md
├── ansible.cfg
├── inventory
├── group_vars/
│   └── all.yml
├── playbooks/
│   ├── 01-deploy-baseline.yml    # firewalld zones, SELinux confirm
│   ├── 02-deploy-logging.yml     # rsyslog forwarding + receiver
│   ├── 03-deploy-app.yml         # nginx mission app + SELinux ports
│   └── 04-validate-environment.yml
├── docs/
│   ├── deployment-checklist.md
│   ├── security-baseline.md
│   ├── troubleshooting-runbook.md
│   └── lessons-learned.md
└── screenshots/
    └── environment-validation.txt
```

---

## Quick Start

```bash
# Deploy the full mission network in sequence
ansible-playbook playbooks/01-deploy-baseline.yml
ansible-playbook playbooks/02-deploy-logging.yml
ansible-playbook playbooks/03-deploy-app.yml

# Validate end-to-end
ansible-playbook playbooks/04-validate-environment.yml 2>&1 | \
  tee screenshots/environment-validation-$(date +%F).txt
```

---

## Portfolio Proof

| File | What it shows |
|------|---------------|
| `screenshots/environment-validation.txt` | All validation checks passed |
| `playbooks/02-deploy-logging.yml` | Centralized rsyslog architecture |
| `playbooks/03-deploy-app.yml` | Mission app + SELinux port labeling |
| `docs/deployment-checklist.md` | Pre/post deployment procedure |
| `docs/security-baseline.md` | Security controls per host role |

---

## Resume Bullet

> Built a simulated mission-systems network across four RHEL hosts
> using Ansible to automate deployment of firewalld zone-based
> network separation, centralized rsyslog logging, and an nginx
> mission application with SELinux-enforced access controls.

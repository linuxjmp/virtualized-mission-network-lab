# Deployment Checklist

Use this checklist for every deployment of the mission network
environment. Check each item before advancing to the next phase.

---

## Phase 1: Pre-Deployment Checks

- [ ] Control node can ping all managed hosts:
  ```bash
  ansible -i inventory mission_network -m ping
  ```
- [ ] All hosts show SELinux in Enforcing mode:
  ```bash
  ansible mission_network -m shell -a 'getenforce'
  ```
- [ ] firewalld is active on all hosts:
  ```bash
  ansible mission_network -m shell -a 'systemctl is-active firewalld'
  ```
- [ ] Dry-run all playbooks before applying:
  ```bash
  ansible-playbook playbooks/01-deploy-baseline.yml --check --diff
  ansible-playbook playbooks/02-deploy-logging.yml  --check --diff
  ansible-playbook playbooks/03-deploy-app.yml      --check --diff
  ```

---

## Phase 2: Baseline Deployment

- [ ] Run baseline playbook:
  ```bash
  ansible-playbook playbooks/01-deploy-baseline.yml
  ```
- [ ] Confirm no failures in PLAY RECAP
- [ ] Verify firewall ports on app servers:
  ```bash
  ansible app_servers -m shell -a 'firewall-cmd --list-ports'
  ```
- [ ] Verify firewall ports on monitor:
  ```bash
  ansible monitor -m shell -a 'firewall-cmd --list-ports'
  ```

---

## Phase 3: Logging Deployment

- [ ] Run logging playbook:
  ```bash
  ansible-playbook playbooks/02-deploy-logging.yml
  ```
- [ ] Confirm rsyslog is listening on TCP 514 on monitor:
  ```bash
  ansible monitor -m shell -a 'ss -tlnp | grep 514'
  ```
- [ ] Send a test log message from each forwarder:
  ```bash
  ansible app_servers,repo -m shell \
    -a 'logger -t deploy-test "test message from $(hostname)"'
  ```
- [ ] Confirm test messages appear on monitor:
  ```bash
  ansible monitor -m shell -a 'ls /var/log/mission-network/'
  ansible monitor -m shell \
    -a 'grep deploy-test /var/log/mission-network/*.log'
  ```

---

## Phase 4: Application Deployment

- [ ] Run app deployment playbook:
  ```bash
  ansible-playbook playbooks/03-deploy-app.yml
  ```
- [ ] Confirm nginx is active on app servers:
  ```bash
  ansible app_servers -m shell -a 'systemctl is-active nginx'
  ```
- [ ] Test the mission app HTTP response from control node:
  ```bash
  curl -s -o /dev/null -w "%{http_code}" http://serverb:8080/
  curl -s -o /dev/null -w "%{http_code}" http://serverc:8080/
  ```
  Expected: `200` on both.
- [ ] Confirm SELinux port label was applied:
  ```bash
  ansible app_servers -m shell \
    -a 'semanage port -l | grep http_port_t | grep 8080'
  ```

---

## Phase 5: End-to-End Validation

- [ ] Run the validation playbook and save output:
  ```bash
  ansible-playbook playbooks/04-validate-environment.yml 2>&1 | \
    tee screenshots/environment-validation-$(date +%F).txt
  ```
- [ ] Confirm PLAY RECAP shows `failed=0` for all hosts
- [ ] Archive the validation output in `screenshots/`

---

## Rollback Steps

If any phase fails:

1. Identify the failing task from the PLAY RECAP output.
2. Fix the underlying issue (see
   [docs/troubleshooting-runbook.md](troubleshooting-runbook.md)).
3. Re-run the failed playbook — all playbooks are idempotent and
   safe to re-run from the beginning of the phase.
4. If the failure is in a firewall change that locked out SSH,
   access the console and run:
   ```bash
   firewall-cmd --set-default-zone=public
   firewall-cmd --add-service=ssh --permanent
   firewall-cmd --reload
   ```

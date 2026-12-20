# Ansible Linux baseline lab
Read-only Ansible role demonstrating inventory, facts, role defaults, idempotent reporting and automation workflow. Does not install software, change users, alter firewalls or require privilege escalation.
## Run in a Linux test VM
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ansible-playbook -i inventory.ini playbook.yml --syntax-check
ansible-playbook -i inventory.ini playbook.yml --check
```
The default inventory targets localhost. Review the host list before any modification. The role checks memory/CPU targets and reports distribution/service manager. Thresholds are lab defaults and not compliance requirements.
## Structure
`inventory.ini` -> `playbook.yml` -> `roles/linux_baseline/tasks/main.yml`.
CI is configured for syntax validation and check-mode execution; the workflow must run on GitHub after publishing.

See the [lab checklist](docs/lab-checklist.md) for preflight and threshold override examples. Mounts discovered by facts are also reported.

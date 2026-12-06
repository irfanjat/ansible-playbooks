# ansible-playbooks

Small Ansible playbook examples for basic Linux host tasks (copy a file, print a message, manage files/directories).

## Overview

- **Status:** example playbooks; intended to be run against hosts you define in an inventory.
- **Playbooks:**
  - `hello.yml` — prints a greeting with `ansible.builtin.debug`.
  - `copy_file.yml` — copies a local file to remote hosts (paths/owner overridable via vars).
  - `module.yml` — ensures a file and directory exist with given permissions.

## Architecture

```mermaid
flowchart LR
  Operator[Operator machine\nAnsible installed] -->|ansible-playbook -i inventory.ini| Ansible[Ansible]
  Ansible -->|SSH| S1[Server host 1]
  Ansible -->|SSH| S2[Server host N]
  subgraph Playbooks
    H[hello.yml]
    C[copy_file.yml]
    M[module.yml]
  end
  Ansible --- Playbooks
```

## Prerequisites

- Ansible installed on the control machine
- SSH access to target hosts
- Python available on managed hosts (typical for Ansible modules)

## Setup

```bash
git clone https://github.com/irfanjat/ansible-playbooks.git
cd ansible-playbooks
cp inventory.ini.example inventory.ini
# Edit inventory.ini with your hosts/user
```

Example inventory (`inventory.ini.example`):

```ini
[servers]
# server1 ansible_host=203.0.113.10 ansible_user=ubuntu
```

## Run playbooks

```bash
ansible-playbook -i inventory.ini hello.yml
ansible-playbook -i inventory.ini copy_file.yml
ansible-playbook -i inventory.ini module.yml
```

`copy_file.yml` variables you can override:

```bash
ansible-playbook -i inventory.ini copy_file.yml \
  -e "src_file=./myfile.txt dest_dir=/tmp/ file_owner=ubuntu file_group=ubuntu"
```

## Verification

- Syntax check (no remote hosts needed): `ansible-playbook --syntax-check hello.yml copy_file.yml module.yml`
- A real run requires reachable hosts in your inventory; review changes with `--check --diff` first.

## Notes / limitations

- Playbooks target the `servers` host group; update the inventory or playbook `hosts:` to match your environment.
- `copy_file.yml` defaults to copying `./myfile.txt` if `src_file` is not provided; create/point to a real file before running.
- `module.yml` uses `become: true` and creates `/tmp/newfile.txt` and `/tmp/myfolder` on remote hosts. Run with care and review paths/ownership for your systems.
- No secrets should be stored in this repo; use Ansible Vault or environment-based credentials for sensitive values.

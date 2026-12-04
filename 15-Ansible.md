# Ansible Interview Handbook

> **Target Audience:** 3–7 Years Experience
> **Role:** DevOps Engineer / SRE / Automation Engineer
> **Interview Weightage:** ⭐⭐⭐⭐⭐

---

## Table of Contents

- [1. What is Ansible?](#1-what-is-ansible)
- [2. Installation & Setup](#2-installation--setup)
- [3. Ad-Hoc Commands](#3-ad-hoc-commands)
- [4. Playbooks & YAML Basics](#4-playbooks--yaml-basics)
- [5. Modules](#5-modules)
- [6. Conditionals & Loops](#6-conditionals--loops)
- [7. Roles & Collections](#7-roles--collections)
- [8. Tower & AWX](#8-tower--awx)
- [9. Vault & Secrets Management](#9-vault--secrets-management)
- [10. Troubleshooting](#10-troubleshooting)
- [11. Common Interview Questions](#11-common-interview-questions)
- [12. Oracle DevOps Positioning](#12-oracle-devops-positioning)
- [13. 5-Minute Quick Revision Table](#13-5-minute-quick-revision-table)

---

## 1. What is Ansible?

Ansible is an open-source automation platform for IT tasks such as configuration management, application deployment, and orchestration. It uses YAML syntax for playbooks and agents are **not** required on remote nodes (agentless architecture).

### Key Features

| Feature | Description |
| ------- | ----------- |
| Agentless | No agents required on managed nodes |
| YAML Syntax | Human-readable playbooks |
| Idempotent | Same result whether run once or many times |
| Push-based | Connects via SSH/WinRM to execute |
| Extensible | 1000+ built-in modules |
| declarative | Describe desired state, not steps |

### Ansible Architecture

```text
Control Node          Managed Nodes
  │                       │
  ├─ Inventory (hosts)  │
  ├─ Playbooks          │
  ├─ Modules            │
  └─ Plugins            │
                      │
                      ├─ /bin/bash
                      ├─ /usr/bin/python
                      └─ Windows PowerShell
```

### Use Cases

| Use Case | Description |
| -------- | ----------- |
| Configuration Management | Ensure consistent config across servers |
| Application Deployment | Deploy apps to multiple environments |
| Orchestration | Coordinate complex multi-tier deployments |
| Cloud Provisioning | Create/remove resources on AWS/Azure/GCP |
| Security & Compliance | enforce baseline configurations |
| Network Automation | Configure switches and routers |

## 2. Installation & Setup

### Installing Ansible

```bash
# macOS
brew install ansible

# Ubuntu/Debian
sudo apt update
sudo apt install ansible

# RHEL/CentOS
sudo yum install epel-release
sudo yum install ansible

# Using pip
pip install ansible

# Verify installation
ansible --version
```

### Configuration File (`ansible.cfg`)

```ini
[defaults]
inventory = /etc/ansible/hosts
library = /usr/local/lib/ansible/plugins/modules
module_utils = /usr/local/lib/ansible/plugins/module_utils
roles_path = /etc/ansible/roles
host_key_checking = False

[privilege_escalation]
become = True
become_method = sudo

[privilege_escalation_user]
name = root
```

### Inventory File

```ini
# Static inventory
[webservers]
web1.example.com ansible_user=deploy
web2.example.com ansible_user=deploy

[databases]
db1.example.com ansible_user=admin

# Group groups
[all:vars]
ansible_python_interpreter=/usr/bin/python3

# Dynamic inventory
# ansible-inventory --list -i <dynamic_script>
```

## 3. Ad-Hoc Commands

### Common Ad-Hoc Commands

```bash
# Ping all hosts
ansible all -m ping

# Run command on all hosts
ansible all -a "/usr/bin/uptime"

# Copy file to all hosts
ansible all -m copy -a "src=/etc/hosts dest=/tmp/hosts"

# Get facts about hosts
ansible all -m setup

# Restart service on webservers
ansible webservers -m service -a "name=httpd state=restarted"

# Find all .log files on hosts
ansible all -find -name "*.log"

# Disable a host
ansible webservers -m command -a "touch /etc/disabled"
```

### Ad-Hoc with become (Privilege Escalation)

```bash
# Run as root
ansible all -b -m ping

# Run as specific user
ansible all -u deploy -m ping

# With sudo and password
ansible all --ask-become-pass -m service -a "name=nginx state=started"
```

## 4. Playbooks & YAML Basics

### Playbook Structure

```yaml
---
- name: Install and start nginx
  hosts: webservers
  become: yes
  vars:
    nginx_port: 80
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx service
      service:
        name: nginx
        state: started

    - name: Ensure firewall is open
      firewalld:
        port: "{{ nginx_port }}/tcp"
        state: enabled
```

### YAML Basics

```yaml
# Comments start with #
key: value
list:
  - item1
  - item2
dict:
  key1: value1
  key2: value2

# Lists of dictionaries
services:
  - name: nginx
    port: 80
    state: started
  - name: redis
    port: 6379
    state: present
```

### Handlers (Triggered Tasks)

```yaml
- name: Restart service after config change
  service:
    name: nginx
    state: restarted
  listen: "restart nginx"

# Trigger handler
- name: Update config template
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: "restart nginx"
```

### Tags

```yaml
- name: Full setup
  hosts: webservers
  tasks:
    - name: Install nginx
      apt: name=nginx state=present
      tags: [install, nginx]

    - name: Copy config
      template: src=nginx.conf.j2 dest=/etc/nginx/nginx.conf
      tags: [config]

# Run with tag
ansible-playbook site.yml --tags "install"
```

## 5. Modules

### Commonly Used Modules

| Module | Purpose | Example |
| ------ | ------- | ------- |
| `apt` | Package management (Debian/Ubuntu) | `apt: name=nginx state=present` |
| `yum` | Package management (RHEL/CentOS) | `yum: name=nginx state=present` |
| `service` | Service management | `service: name=nginx state=started` |
| `copy` | Copy files to remote hosts | `copy: src=nginx.conf dest=/etc/nginx/nginx.conf` |
| `template` | Copy templates (Jinja2) | `template: src=nginx.conf.j2 dest=/etc/nginx/nginx.conf` |
| `setup` | Gather facts | `setup` |
| `file` | File/directory management | `file: path=/etc/nginx state=directory` |
| `lineinfile` | Ensure specific line in file | `lineinfile: dest=/etc/hosts line="10.0.0.1 server1"` |
| `debug` | Print debugging info | `debug: msg="Hello Ansible"` |
| `command` | Execute command | `command: /usr/bin/yum install -y nginx` |
| `file` | Manage files and directories | `file: path=/data state=directory mode=0755` |

### Module Parameters

```yaml
- name: Create directory with specific permissions
  file:
    path: /opt/app/data
    state: directory
    owner: appuser
    group: appgroup
    mode: '0755'

- name: Ensure package is present
  yum:
    name:
      - nginx
      - python3
      - vim
    state: present
```

## 6. Conditionals & Loops

### Conditionals (when)

```yaml
- name: Install package only on RedHat
  yum:
    name: nginx
    state: present
  when: ansible_facts['os_family'] == "RedHat"

- name: Copy different configs per OS
  copy:
    src: "nginx_{{ ansible_os }}.conf.j2"
    dest: /etc/nginx/nginx.conf
  when: ansible_os == "Debian"
```

### Loops (with_items, loop)

```yaml
# Old syntax
- name: Install packages
  yum:
    name: "{{ item }}"
    state: present
  with_items:
    - nginx
    - python3
    - vim

# New syntax (YAML 1.2+)
- name: Install packages
  yum:
    name:
      - nginx
      - python3
      - vim
    state: present
  loop:
    - nginx
    - python3
    - vim
```

### Loop with Index

```yaml
- name: Create users with UIDs
  user:
    name: "{{ item.name }}"
    uid: "{{ item.uid }}"
  loop:
    - { name: alice, uid: 1001 }
    - { name: bob, uid: 1002 }
```

### Conditional Loop Execution

```yaml
- name: Process only enabled services
  service:
    name: "{{ item }}"
    state: "{{ item.enabled | ternary('started', 'stopped') }}"
  loop:
    - { name: nginx, enabled: true }
    - { name: redis, enabled: false }
  when: item.enabled | bool
```

## 7. Roles & Collections

### Role Structure

```text
roles/
  webserver/
    tasks/       # main.yml - tasks for this role
    handlers/    # main.yml - handlers
    templates/   # nginx.conf.j2 - template files
    files/       # custom/files.tar.gz - static files
    vars/        # main.yml - default variables
    defaults/    # main.yml - default (overridable) vars
    metadata.yml - role dependencies and metadata
    meta/        # additional role info
    tests/       # integration test playbooks
```

### Role Example (simplified)

```yaml
# tasks/main.yml
---
- name: Install nginx
  apt:
    name: nginx
    state: present

- name: Copy configuration
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Restart nginx
```

### Collections (Ansible 2.0+)

```bash
# Install a collection
ansible-galaxy collection install community.cisco

# List installed collections
ansible-galaxy collection list

# Use in playbook
- hosts: all
  collections:
    - community.general
    - ansible.posix

# Reference module
- name: Something
  community.general.module_name:
    param: value
```

### Galaxy

```bash
# Install role from Galaxy
ansible-galaxy install geerlingguy.docker

# Role structure from Galaxy
# galaxy.yml contains author, description, comnpatibility

# Search roles
ansible-galaxy search nginx

# Publish role
ansible-galaxy init my-awesome-role
```

## 8. Tower & AWX

### Ansible Tower (Commercial)

| Feature | Description |
| -------- | ----------- |
| Web UI | Browser-based dashboard |
| Role-Based Access Control | Fine-grained permissions |
| Job Scheduling | Schedule playbook execution |
| Inventory Management | Visual inventory editor |
| Auditing | Complete action history |
| API | RESTful API for integration |
| Workflow | Multi-job workflows |

### AWX (Open Source)

- Web UI for Ansible Engine
- Formerly known as Tower Community Edition
- Manages playbooks, inventories, credentials
- Supports job scheduling and scaling

### Tower vs AWX

| Aspect | Tower | AWX |
| -------- | ------ | ---- |
| **License** | Commercial (proprietary) | Apache 2.0 (open source) |
| **Support** | Red Hat supported | Community supported |
| **Features** | Full feature set | Core features |
| **Scale** | Enterprise-grade | Small to medium |
| **Price** | $$$ | Free |
```

## 9. Vault & Secrets Management

### Ansible Vault

```bash
# Create encrypted file
ansible-vault create secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# View encrypted file (prompt for password)
ansible-vault view secrets.yml

# Encrypt existing file
ansible-vault encrypt existing-file.yml

# Decrypt file
ansible-vault decrypt decrypted-file.yml

# Run playbook with vault password
ansible-playbook site.yml --ask-vault-pass

# Vault ID (multiple vault passwords)
ansible-playbook site.yml --vault-id @prompt
```

### Vault File Example

```yaml
db_password: "supersecret123"
api_key: "sk-abc123..."
private_key: |
  -----BEGIN PRIVATE KEY-----
  MIIEpAIBAAK...
  -----END PRIVATE KEY-----
```

### Vault Integration in Playbooks

```yaml
- hosts: all
  vars_files:
    - vault.yml  # This file is encrypted!
  tasks:
    - name: Decrypt and use password
      debug:
        msg: "DB Password: {{ db_password }}"
```

### Best Practices

- ✅ **Never commit vault files to Git** - keep them secure
- ✅ **Use environment variables** for vault passwords in CI/CD
- ✅ **Rotate secrets regularly** - automate with CI/CD
- ✅ **Use vault IDs** for multiple encryption keys
- ❌ **Don't use `--ask-vault-pass` in automated pipelines** - use `ANSIBLE_VAULT_PASSWORD_FILE`
```

## 10. Troubleshooting

### Common Issues & Fixes

| Symptom | Likely Cause | Fix |
| ------- | ------------ |-----|
| `UNREACHABLE!` | SSH connectivity issue | Check firewall, SSH key, ansible_user |
| `MODULE_NOT_FOUND` | Missing Python module | Install python3, use `ansible_python_interpreter` |
| `fatal: [host] => failed to parse` | YAML syntax error | Validate with `ansible-playbook --syntax-check` |
| `failed to flush legacy cache` | Old cache files | Remove `~/.ansible/cache` |
| `no such file or directory` | Wrong path in task | Use absolute paths or `directory` module first |
| `handler not found` | Handler name mismatch | Ensure handler name matches `listen` directive |
| `int too large to convert` | Numeric overflow | Check variable types and ranges |

### Debug Mode

```bash
# Verbose output
ansible-playbook site.yml -v

# More verbose
ansible-playbook site.yml -vvvv

# Show fact gathering
ansible-playbook site.yml --step

# Check handler execution
ansible-playbook site.yml --force-handlers

# Debug specific task
ansible-playbook site.yml --limit host_name
```

### Gathering Facts

```bash
# Print all facts for a host
ansible host_name -m setup

# Specific fact
ansible host_name -m setup -a "filter=ansible_os"
```

## 11. Common Interview Questions

### Q1. What is Ansible and how does it work?

**Answer:** Ansible is an open-source automation tool for configuration management, application deployment, and orchestration. It works over SSH (Linux) or WinRM (Windows) without requiring agents on managed nodes. It uses YAML playbooks to describe desired state, and the control node pushes modules to remote nodes to execute tasks.

### Q2. What are Ansible Idempotency?

**Answer:** Idempotency means running the same Ansible task multiple times produces the same result. Modules check the current state before making changes - if the desired state already exists, no changes are made. This ensures safe re-running and supports configuration drift prevention.

### Q3. Explain the difference between `copy` and `template` modules.

**Answer:** `copy` simply copies a file from the control node to managed nodes. `template` uses Jinja2 templating to process variables and conditionals in the file before copying, allowing dynamic configuration based on host facts or playbook variables.

### Q4. What are Ansible Facts?

**Answer:** Facts are collected system information from managed nodes (OS, IP addresses, memory, etc.) gathered via the `setup` module. They can be used in playbooks for conditionals, such as `when: ansible_os == "Debian"`.

### Q5. What is the difference between `notify` and `listen`?

**Answer:** `notify` triggers a handler when a task changes state. `listen` defines the handler name that gets triggered. The handler runs only once even if multiple tasks notify it during a single playbook run.

### Q6. How do you manage secrets in Ansible?

**Answer:** Use Ansible Vault to encrypt sensitive data (passwords, keys, certificates). Vault files are binary-encrypted YAML. In CI/CD, use `ANSIBLE_VAULT_PASSWORD_FILE` environment variable. Never commit plain-text secrets to version control.

### Q7. Explain Ansible Galaxy.

**Answer:** Galaxy is a repository for sharing Ansible roles and collections. Users can `ansible-galaxy install` roles created by the community. A typical role structure includes tasks, handlers, templates, files, vars, defaults, and metadata.

### Q8. What is the difference between `apt` and `yum` modules?

**Answer:** `apt` is for Debian/Ubuntu systems, `yum` is for RHEL/CentOS/Fedora. Both manage package installation/removal/updates but use different package managers. Both support `state: present`/`absent` and version pinning.

### Q9. How do you optimize Ansible performance?

**Answer:** Use `connection: local` for local tasks, `forks` parallelism setting, fact caching, `delegate_to` for offloading, `block` for structured error handling, `persistent` connections, and minimize module arguments. Use `ansible-galaxy` collections for tested roles.

### Q10. What is a Playbook vs Role?

**Answer:** A playbook is a YAML file that maps hosts to roles/tasks. A role is a structured collection of tasks, files, templates, and variables with a standard directory layout. Playbooks orchestrate runs; roles provide reusable, modular units of automation.
```

## 12. Oracle DevOps Positioning

**Interview Answer:**

At Oracle, I leveraged Ansible for infrastructure automation and configuration management across multi-cloud environments. We used Ansible playbooks to provision servers, deploy applications, and enforce compliance policies. With Tower/AWX, we managed complex workflows for onboarding new environments, and Ansible Vault secured sensitive data like database passwords and API keys. Ansible's agentless architecture reduced overhead, and idempotent playbooks ensured consistent state across development, testing, and production environments.

**STAR Example (Multi-Cloud Environment Provisioning):**

- **Situation:** Oracle was expanding to multiple cloud providers (AWS, Azure, GCP) and needed consistent networking, security, and application deployment across all platforms.
- **Task:** Build an automation framework to provision identical base environments on each cloud provider with proper networking, IAM roles, and monitoring stacks.
- **Action:** I designed Ansible roles using `community.aws`, `azure.rm`, and `google.cloud` collections. Created playbooks that accepted environment variables (dev/staging/prod) and used `ansible.posix` modules for cross-platform consistency. Implemented Vault for secrets management and Tower for workflow orchestration. Validated idempotency by running playbooks multiple times.
- **Result:** Reduced environment provisioning time from 2+ days to 4 hours. Achieved 95% consistency across cloud providers. Team could spin up new environments on-demand without manual intervention.
```

## 13. 5-Minute Quick Revision Table

| Topic | Key Point |
| ----- | --------- |
| Ansible | Agentless automation platform |
| Architecture | Control node + Managed nodes via SSH/WinRM |
| Inventory | List of managed hosts/groups |
| Playbooks | YAML describing desired state |
| Modules | Automation units (~1000+) |
| Idempotent | Safe to re-run |
| Vault | Encrypted secrets |
| Tower/AWX | Web UI + workflow management |
| Galaxy | Role/collection sharing repository |

| Ad-Hoc | `ansible all -m ping` |
| Playbook | `ansible-playbook site.yml` |
| Tags | `--tags "install"` |
| Become | `-b` or `--ask-become-pass` |
| Vault | `ansible-vault edit secrets.yml` |
| Collections | `galaxy install community.general` |
| Loops | `loop: [item1, item2]` |
| Conditionals | `when: condition` |

| Ansible | Agentless Automation |
| Control Node | Machine running Ansible |
| Managed Node | Target machine being managed |
| Inventory | List of managed hosts |
| Playbook | YAML automation script |
| Module | Single task unit |
| Idempotent | Safe to re-run |
| Vault | Encrypted secrets |
| Tower | Commercial UI |
| AWX | Open source UI |
| Galaxy | Community repository |
```

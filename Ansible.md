## Core concepts

|Term|Description|
|---|---|
|Control node|Your machine — Ansible installed here, runs playbooks|
|Managed node|Target servers — no Ansible needed, only SSH + Python|
|Inventory|File listing all managed nodes|
|Playbook|YAML file describing tasks to run|
|Play|Mapping of tasks to a group of hosts|
|Task|Single call to a module|
|Module|Built-in function (apt, service, copy, user, etc.)|
|Handler|Task that only runs when notified by another task|
|Facts|Auto-collected host info available as variables|

**Key advantage:** Agentless — connects via plain SSH, nothing installed on managed nodes.

---

## Installation

```bash
sudo apt update
sudo apt install ansible -y
ansible --version
```

Install only on the **control node**.

---

## Inventory

### INI format (most common)

```ini
# Ungrouped host
192.168.1.10

# Named host
webserver1 ansible_host=192.168.1.10

# Groups
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ubuntu
web2 ansible_host=192.168.1.11 ansible_user=ubuntu

[databases]
db1 ansible_host=192.168.1.20 ansible_user=ubuntu

# Group variables
[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/mykey.pem

# Group of groups
[production:children]
webservers
databases
```

### For AWS EC2

```ini
[webservers]
ec2 ansible_host=<public-ip> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/mykey.pem
```

### Host variable reference

|Variable|Purpose|
|---|---|
|`ansible_host`|IP or hostname to connect to|
|`ansible_user`|SSH username|
|`ansible_port`|SSH port (default 22)|
|`ansible_ssh_private_key_file`|Path to .pem key|
|`ansible_python_interpreter`|Python path on managed node|

### Targeting hosts

```bash
ansible all                          # every host
ansible webservers                   # one group
ansible 'webservers:databases'       # multiple groups
ansible 'all:!databases'             # all except databases
ansible web1                         # single host
```

---

## Ad-hoc commands

```bash
# Syntax
ansible <target> -i <inventory> -m <module> -a "<args>" -b

# Connectivity test
ansible all -m ping

# Shell commands
ansible all -m shell -a "uptime"
ansible all -m shell -a "df -h"
ansible all -m shell -a "free -m"

# Copy file
ansible all -m copy -a "src=/local/file.txt dest=/remote/file.txt"

# Install package
ansible webservers -m apt -a "name=nginx state=present" -b
ansible webservers -m apt -a "name=nginx state=absent" -b      # remove
ansible webservers -m apt -a "update_cache=yes" -b             # apt update

# Manage services
ansible webservers -m service -a "name=nginx state=started" -b
ansible webservers -m service -a "name=nginx state=stopped" -b
ansible webservers -m service -a "name=nginx state=restarted" -b
ansible webservers -m service -a "name=nginx enabled=yes" -b

# Create file / directory
ansible all -m file -a "path=/tmp/test state=touch"
ansible all -m file -a "path=/opt/myapp state=directory mode=0755" -b

# Gather facts
ansible all -m setup
ansible all -m setup -a "filter=ansible_os_family"
```

### Output states

|State|Meaning|
|---|---|
|SUCCESS changed: false|Task ran, server already in desired state|
|SUCCESS changed: true|Task ran and made a change|
|FAILED|Task failed — check msg field|
|UNREACHABLE|SSH connection failed|

**Idempotency** — running the same command twice gives the same result. Second run shows `changed: false`.

---

## Running playbooks

```bash
ansible-playbook playbook.yml
ansible-playbook -i inventory.ini playbook.yml
ansible-playbook -i inventory.ini playbook.yml -v         # verbose
ansible-playbook -i inventory.ini playbook.yml --check    # dry run
ansible-playbook -i inventory.ini playbook.yml --diff     # show changes
ansible-playbook -i inventory.ini playbook.yml -e "port=8080"  # extra vars
```

### PLAY RECAP

```
web1 : ok=4  changed=2  unreachable=0  failed=0
```

Want: `failed=0` and `unreachable=0`

---

## Playbook structure

```yaml
---
- name: Play name
  hosts: webservers
  become: yes                        # run as sudo

  vars:
    app_port: 5000
    app_dir: /opt/myapp

  tasks:
    - name: Task name
      module_name:
        param: value

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

---

## Core modules

```yaml
# apt — packages
apt:
  name: nginx
  state: present      # present / absent / latest
  update_cache: yes

# apt — multiple packages
apt:
  name:
    - nginx
    - git
    - python3
  state: present

# service
service:
  name: nginx
  state: started      # started / stopped / restarted / reloaded
  enabled: yes

# copy
copy:
  src: ./file.conf
  dest: /etc/nginx/nginx.conf
  owner: root
  group: root
  mode: '0644'

# template (renders Jinja2 variables)
template:
  src: ./nginx.conf.j2
  dest: /etc/nginx/nginx.conf

# file
file:
  path: /opt/myapp
  state: directory    # directory / touch / absent
  mode: '0755'

# shell
shell: echo "hello" >> /tmp/log.txt

# git
git:
  repo: https://github.com/you/myapp.git
  dest: /opt/myapp
  version: main

# debug
debug:
  msg: "Value is {{ variable }}"

debug:
  var: ansible_default_ipv4
```

---

## Handlers

Run only when notified — used for restarts after config changes:

```yaml
tasks:
  - name: Copy nginx config
    copy:
      src: ./nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: Restart nginx        # only triggers if task changed something

handlers:
  - name: Restart nginx
    service:
      name: nginx
      state: restarted
```

---

## Variables

```yaml
# In playbook
vars:
  app_port: 5000
  app_dir: /opt/myapp

# Usage
"{{ app_port }}"
"{{ app_dir }}/app.py"
"{{ var | default('fallback') }}"
```

### Variable files

```
project/
├── group_vars/
│   ├── all.yml           # all hosts
│   └── webservers.yml    # webservers group only
└── host_vars/
    └── web1.yml          # web1 only
```

### Priority (lowest → highest)

```
inventory vars → playbook vars → group_vars → host_vars → -e cli vars
```

---

## Facts (auto-collected)

```yaml
ansible_hostname                    # web1
ansible_os_family                   # Debian
ansible_distribution                # Ubuntu
ansible_distribution_version        # 22.04
ansible_default_ipv4.address        # 192.168.1.10
ansible_memtotal_mb                 # 2048
ansible_processor_vcpus             # 2
```

```bash
ansible web1 -m setup               # see all facts for a host
```

---

## Conditionals — `when`

```yaml
# Single condition
when: ansible_os_family == "Debian"

# AND — both true
when:
  - ansible_os_family == "Debian"
  - ansible_memtotal_mb >= 1024

# OR
when: ansible_distribution == "Ubuntu" or ansible_distribution == "Debian"
```

---

## Register — capture output

```yaml
- name: Check service
  shell: systemctl is-active myapp
  register: app_status
  ignore_errors: yes

- name: Use result
  debug:
    msg: "{{ app_status.stdout }}"

- name: Conditional on result
  service:
    name: myapp
    state: started
  when: app_status.stdout != "active"
```

|Field|Value|
|---|---|
|`.stdout`|Command output|
|`.rc`|Return code (0 = success)|
|`.failed`|Boolean|

---

## Loops

```yaml
# Simple list
loop:
  - nginx
  - git
  - python3

# List of dicts
loop:
  - { name: alice, shell: /bin/bash }
  - { name: bob,   shell: /bin/bash }

# Loop over variable
loop: "{{ packages }}"

# Merge two lists
loop: "{{ web_packages + app_packages }}"

# With index
loop_control:
  index_var: loop_idx
```

`{{ item }}` = current loop value. `with_items` is old style — use `loop` (Ansible 2.5+).

---

## User management

```yaml
# Create user
user:
  name: alice
  shell: /bin/bash
  home: /home/alice
  create_home: yes
  groups: [sudo, docker]
  append: yes              # append groups, don't replace
  state: present

# System user (no login)
user:
  name: myapp
  system: yes
  shell: /usr/sbin/nologin

# Set password (hashed)
user:
  name: alice
  password: "{{ 'mypassword' | password_hash('sha512') }}"

# Delete user
user:
  name: alice
  state: absent
  remove: yes              # also removes home dir

# Group
group:
  name: developers
  state: present

# SSH key
authorized_key:
  user: alice
  state: present
  key: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
```

---

## Complete real examples

### Install and start Apache

```yaml
---
- name: Web server setup
  hosts: webservers
  become: yes
  tasks:
    - name: Update apt
      apt:
        update_cache: yes

    - name: Install Apache
      apt:
        name: apache2
        state: present

    - name: Start and enable Apache
      service:
        name: apache2
        state: started
        enabled: yes
```

### Create multiple users with SSH keys

```yaml
---
- name: User management
  hosts: all
  become: yes
  vars:
    users:
      - name: alice
        groups: [sudo, docker]
        key: "ssh-rsa AAAA... alice@laptop"
      - name: deploy
        groups: [www-data]
        key: "ssh-rsa AAAA... deploy@ci"
  tasks:
    - name: Create users
      user:
        name: "{{ item.name }}"
        shell: /bin/bash
        groups: "{{ item.groups }}"
        append: yes
        state: present
      loop: "{{ users }}"

    - name: Add SSH keys
      authorized_key:
        user: "{{ item.name }}"
        key: "{{ item.key }}"
        state: present
      loop: "{{ users }}"
```

### Deploy Flask app

```yaml
---
- name: Deploy Flask app
  hosts: webservers
  become: yes
  vars:
    app_dir: /opt/myapp
  tasks:
    - name: Install dependencies
      apt:
        name: [python3, python3-pip, git]
        state: present
        update_cache: yes

    - name: Clone repo
      git:
        repo: https://github.com/you/myapp.git
        dest: "{{ app_dir }}"
        version: main

    - name: Install Python packages
      shell: pip3 install -r {{ app_dir }}/requirements.txt

    - name: Start app service
      service:
        name: myapp
        state: started
        enabled: yes
```
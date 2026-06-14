# Day 70 - Variables, Facts, Conditionals and Loops in Ansible

## Objective

Today's goal was to make Ansible playbooks dynamic and reusable by using:

* Variables
* group_vars and host_vars
* Ansible Facts
* Conditionals (`when`)
* Loops (`loop`)
* Register and Debug

This allows the same playbook to behave differently depending on the host, operating system, environment, or inventory group.

---

# Task 1: Variables in Playbooks

## File: `variables-demo.yml`

```yaml
---
- name: Variable demo
  hosts: all
  become: true

  vars:
    app_name: terraweek-app
    app_port: 8080
    app_dir: "/opt/{{ app_name }}"
    packages:
      - git
      - curl
      - wget

  tasks:
    - name: Print app details
      debug:
        msg: "Deploying {{ app_name }} on port {{ app_port }} to {{ app_dir }}"

    - name: Create application directory
      file:
        path: "{{ app_dir }}"
        state: directory
        mode: '0755'

    - name: Install required packages
      yum:
        name: "{{ packages }}"
        state: present
```

## Execution

```bash
ansible-playbook variables-demo.yml
```

### Output

```text
Deploying terraweek-app on port 8080 to /opt/terraweek-app
```

---

## Override Variables from CLI

```bash
ansible-playbook variables-demo.yml \
-e "app_name=my-custom-app app_port=9090"
```

### Output

```text
Deploying my-custom-app on port 9090 to /opt/my-custom-app
```

### Verification

CLI variables successfully override playbook variables.

---

# Task 2: group_vars and host_vars

## Directory Structure

```text
ansible-practice/
│
├── inventory.ini
├── ansible.cfg
│
├── group_vars/
│   ├── all.yml
│   ├── web.yml
│   └── db.yml
│
├── host_vars/
│   └── web-server.yml
│
└── playbooks/
    └── site.yml
```

---

## group_vars/all.yml

```yaml
---
ntp_server: pool.ntp.org
app_env: development

common_packages:
  - vim
  - htop
  - tree
```

---

## group_vars/web.yml

```yaml
---
http_port: 80
max_connections: 1000

web_packages:
  - nginx
```

---

## group_vars/db.yml

```yaml
---
db_port: 3306

db_packages:
  - mysql-server
```

---

## host_vars/web-server.yml

```yaml
---
max_connections: 2000
custom_message: "This is the primary web server"
```

---

## playbooks/site.yml

```yaml
---
- name: Apply common config
  hosts: all
  become: true

  tasks:
    - name: Install common packages
      yum:
        name: "{{ common_packages }}"
        state: present

    - name: Show environment
      debug:
        msg: "Environment: {{ app_env }}"

- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Show web config
      debug:
        msg: "HTTP port: {{ http_port }}, Max connections: {{ max_connections }}"

    - name: Show host-specific message
      debug:
        msg: "{{ custom_message }}"
```

---

## Variable Precedence

Lowest to Highest Priority

```text
Role Defaults
    ↓
group_vars/all
    ↓
group_vars/<group>
    ↓
host_vars/<host>
    ↓
Playbook Vars
    ↓
Task Vars
    ↓
Extra Vars (-e)
```

### Example

```yaml
group_vars/web.yml

max_connections: 1000
```

```yaml
host_vars/web-server.yml

max_connections: 2000
```

Output:

```text
Max connections: 2000
```

Host variable overrides group variable.

Command:

```bash
ansible-playbook site.yml -e "max_connections=5000"
```

Output:

```text
Max connections: 5000
```

Extra variables override everything.

---

# Task 3: Ansible Facts

Facts are automatically collected information about managed nodes.

---

## View All Facts

```bash
ansible web-server -m setup
```

---

## Filter Specific Facts

### OS Family

```bash
ansible web-server -m setup -a "filter=ansible_os_family"
```

### Distribution

```bash
ansible web-server -m setup -a "filter=ansible_distribution*"
```

### Memory

```bash
ansible web-server -m setup -a "filter=ansible_memtotal_mb"
```

### Default IP

```bash
ansible web-server -m setup -a "filter=ansible_default_ipv4"
```

---

## facts-demo.yml

```yaml
---
- name: Facts demo
  hosts: all

  tasks:
    - name: Show OS info
      debug:
        msg: >
          Hostname: {{ ansible_hostname }},
          OS: {{ ansible_distribution }} {{ ansible_distribution_version }},
          RAM: {{ ansible_memtotal_mb }}MB,
          IP: {{ ansible_default_ipv4.address }}

    - name: Show all network interfaces
      debug:
        var: ansible_interfaces
```

---

## Example Output

```text
Hostname: web-server
OS: Amazon Linux 2023
RAM: 1970MB
IP: 172.31.45.101
```

---

## Five Useful Facts

### 1. ansible_distribution

Used to determine operating system.

Example:

```yaml
when: ansible_distribution == "Ubuntu"
```

---

### 2. ansible_memtotal_mb

Used for memory-based decisions.

Example:

```yaml
when: ansible_memtotal_mb >= 2048
```

---

### 3. ansible_default_ipv4.address

Used in monitoring, inventory generation, and reporting.

Example:

```yaml
{{ ansible_default_ipv4.address }}
```

---

### 4. ansible_processor_vcpus

Used for CPU sizing and tuning.

Example:

```yaml
worker_processes: {{ ansible_processor_vcpus }}
```

---

### 5. ansible_hostname

Used for host-specific configuration and reports.

Example:

```yaml
{{ ansible_hostname }}
```

---

# Task 4: Conditionals with when

## conditional-demo.yml

```yaml
---
- name: Conditional tasks demo
  hosts: all
  become: true

  tasks:
    - name: Install Nginx (only on web servers)
      yum:
        name: nginx
        state: present
      when: "'web' in group_names"

    - name: Install MySQL (only on db servers)
      yum:
        name: mysql-server
        state: present
      when: "'db' in group_names"

    - name: Show warning on low memory hosts
      debug:
        msg: "WARNING: This host has less than 1GB RAM"
      when: ansible_memtotal_mb < 1024

    - name: Run only on Amazon Linux
      debug:
        msg: "This is an Amazon Linux machine"
      when: ansible_distribution == "Amazon"

    - name: Run only on Ubuntu
      debug:
        msg: "This is an Ubuntu machine"
      when: ansible_distribution == "Ubuntu"

    - name: Run only in production
      debug:
        msg: "Production settings applied"
      when: app_env == "production"

    - name: Multiple conditions (AND)
      debug:
        msg: "Web server with enough memory"
      when:
        - "'web' in group_names"
        - ansible_memtotal_mb >= 512

    - name: OR condition
      debug:
        msg: "Either web or app server"
      when: "'web' in group_names or 'app' in group_names"
```

---

## Example Output

```text
TASK [Install Nginx]
changed: [web-server]

TASK [Install MySQL]
skipping: [web-server]

TASK [Run only on Ubuntu]
skipping: [web-server]

TASK [Run only on Amazon Linux]
ok: [web-server]
```

---

## Verification

Tasks were correctly skipped when conditions were not met.

Examples:

* MySQL skipped on web hosts
* Nginx skipped on DB hosts
* Ubuntu tasks skipped on Amazon Linux
* Production tasks skipped in development

---

# Task 5: Loops

## loops-demo.yml

```yaml
---
- name: Loops demo
  hosts: all
  become: true

  vars:
    users:
      - name: deploy
        groups: wheel

      - name: monitor
        groups: wheel

      - name: appuser
        groups: users

    directories:
      - /opt/app/logs
      - /opt/app/config
      - /opt/app/data
      - /opt/app/tmp

  tasks:
    - name: Create multiple users
      user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        state: present
      loop: "{{ users }}"

    - name: Create multiple directories
      file:
        path: "{{ item }}"
        state: directory
        mode: '0755'
      loop: "{{ directories }}"

    - name: Install multiple packages
      yum:
        name: "{{ item }}"
        state: present
      loop:
        - git
        - curl
        - unzip
        - jq

    - name: Print each user created
      debug:
        msg: "Created user {{ item.name }} in group {{ item.groups }}"
      loop: "{{ users }}"
```

---

## Example Output

```text
TASK [Create multiple users]

changed: [server] => (item=deploy)
changed: [server] => (item=monitor)
changed: [server] => (item=appuser)
```

```text
TASK [Create multiple directories]

changed: [server] => (item=/opt/app/logs)
changed: [server] => (item=/opt/app/config)
changed: [server] => (item=/opt/app/data)
changed: [server] => (item=/opt/app/tmp)
```

---

## loop vs with_items

### Modern Syntax

```yaml
loop:
  - git
  - curl
```

### Older Syntax

```yaml
with_items:
  - git
  - curl
```

### Difference

| loop                            | with_items                   |
| ------------------------------- | ---------------------------- |
| Modern syntax                   | Legacy syntax                |
| Recommended                     | Deprecated for new playbooks |
| More consistent                 | Less flexible                |
| Better integration with filters | Older implementation         |

Recommendation:

```text
Use loop for all new Ansible playbooks.
```

---

# Task 6: Server Health Report

## server-report.yml

```yaml
---
- name: Server Health Report
  hosts: all

  tasks:
    - name: Check disk space
      command: df -h /
      register: disk_result

    - name: Check memory
      command: free -m
      register: memory_result

    - name: Check running services
      shell: systemctl list-units --type=service --state=running | head -20
      register: services_result

    - name: Generate report
      debug:
        msg:
          - "========== {{ inventory_hostname }} =========="
          - "OS: {{ ansible_distribution }} {{ ansible_distribution_version }}"
          - "IP: {{ ansible_default_ipv4.address }}"
          - "RAM: {{ ansible_memtotal_mb }}MB"
          - "Disk: {{ disk_result.stdout_lines[1] }}"
          - "Running services (first 20): {{ services_result.stdout_lines | length }}"

    - name: Flag if disk is critically low
      debug:
        msg: "ALERT: Check disk space on {{ inventory_hostname }}"
      when: "'9[0-9]%' in disk_result.stdout or '100%' in disk_result.stdout"

    - name: Save report to file
      copy:
        content: |
          Server: {{ inventory_hostname }}
          OS: {{ ansible_distribution }} {{ ansible_distribution_version }}
          IP: {{ ansible_default_ipv4.address }}
          RAM: {{ ansible_memtotal_mb }}MB
          Disk: {{ disk_result.stdout }}
          Checked at: {{ ansible_date_time.iso8601 }}
        dest: "/tmp/server-report-{{ inventory_hostname }}.txt"
      become: true
```

---

## Example Report Output

```text
========== web-server ==========
OS: Amazon Linux 2023
IP: 172.31.45.101
RAM: 1970MB
Disk: /dev/xvda1 8.0G 2.1G 5.9G 27% /
Running services (first 20): 20
```

---

## Generated Report File

```bash
cat /tmp/server-report-web-server.txt
```

Output:

```text
Server: web-server
OS: Amazon Linux 2023
IP: 172.31.45.101
RAM: 1970MB
Disk:
Filesystem      Size Used Avail Use% Mounted on
/dev/xvda1      8.0G 2.1G 5.9G 27% /

Checked at: 2026-06-10T10:15:20Z
```

---

# Key Learnings

* Variables make playbooks reusable and dynamic.
* group_vars and host_vars separate configuration from automation logic.
* Facts provide real-time system information.
* Conditionals allow selective execution of tasks.
* Loops simplify repetitive operations.
* Register captures command output for later use.
* Variable precedence determines which value Ansible uses.
* Extra variables (`-e`) have the highest priority.

---
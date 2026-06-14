# Day 69 - Ansible Playbooks and Modules

## Objective

Learn how to use Ansible Playbooks to automate server configuration, package installation, service management, and file deployment.

Unlike ad-hoc commands, playbooks are reusable, version-controlled, and idempotent.

---

# Task 1: First Ansible Playbook

## install-nginx.yml

```yaml
---
- name: Install and start Nginx on web servers
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: true

    - name: Create a custom index page
      copy:
        content: "<h1>Deployed by Ansible - TerraWeek Server</h1>"
        dest: /var/www/html/index.html
```

## Playbook Annotation

| Section        | Description                        |
| -------------- | ---------------------------------- |
| `---`          | YAML document start                |
| `name`         | Human-readable play name           |
| `hosts`        | Inventory group targeted           |
| `become: true` | Execute tasks with sudo privileges |
| `tasks`        | List of actions to perform         |
| `apt/yum`      | Package management module          |
| `service`      | Service management module          |
| `copy`         | Create or copy files               |

---

## Running the Playbook

```bash
ansible-playbook install-nginx.yml
```

### First Run

Expected output:

```text
TASK [Install Nginx] ******** changed
TASK [Start and enable Nginx] ******** changed
TASK [Create custom index page] ******** changed
```

### Second Run

Expected output:

```text
TASK [Install Nginx] ******** ok
TASK [Start and enable Nginx] ******** ok
TASK [Create custom index page] ******** ok
```

### Understanding Idempotency

Ansible checks the desired state before making changes.

If the system already matches the requested configuration:

* No modifications occur
* Tasks return `ok`
* Playbook remains safe to run repeatedly

This behavior is called **idempotency**.

---

# Task 2: Playbook Structure

## What is a Play?

A play maps a group of hosts to a collection of tasks.

Example:

```yaml
- name: Configure web servers
  hosts: web
```

---

## What is a Task?

A task is a single operation performed by a module.

Example:

```yaml
- name: Install Nginx
  apt:
    name: nginx
    state: present
```

---

## Questions and Answers

### 1. Difference between Play and Task

**Play**

* Targets hosts
* Contains multiple tasks

**Task**

* Single unit of work
* Executes a module

---

### 2. Can a playbook contain multiple plays?

Yes.

A single playbook can configure:

* Web servers
* Application servers
* Database servers

using separate plays.

---

### 3. become: true at Play vs Task level

#### Play Level

```yaml
become: true
```

Applies to every task.

#### Task Level

```yaml
- name: Install package
  become: true
```

Applies only to that task.

---

### 4. What happens if a task fails?

By default:

* Remaining tasks on that host stop.
* Other hosts continue.

Example:

```text
TASK [Install nginx] FAILED
```

Subsequent tasks for that host are skipped.

---

# Task 3: Essential Modules

## 1. Package Module (apt/yum)

```yaml
- name: Install packages
  apt:
    name:
      - git
      - curl
      - wget
      - tree
    state: present
```

Purpose:

* Install packages
* Remove packages
* Upgrade packages

---

## 2. Service Module

```yaml
- name: Ensure Nginx is running
  service:
    name: nginx
    state: started
    enabled: true
```

Purpose:

* Start services
* Stop services
* Restart services
* Enable at boot

---

## 3. Copy Module

```yaml
- name: Copy configuration
  copy:
    src: files/app.conf
    dest: /etc/app.conf
    owner: root
    group: root
    mode: '0644'
```

Purpose:

* Transfer files
* Deploy configs
* Create files from content

---

## 4. File Module

```yaml
- name: Create application directory
  file:
    path: /opt/myapp
    state: directory
    mode: '0755'
```

Purpose:

* Create directories
* Remove directories
* Manage permissions

---

## 5. Command Module

```yaml
- name: Check disk space
  command: df -h
  register: disk_output

- debug:
    var: disk_output.stdout_lines
```

Purpose:

* Execute commands
* No shell interpretation

---

## 6. Shell Module

```yaml
- name: Count processes
  shell: ps aux | wc -l
  register: process_count

- debug:
    msg: "Total processes: {{ process_count.stdout }}"
```

Purpose:

* Supports pipes
* Supports redirects
* Supports shell variables

---

## 7. Lineinfile Module

```yaml
- name: Set timezone
  lineinfile:
    path: /etc/environment
    line: 'TZ=Asia/Kolkata'
    create: true
```

Purpose:

* Add lines
* Update lines
* Maintain configuration entries

---

## command vs shell

| command             | shell                |
| ------------------- | -------------------- |
| More secure         | Less secure          |
| No shell processing | Uses shell           |
| No pipes            | Supports pipes       |
| No redirects        | Supports redirects   |
| Preferred option    | Use only when needed |

### Best Practice

Use `command` whenever possible.

Use `shell` only if shell features are required.

---

# Task 4: Handlers

## Why Use Handlers?

Restarting services unnecessarily causes:

* Downtime
* Resource usage
* Slow deployments

Handlers solve this problem.

---

## Example

```yaml
- name: Deploy nginx config
  copy:
    src: files/nginx.conf
    dest: /etc/nginx/nginx.conf
  notify: Restart Nginx
```

Handler:

```yaml
handlers:
  - name: Restart Nginx
    service:
      name: nginx
      state: restarted
```

---

## Handler Behavior

### First Run

```text
TASK [Deploy nginx config] changed
RUNNING HANDLER [Restart Nginx]
```

Configuration changed.

Handler runs.

---

### Second Run

```text
TASK [Deploy nginx config] ok
```

No change.

Handler does not run.

---

## Benefits

* Prevent unnecessary restarts
* Faster deployments
* Reduced downtime

---

# Task 5: Check Mode, Diff Mode, and Verbosity

## Check Mode

```bash
ansible-playbook install-nginx.yml --check
```

Purpose:

Preview changes without modifying systems.

---

## Diff Mode

```bash
ansible-playbook nginx-config.yml --check --diff
```

Purpose:

Display file differences before deployment.

---

## Verbosity

```bash
ansible-playbook install-nginx.yml -v
ansible-playbook install-nginx.yml -vv
ansible-playbook install-nginx.yml -vvv
```

Purpose:

Increase debugging information.

---

## List Hosts

```bash
ansible-playbook install-nginx.yml --list-hosts
```

Displays affected hosts.

---

## List Tasks

```bash
ansible-playbook install-nginx.yml --list-tasks
```

Displays tasks without execution.

---

## Why is --check --diff Important?

This combination:

1. Prevents accidental changes
2. Shows exactly what would change
3. Reduces production risk
4. Helps validate playbooks safely
5. Improves change review processes

It is one of the most important production deployment practices.

---

# Task 6: Multiple Plays in One Playbook

## multi-play.yml

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

- name: Configure app servers
  hosts: app
  become: true

  tasks:
    - name: Create app directory
      file:
        path: /opt/app
        state: directory
        mode: '0755'

- name: Configure database servers
  hosts: db
  become: true

  tasks:
    - name: Install MySQL client
      apt:
        name: mysql-client
        state: present
```

---

## Verification

### Web Servers

```bash
nginx -v
```

Nginx installed only on web servers.

---

### Application Servers

```bash
ls -ld /opt/app
```

Directory exists only on app servers.

---

### Database Servers

```bash
mysql --version
```

MySQL client installed only on db servers.

---

# Key Concepts Learned

## Play

Collection of tasks executed against hosts.

## Task

Single action performed by a module.

## Module

Reusable functionality such as:

* apt
* yum
* service
* file
* copy
* command
* shell

## Handler

Special task executed only when notified.

## Idempotency

Running the same playbook multiple times results in:

* Same final state
* No unnecessary changes

---


# Conclusion

Today I learned how to:

* Write reusable Ansible playbooks
* Install software using apt/yum modules
* Manage services with the service module
* Deploy files using copy
* Manage permissions with file
* Execute commands using command and shell
* Update configuration files using lineinfile
* Use handlers for efficient service restarts
* Validate changes with `--check --diff`
* Build multi-play playbooks for different server groups

Most importantly, I experienced Ansible's idempotent behavior by running the same playbook twice and observing that no unnecessary changes were made on the second run.

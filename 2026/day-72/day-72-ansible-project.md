# Day 72 – Ansible Project: Automate Docker and Nginx Deployment

## Objective

Build a production-style deployment using Ansible roles to automate:

* Common server configuration
* Docker installation and container deployment
* Nginx reverse proxy configuration
* Docker Hub authentication using Ansible Vault
* Idempotent infrastructure management

The goal is to provision a fresh server and deploy a complete application stack using a single Ansible command.

---

# Project Architecture

```text
Ansible Control Node
        |
        v
+----------------------------+
|      Managed Server        |
|                            |
|  Nginx (Port 80)           |
|          |                 |
|          v                 |
| Docker Container (8080)    |
|          |                 |
|      Application           |
+----------------------------+
```

Request Flow:

```text
User
 |
 v
Nginx :80
 |
 v
Docker Container :8080
 |
 v
Application Response
```

---

# Project Directory Structure

```text
ansible-docker-project/
├── ansible.cfg
├── inventory.ini
├── site.yml
├── .vault_pass
├── .gitignore
│
├── group_vars/
│   ├── all.yml
│   └── web/
│       ├── vars.yml
│       └── vault.yml
│
└── roles/
    ├── common/
    │   └── tasks/
    │       └── main.yml
    │
    ├── docker/
    │   ├── defaults/
    │   │   └── main.yml
    │   ├── handlers/
    │   │   └── main.yml
    │   ├── tasks/
    │   │   └── main.yml
    │   └── templates/
    │       └── docker-compose.yml.j2
    │
    └── nginx/
        ├── defaults/
        │   └── main.yml
        ├── handlers/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            ├── nginx.conf.j2
            └── app-proxy.conf.j2
```

---

# Ansible Configuration

## ansible.cfg

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False
vault_password_file = .vault_pass
remote_user = ec2-user
retry_files_enabled = False
```

---

# Inventory Configuration

## inventory.ini

```ini
[web]
web1 ansible_host=<SERVER_PUBLIC_IP>

[web:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/devops-key.pem
```

---

# Global Variables

## group_vars/all.yml

```yaml
---
timezone: Asia/Kolkata

project_name: devops-app

app_env: development

common_packages:
  - vim
  - curl
  - wget
  - git
  - htop
  - tree
  - jq
  - unzip
```

---

# Vault Configuration

## Create Vault

```bash
ansible-vault create group_vars/web/vault.yml
```

## group_vars/web/vault.yml

```yaml
vault_docker_username: your-dockerhub-username
vault_docker_password: your-dockerhub-token
```

Encrypted using:

```bash
ansible-vault encrypt group_vars/web/vault.yml
```

---

# Vault Password File

```bash
echo "YourVaultPassword" > .vault_pass
chmod 600 .vault_pass
```

Add to `.gitignore`:

```gitignore
.vault_pass
```

---

# Common Role

The common role prepares all servers with standard configuration.

## roles/common/tasks/main.yml

```yaml
---
- name: Update package cache
  yum:
    update_cache: true
  tags:
    - common

- name: Install common packages
  yum:
    name: "{{ common_packages }}"
    state: present
  tags:
    - common

- name: Set hostname
  hostname:
    name: "{{ inventory_hostname }}"
  tags:
    - common

- name: Set timezone
  timezone:
    name: "{{ timezone }}"
  tags:
    - common

- name: Create deploy user
  user:
    name: deploy
    groups: wheel
    shell: /bin/bash
    state: present
  tags:
    - common
```

---

# Docker Role

The Docker role installs Docker Engine, configures Docker Hub authentication, pulls images, and runs containers.

## roles/docker/defaults/main.yml

```yaml
---
docker_app_image: nginx
docker_app_tag: latest
docker_app_name: myapp
docker_app_port: 8080
docker_container_port: 80
```

---

## roles/docker/tasks/main.yml

```yaml
---
- name: Install Docker dependencies
  yum:
    name:
      - yum-utils
      - device-mapper-persistent-data
      - lvm2
    state: present
  tags:
    - docker

- name: Add Docker repository
  get_url:
    url: https://download.docker.com/linux/centos/docker-ce.repo
    dest: /etc/yum.repos.d/docker-ce.repo
  tags:
    - docker

- name: Install Docker Engine
  yum:
    name:
      - docker-ce
      - docker-ce-cli
      - containerd.io
    state: present
  notify: Restart Docker
  tags:
    - docker

- name: Enable Docker service
  service:
    name: docker
    state: started
    enabled: true
  tags:
    - docker

- name: Add deploy user to docker group
  user:
    name: deploy
    groups: docker
    append: true
  tags:
    - docker

- name: Install Docker SDK
  pip:
    name:
      - docker
      - docker-compose
  tags:
    - docker

- name: Docker Hub Login
  community.docker.docker_login:
    username: "{{ vault_docker_username }}"
    password: "{{ vault_docker_password }}"
  become_user: deploy
  when: vault_docker_username is defined
  tags:
    - docker

- name: Pull application image
  community.docker.docker_image:
    name: "{{ docker_app_image }}"
    tag: "{{ docker_app_tag }}"
    source: pull
  tags:
    - docker

- name: Run application container
  community.docker.docker_container:
    name: "{{ docker_app_name }}"
    image: "{{ docker_app_image }}:{{ docker_app_tag }}"
    state: started
    restart_policy: always
    ports:
      - "{{ docker_app_port }}:{{ docker_container_port }}"
  tags:
    - docker

- name: Wait for container health
  uri:
    url: "http://localhost:{{ docker_app_port }}"
    status_code: 200
  retries: 5
  delay: 3
  register: health_check
  until: health_check.status == 200
  tags:
    - docker
```

---

## roles/docker/handlers/main.yml

```yaml
---
- name: Restart Docker
  service:
    name: docker
    state: restarted
```

---

# Required Collection

```bash
ansible-galaxy collection install community.docker
```

---

# Nginx Role

The Nginx role installs and configures a reverse proxy to the Docker container.

## roles/nginx/defaults/main.yml

```yaml
---
nginx_http_port: 80
nginx_upstream_port: 8080
nginx_server_name: "_"
```

---

## roles/nginx/tasks/main.yml

```yaml
---
- name: Install Nginx
  yum:
    name: nginx
    state: present
  tags:
    - nginx

- name: Remove default config
  file:
    path: /etc/nginx/conf.d/default.conf
    state: absent
  notify: Reload Nginx
  tags:
    - nginx

- name: Deploy nginx.conf
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Reload Nginx
  tags:
    - nginx

- name: Deploy reverse proxy configuration
  template:
    src: app-proxy.conf.j2
    dest: /etc/nginx/conf.d/app-proxy.conf
  notify: Reload Nginx
  tags:
    - nginx

- name: Test Nginx configuration
  command: nginx -t
  changed_when: false
  tags:
    - nginx

- name: Enable Nginx
  service:
    name: nginx
    state: started
    enabled: true
  tags:
    - nginx
```

---

## roles/nginx/templates/app-proxy.conf.j2

```nginx
# Reverse Proxy to Docker Container -- Managed by Ansible

upstream docker_app {
    server 127.0.0.1:{{ nginx_upstream_port }};
}

server {
    listen {{ nginx_http_port }};
    server_name {{ nginx_server_name }};

    location / {
        proxy_pass http://docker_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /health {
        access_log off;
        return 200 'OK';
        add_header Content-Type text/plain;
    }

{% if app_env == 'production' %}
    access_log /var/log/nginx/{{ project_name }}_access.log;
    error_log /var/log/nginx/{{ project_name }}_error.log;
{% else %}
    access_log /var/log/nginx/{{ project_name }}_access.log;
    error_log /var/log/nginx/{{ project_name }}_error.log debug;
{% endif %}
}
```

---

## roles/nginx/handlers/main.yml

```yaml
---
- name: Reload Nginx
  service:
    name: nginx
    state: reloaded

- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

---

# Master Playbook

## site.yml

```yaml
---
- name: Apply common configuration
  hosts: all
  become: true
  roles:
    - common
  tags:
    - common

- name: Install Docker and run containers
  hosts: web
  become: true
  roles:
    - docker
  tags:
    - docker

- name: Configure Nginx reverse proxy
  hosts: web
  become: true
  roles:
    - nginx
  tags:
    - nginx
```

---

# Deployment Commands

## Dry Run

```bash
ansible-playbook site.yml --check --diff
```

---

## Full Deployment

```bash
ansible-playbook site.yml
```

---

# Selective Deployment Using Tags

## Docker Only

```bash
ansible-playbook site.yml --tags docker
```

## Nginx Only

```bash
ansible-playbook site.yml --tags nginx
```

## Skip Common Tasks

```bash
ansible-playbook site.yml --skip-tags common
```

---

# Verification Steps

## Verify Container

```bash
docker ps
```

Expected:

```text
CONTAINER ID   IMAGE          PORTS
xxxxxxx        nginx:latest   0.0.0.0:8080->80/tcp
```

---

## Verify Direct Container Access

```bash
curl http://localhost:8080
```

Expected:

```html
Welcome to nginx!
```

---

## Verify Nginx Reverse Proxy

```bash
curl http://localhost
```

Expected:

```html
Welcome to nginx!
```

---

## Verify Health Endpoint

```bash
curl http://localhost/health
```

Expected:

```text
OK
```

---

# Bonus Deployment Example

Deploy Apache instead of Nginx container:

```bash
ansible-playbook site.yml \
  --tags docker \
  -e "docker_app_image=httpd docker_app_tag=latest docker_app_name=apache-app"
```

Verify:

```bash
docker ps
```

Expected:

```text
apache-app
```

Nginx continues to proxy traffic without changes.

---

# Idempotency Verification

Run:

```bash
ansible-playbook site.yml
```

Expected Result:

```text
PLAY RECAP

web1 :
ok=XX
changed=0
unreachable=0
failed=0
```

or very few changed tasks.

This confirms the playbook is idempotent.

---

# Concepts Used Throughout the Ansible Block

| Day | Concept                               |
| --- | ------------------------------------- |
| 68  | Inventory, Ad-hoc Commands, SSH Setup |
| 69  | Playbooks, Modules, Handlers          |
| 70  | Variables, Facts, Conditionals, Loops |
| 71  | Roles, Templates, Galaxy, Vault       |
| 72  | Full Project Combining Everything     |

---

# Production Improvements

Future enhancements:

1. SSL/TLS using Certbot
2. Let's Encrypt certificate automation
3. Docker Compose for multi-container applications
4. Application monitoring using Prometheus
5. Grafana dashboards
6. Centralized logging using ELK Stack
7. Log rotation
8. Security hardening
9. Firewall automation
10. Blue-Green deployments
11. CI/CD integration with GitHub Actions
12. Load balancing across multiple servers
13. Kubernetes migration path

---

# Screenshots to Include

## Screenshot 1

Full playbook execution:

```bash
ansible-playbook site.yml
```

---

## Screenshot 2

Idempotent second run:

```bash
ansible-playbook site.yml
```

---

## Screenshot 3

Running containers:

```bash
docker ps
```

---

## Screenshot 4

Curl through Nginx:

```bash
curl http://SERVER_IP
```

---

## Screenshot 5

Nginx configuration test:

```bash
nginx -t
```

---

# Learning Summary

This project combined all Ansible concepts learned over the previous five days into a complete deployment automation workflow.

Achievements:

* Built reusable Ansible roles
* Automated Docker installation
* Automated container deployment
* Configured Nginx reverse proxy
* Protected credentials using Vault
* Used handlers for service management
* Applied templates and variables
* Leveraged tags for selective execution
* Achieved idempotent infrastructure deployment

A fresh server can now be fully configured and deployed using a single command:

```bash
ansible-playbook site.yml
```

This demonstrates Infrastructure as Code (IaC) and production-style configuration management using Ansible.

---

# LinkedIn Post

Completed the Ansible block of my #90DaysOfDevOps journey.

Built a complete Docker + Nginx deployment automation using Ansible roles. The project automatically installs Docker, deploys containers, configures Nginx as a reverse proxy, and secures Docker Hub credentials using Ansible Vault.

Key takeaways:

* Roles and reusable automation
* Docker container management
* Nginx reverse proxy automation
* Secrets management with Vault
* Idempotent deployments
* Infrastructure as Code

One command now provisions and deploys the entire stack from scratch.

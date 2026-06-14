# Day 71 - Roles, Templates, Galaxy and Vault

## Objective

Today's goal was to learn how to organize Ansible automation using Roles, generate dynamic configuration files using Jinja2 Templates, leverage community-maintained roles from Ansible Galaxy, and securely manage secrets using Ansible Vault.

---

# Task 1: Jinja2 Templates

## Template File

### templates/nginx-vhost.conf.j2

```jinja2
# Managed by Ansible -- do not edit manually
server {
    listen {{ http_port | default(80) }};
    server_name {{ ansible_hostname }};

    root /var/www/{{ app_name }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/{{ app_name }}_access.log;
    error_log /var/log/nginx/{{ app_name }}_error.log;
}
```

---

## Playbook

### template-demo.yml

```yaml
---
- name: Deploy Nginx with template
  hosts: web
  become: true

  vars:
    app_name: terraweek-app
    http_port: 80

  tasks:
    - name: Install Nginx
      yum:
        name: nginx
        state: present

    - name: Create web root
      file:
        path: "/var/www/{{ app_name }}"
        state: directory
        mode: '0755'

    - name: Deploy vhost config from template
      template:
        src: templates/nginx-vhost.conf.j2
        dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
        owner: root
        mode: '0644'
      notify: Restart Nginx

    - name: Deploy index page
      copy:
        content: "<h1>{{ app_name }}</h1><p>Host: {{ ansible_hostname }} | IP: {{ ansible_default_ipv4.address }}</p>"
        dest: "/var/www/{{ app_name }}/index.html"

  handlers:
    - name: Restart Nginx
      service:
        name: nginx
        state: restarted
```

---

## Run Command

```bash
ansible-playbook template-demo.yml --diff
```

---

## Rendered Output Example

```nginx
# Managed by Ansible -- do not edit manually
server {
    listen 80;
    server_name web01;

    root /var/www/terraweek-app;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/terraweek-app_access.log;
    error_log /var/log/nginx/terraweek-app_error.log;
}
```

---

# Task 2: Understanding Role Structure

## Generate Role Skeleton

```bash
ansible-galaxy init roles/webserver
```

---

## Role Directory Structure

```text
roles/
└── webserver/
    ├── defaults/
    │   └── main.yml
    ├── files/
    ├── handlers/
    │   └── main.yml
    ├── meta/
    │   └── main.yml
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── tests/
    ├── vars/
    │   └── main.yml
    └── README.md
```

---

## Difference Between vars and defaults

### defaults/main.yml

* Lowest variable precedence
* Can easily be overridden by playbooks, inventory, or extra vars
* Used for configurable role settings

Example:

```yaml
http_port: 80
app_name: myapp
```

### vars/main.yml

* Higher variable precedence
* Difficult to override
* Used for internal role values that should remain fixed

Example:

```yaml
nginx_package_name: nginx
```

---

# Task 3: Build a Custom Webserver Role

## defaults/main.yml

```yaml
---
http_port: 80
app_name: myapp
max_connections: 512
```

---

## tasks/main.yml

```yaml
---
- name: Install Nginx
  yum:
    name: nginx
    state: present

- name: Deploy Nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
    owner: root
    mode: '0644'
  notify: Restart Nginx

- name: Deploy vhost config
  template:
    src: vhost.conf.j2
    dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
    owner: root
    mode: '0644'
  notify: Restart Nginx

- name: Create web root
  file:
    path: "/var/www/{{ app_name }}"
    state: directory
    mode: '0755'

- name: Deploy index page
  template:
    src: index.html.j2
    dest: "/var/www/{{ app_name }}/index.html"
    mode: '0644'

- name: Start and enable Nginx
  service:
    name: nginx
    state: started
    enabled: true
```

---

## handlers/main.yml

```yaml
---
- name: Restart Nginx
  service:
    name: nginx
    state: restarted
```

---

## templates/nginx.conf.j2

```jinja2
user nginx;
worker_processes auto;

events {
    worker_connections {{ max_connections }};
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    include /etc/nginx/conf.d/*.conf;
}
```

---

## templates/vhost.conf.j2

```jinja2
server {
    listen {{ http_port }};
    server_name {{ ansible_hostname }};

    root /var/www/{{ app_name }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/{{ app_name }}_access.log;
    error_log /var/log/nginx/{{ app_name }}_error.log;
}
```

---

## templates/index.html.j2

```html
<h1>{{ app_name }}</h1>
<p>Server: {{ ansible_hostname }}</p>
<p>IP: {{ ansible_default_ipv4.address }}</p>
<p>Environment: {{ app_env | default('development') }}</p>
<p>Managed by Ansible</p>
```

---

## site.yml

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  roles:
    - role: webserver
      vars:
        app_name: terraweek
        http_port: 80
```

---

## Run

```bash
ansible-playbook site.yml
```

---

## Verification

```bash
curl http://SERVER_IP
```

Expected Output:

```html
<h1>terraweek</h1>
<p>Server: web01</p>
<p>IP: 192.168.1.10</p>
<p>Environment: development</p>
<p>Managed by Ansible</p>
```

---

# Task 4: Ansible Galaxy

## Search for Roles

```bash
ansible-galaxy search nginx --platforms EL
ansible-galaxy search mysql
```

---

## Install a Role

```bash
ansible-galaxy install geerlingguy.docker
```

---

## Verify Installation

```bash
ansible-galaxy list
```

Output:

```text
geerlingguy.docker
```

---

## Use Installed Role

### docker-setup.yml

```yaml
---
- name: Install Docker using Galaxy role
  hosts: app
  become: true

  roles:
    - geerlingguy.docker
```

---

## Requirements File

### requirements.yml

```yaml
---
roles:
  - name: geerlingguy.docker
    version: "7.4.1"

  - name: geerlingguy.ntp
```

---

## Install All Roles

```bash
ansible-galaxy install -r requirements.yml
```

---

## Why Use requirements.yml?

Benefits:

* Version controlled
* Reproducible environments
* Easy onboarding
* Single command installation
* CI/CD friendly
* Ensures consistent role versions across teams

---

# Task 5: Ansible Vault

## Create Vault File

```bash
ansible-vault create group_vars/db/vault.yml
```

Contents:

```yaml
vault_db_password: SuperSecretP@ssw0rd
vault_db_root_password: R00tP@ssw0rd123
vault_api_key: sk-abc123xyz789
```

---

## Edit Vault

```bash
ansible-vault edit group_vars/db/vault.yml
```

---

## View Vault

```bash
ansible-vault view group_vars/db/vault.yml
```

---

## Encrypt Existing File

```bash
ansible-vault encrypt group_vars/db/secrets.yml
```

---

## Example Encrypted File

```text
$ANSIBLE_VAULT;1.1;AES256
393731663337343264613332333136353563643364643564
333863383962313734326630653834356339393562303339
6536323137366639623431303562353930630a6634656338
...
```

---

## Use Vault Variables

### db-setup.yml

```yaml
---
- name: Configure database
  hosts: db
  become: true

  tasks:
    - name: Verify password exists
      debug:
        msg: "DB password configured: {{ vault_db_password | length > 0 }}"
```

---

## Run With Prompt

```bash
ansible-playbook db-setup.yml --ask-vault-pass
```

---

## Password File Method

```bash
echo "YourVaultPassword" > .vault_pass

chmod 600 .vault_pass

echo ".vault_pass" >> .gitignore
```

Run:

```bash
ansible-playbook db-setup.yml \
  --vault-password-file .vault_pass
```

---

## ansible.cfg

```ini
[defaults]
vault_password_file = .vault_pass
```

---

## Why Use --vault-password-file?

Advantages:

* Fully automated CI/CD pipelines
* No manual intervention
* Suitable for Jenkins, GitHub Actions and GitLab CI
* Consistent deployments
* Better operational efficiency

---

# Task 6: Combine Roles, Templates and Vault

## site.yml

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  roles:
    - role: webserver
      vars:
        app_name: terraweek
        http_port: 80

- name: Configure app servers with Docker
  hosts: app
  become: true

  roles:
    - geerlingguy.docker

- name: Configure database servers
  hosts: db
  become: true

  tasks:
    - name: Create DB config with secrets
      template:
        src: templates/db-config.j2
        dest: /etc/db-config.env
        owner: root
        mode: '0600'
```

---

## templates/db-config.j2

```jinja2
# Database Configuration -- Managed by Ansible

DB_HOST={{ ansible_default_ipv4.address }}
DB_PORT={{ db_port | default(3306) }}
DB_PASSWORD={{ vault_db_password }}
DB_ROOT_PASSWORD={{ vault_db_root_password }}
```

---

## Verification

```bash
cat /etc/db-config.env
```

Expected Output:

```env
DB_HOST=192.168.1.20
DB_PORT=3306
DB_PASSWORD=SuperSecretP@ssw0rd
DB_ROOT_PASSWORD=R00tP@ssw0rd123
```

Check Permissions:

```bash
ls -l /etc/db-config.env
```

Expected:

```text
-rw------- 1 root root
```

Equivalent to:

```text
600
```

---

# Screenshots

## Role Execution Success

Insert Screenshot Here:

```text
[ Screenshot: ansible-playbook site.yml ]
```

---

## Encrypted Vault File

Insert Screenshot Here:

```text
[ Screenshot: cat group_vars/db/vault.yml ]
```

---

# When to Use What?

## Ad-Hoc Commands

Use when:

* Running quick one-time tasks
* Checking service status
* Rebooting servers
* Gathering facts

Example:

```bash
ansible all -m ping
```

---

## Playbooks

Use when:

* Automating a sequence of tasks
* Managing infrastructure changes
* Creating repeatable deployments

Example:

```yaml
tasks:
  - install package
  - copy config
  - restart service
```

---

## Roles

Use when:

* Managing large projects
* Reusing automation
* Standardizing deployments
* Sharing automation across teams

Examples:

* webserver
* database
* monitoring
* docker
* kubernetes

Roles are the recommended structure for production-grade Ansible automation.

---

# Key Takeaways

* Learned Jinja2 templating for dynamic configuration management.
* Built a reusable Ansible role from scratch.
* Organized tasks, handlers, templates and defaults properly.
* Installed and used community roles from Ansible Galaxy.
* Secured sensitive information using Ansible Vault.
* Combined Roles, Templates, Galaxy and Vault into a production-style infrastructure deployment.

---

# Conclusion

Day 71 focused on making Ansible automation scalable, reusable, and secure. Roles provide structure, Templates provide flexibility, Galaxy accelerates development through reusable community content, and Vault ensures sensitive data remains protected.

Together, these features form the foundation of production-grade Infrastructure as Code (IaC) using Ansible.

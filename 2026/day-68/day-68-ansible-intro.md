# Day 68 - Introduction to Ansible and Inventory Setup

## Objective

The goal of this lab is to understand the fundamentals of Ansible, set up a control node, create an inventory of managed nodes, and execute ad-hoc commands across multiple EC2 instances. Infrastructure is provisioned using Terraform and configuration management is handled using Ansible.

---

# Project Structure

```text
ansible-lab/
│
├── terraform/
│   ├── ec2.tf
│   ├── outputs.tf
│   ├── provider.tf
│   ├── terraform.tf
│   ├── terra-ansible-key
│   ├── terra-ansible-key.pub
│   └── .gitignore
│
└── ansible/
    ├── inventory.ini
    ├── ansible.cfg
    ├── hello.txt
    └── day-68-ansible-intro.md
```

---

# What is Configuration Management?

Configuration Management is the process of managing and maintaining systems in a desired and consistent state throughout their lifecycle.

Without configuration management:

* Software installations are done manually.
* Configuration changes are prone to human error.
* Server configurations become inconsistent.
* Scaling infrastructure becomes difficult.

With configuration management tools such as Ansible:

* Server configurations become repeatable.
* Changes are automated.
* Infrastructure becomes predictable.
* Large-scale environments can be managed easily.

Example:

Instead of manually connecting to multiple servers and installing Nginx:

```bash
ssh server1
sudo apt install nginx

ssh server2
sudo apt install nginx

ssh server3
sudo apt install nginx
```

Ansible can perform the same task on all servers from a single command.

---

# Why Do We Need Configuration Management?

Terraform provisions infrastructure resources such as:

* EC2 Instances
* VPCs
* Security Groups
* Load Balancers

However, Terraform does not:

* Install packages
* Configure applications
* Create users
* Manage services

These responsibilities are handled by configuration management tools like Ansible.

Terraform answers:

> What infrastructure should exist?

Ansible answers:

> How should that infrastructure be configured?

---

# Ansible vs Chef, Puppet and Salt

| Tool      | Agent Required | Language    |
| --------- | -------------- | ----------- |
| Ansible   | No             | YAML        |
| Puppet    | Yes            | Puppet DSL  |
| Chef      | Yes            | Ruby        |
| SaltStack | Usually Yes    | YAML/Python |

## Why Ansible is Popular

* Agentless architecture
* Uses SSH
* Easy to learn
* Human-readable YAML syntax
* Quick setup

---

# What Does Agentless Mean?

Most configuration management tools require an agent installed on every managed server.

Examples:

* Puppet Agent
* Chef Client
* Salt Minion

Ansible does not require any agent.

Requirements on managed nodes:

* SSH access
* Python installed

Ansible connects directly through SSH and executes modules remotely.

---

# Ansible Architecture

## Control Node

The machine where Ansible is installed and commands are executed.

In this lab:

* Ubuntu EC2 Instance
* TWS-Junoon-Master

Responsibilities:

* Stores inventory
* Runs playbooks
* Executes ad-hoc commands

---

## Managed Nodes

The servers managed by Ansible.

In this lab:

| Host         | Operating System |
| ------------ | ---------------- |
| TWS-Junoon-1 | Ubuntu           |
| TWS-Junoon-2 | RedHat           |
| TWS-Junoon-3 | Amazon Linux     |

---

## Inventory

Inventory contains the list of hosts Ansible manages.

Example:

```ini
[web]
ubuntu-worker ansible_host=xx.xx.xx.xx

[app]
redhat-worker ansible_host=xx.xx.xx.xx

[db]
amazon-worker ansible_host=xx.xx.xx.xx
```

---

## Modules

Modules are units of work executed by Ansible.

Examples:

* ping
* copy
* yum
* apt
* service
* user

---

## Playbooks

Playbooks are YAML files that define automation workflows.

Example:

```yaml
- hosts: web
  become: true

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
```

---

# Lab Environment Setup

Infrastructure was provisioned using Terraform.

Region:

```text
ap-south-1
```

Instance Type:

```text
t3.micro
```

SSH Key:

```text
terra-ansible-key
```

---

# Terraform Configuration

## provider.tf

```hcl
provider "aws" {
    region = "ap-south-1"
}
```

---

## terraform.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "5.91.0"
    }
  }
}
```

---

## ec2.tf

```hcl
resource "aws_key_pair" "my_key_new" {
  key_name   = "terra-key-ansible"
  public_key = file("terra-ansible-key.pub")
}

resource "aws_default_vpc" "default" {}

resource "aws_security_group" "my_security_group" {
  name        = "automate-sg"
  description = "this will add a TF generated Security group"
  vpc_id      = aws_default_vpc.default.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "SSH open"
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTP open"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
    description = "all access open outbound"
  }

  tags = {
    Name = "automate-sg"
  }
}

resource "aws_instance" "my_instance" {
  for_each = tomap({
    TWS-Junoon-Master = "ami-0df368112825f8d8f"
    TWS-Junoon-1      = "ami-0df368112825f8d8f"
    TWS-Junoon-2      = "ami-09de149defa704528"
    TWS-Junoon-3      = "ami-08f9a9c699d2ab3f9"
  })

  depends_on = [
    aws_security_group.my_security_group,
    aws_key_pair.my_key_new
  ]

  key_name        = aws_key_pair.my_key_new.key_name
  security_groups = [aws_security_group.my_security_group.name]
  instance_type   = "t3.micro"
  ami             = each.value

  root_block_device {
    volume_size = 10
    volume_type = "gp3"
  }

  tags = {
    Name = each.key
  }
}
```

---

## outputs.tf

```hcl
output "ec2_public_ip" {
  value = [
    for instance in aws_instance.my_instance : {
      name      = instance.tags.Name
      public_ip = instance.public_ip
    }
  ]
}
```

---

# Terraform Deployment

Initialize Terraform:

```bash
terraform init
```

Validate Configuration:

```bash
terraform validate
```

Review Plan:

```bash
terraform plan
```

Create Resources:

```bash
terraform apply
```

---

# EC2 Instances Created

| Name              | Purpose      | OS           | Type     |
| ----------------- | ------------ | ------------ | -------- |
| TWS-Junoon-Master | Control Node | Ubuntu       | t3.micro |
| TWS-Junoon-1      | Worker Node  | Ubuntu       | t3.micro |
| TWS-Junoon-2      | Worker Node  | RedHat       | t3.micro |
| TWS-Junoon-3      | Worker Node  | Amazon Linux | t3.micro |

---

# Installing Ansible

Connected to the Ubuntu control node:

```bash
ssh -i terra-ansible-key ubuntu@<MASTER_PUBLIC_IP>
```

Installed Ansible:

```bash
sudo apt update
sudo apt install ansible -y
```

Verification:

```bash
ansible --version
```

Example Output:

```text
ansible [core 2.x]
python version 3.x
```

---

# Why Ansible is Installed Only on the Control Node

Ansible uses an agentless architecture.

Only the control node requires:

* Ansible
* Inventory files
* Playbooks

Managed nodes only require:

* SSH
* Python

No agent installation is necessary.

---

# Inventory Configuration

## inventory.ini

```ini
[web]
ubuntu-worker ansible_host=<UBUNTU_IP> ansible_user=ubuntu

[app]
redhat-worker ansible_host=<REDHAT_IP> ansible_user=ec2-user

[db]
amazon-worker ansible_host=<AMAZON_IP> ansible_user=ec2-user

[all:vars]
ansible_ssh_private_key_file=~/terra-ansible-key
```

---

# Testing Connectivity

Command:

```bash
ansible all -i inventory.ini -m ping
```

Expected Output:

```text
ubuntu-worker | SUCCESS
{
    "ping": "pong"
}

redhat-worker | SUCCESS
{
    "ping": "pong"
}

amazon-worker | SUCCESS
{
    "ping": "pong"
}
```

> Insert Screenshot Here

---

# Ad-Hoc Commands Executed

## 1. Check Server Uptime

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

Purpose:

Displays uptime and system load information.

---

## 2. Check Available Memory

```bash
ansible web -i inventory.ini -m command -a "free -h"
```

Purpose:

Displays RAM usage on Ubuntu worker.

---

## 3. Check Disk Space

```bash
ansible all -i inventory.ini -m command -a "df -h"
```

Purpose:

Displays filesystem utilization.

---

## 4. Install Git Package

Ubuntu:

```bash
ansible web -i inventory.ini \
-m apt \
-a "name=git state=present update_cache=yes" \
--become
```

RedHat/Amazon Linux:

```bash
ansible app,db -i inventory.ini \
-m yum \
-a "name=git state=present" \
--become
```

Purpose:

Installs Git remotely.

---

## 5. Copy a File

Create file:

```bash
echo "Hello from Ansible" > hello.txt
```

Copy file:

```bash
ansible all -i inventory.ini \
-m copy \
-a "src=hello.txt dest=/tmp/hello.txt"
```

Verify:

```bash
ansible all -i inventory.ini \
-m command \
-a "cat /tmp/hello.txt"
```

Output:

```text
Hello from Ansible
```

---

# What Does --become Do?

`--become` allows privilege escalation.

Equivalent to:

```bash
sudo
```

Used when:

* Installing packages
* Starting services
* Managing users
* Editing system configuration files

Example:

```bash
ansible all -m apt -a "name=nginx state=present" --become
```

---

# Inventory Groups

Updated Inventory:

```ini
[web]
ubuntu-worker ansible_host=<IP>

[app]
redhat-worker ansible_host=<IP>

[db]
amazon-worker ansible_host=<IP>

[application:children]
web
app

[all_servers:children]
application
db
```

---

# Group Commands

Ping Web + App Servers:

```bash
ansible application -i inventory.ini -m ping
```

Ping Database Server:

```bash
ansible db -i inventory.ini -m ping
```

Ping All Servers:

```bash
ansible all_servers -i inventory.ini -m ping
```

---

# Host Patterns

Web OR App:

```bash
ansible 'web:app' -m ping
```

All Except DB:

```bash
ansible 'all:!db' -m ping
```

---

# Ansible Configuration File

## ansible.cfg

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False
private_key_file = ~/terra-ansible-key
```

Verification:

```bash
ansible all -m ping
```

No need to specify:

```bash
-i inventory.ini
```

---

# Difference Between command and shell Modules

| command             | shell                |
| ------------------- | -------------------- |
| More secure         | Less secure          |
| No shell processing | Uses shell           |
| No pipes            | Supports pipes       |
| No redirects        | Supports redirects   |
| Preferred option    | Use only when needed |

## command Example

```bash
ansible all -m command -a "uptime"
```

## shell Example

```bash
ansible all -m shell -a "cat /etc/passwd | grep ubuntu"
```

The pipe (`|`) only works with the shell module.

---

# Key Learnings

* Terraform provisions infrastructure.
* Ansible configures infrastructure.
* Ansible is agentless.
* SSH is the primary communication method.
* Inventory files define managed hosts.
* Ad-hoc commands are useful for quick operations.
* Playbooks are preferred for repeatable automation.
* Inventory groups simplify management of large environments.
* `--become` provides elevated privileges.
* The `command` module is safer than the `shell` module.

---

# Conclusion

In this lab, a complete Ansible environment was built using Terraform-created EC2 instances. A dedicated Ubuntu control node was configured with Ansible, and three worker nodes running Ubuntu, RedHat, and Amazon Linux were managed remotely using SSH. Inventory groups, ad-hoc commands, file transfers, package installation, and privilege escalation were successfully tested, providing a strong foundation for future Ansible playbooks and automation workflows.

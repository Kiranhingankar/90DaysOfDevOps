# Day 67 - TerraWeek Capstone: AWS Multi-Environment Infrastructure Platform

## Project Information

**Project Name:** AWS Multi-Environment Infrastructure Platform

**Repository Name:** aws-terraform-multi-env-infra

**Objective:** Build a production-style Terraform project that provisions isolated Dev, Staging, and Production environments using a single codebase, custom modules, and Terraform Workspaces.

---

# Project Overview

This capstone project demonstrates how infrastructure teams manage multiple environments at scale using Terraform. Instead of maintaining separate Terraform configurations for each environment, a single codebase is reused across Dev, Staging, and Production through Terraform Workspaces.

The infrastructure consists of:

* VPC
* Public Subnet
* Internet Gateway
* Route Table
* Security Group
* EC2 Instance

Each environment has:

* Independent state
* Unique VPC CIDR range
* Dedicated security group
* Dedicated EC2 instance
* Environment-specific configurations

---

# Terraform Workspace Concepts

## What does terraform.workspace return?

`terraform.workspace` returns the currently selected workspace name.

Example:

```hcl
terraform.workspace
```

Possible values:

```text
dev
staging
prod
```

---

## Workspace State Storage

Each workspace maintains a separate state file.

```text
terraform.tfstate.d/
├── dev/
│   └── terraform.tfstate
├── staging/
│   └── terraform.tfstate
└── prod/
    └── terraform.tfstate
```

---

## Workspaces vs Separate Directories

### Separate Directories

```text
dev/
staging/
prod/
```

Pros:

* Strong isolation

Cons:

* Code duplication
* Difficult maintenance

### Terraform Workspaces

```text
single-codebase/
```

Pros:

* One source of truth
* Easier maintenance
* Reusable configuration
* Environment isolation through state

---

# Complete Project Structure

```text
aws-terraform-multi-env-infra/
│
├── providers.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── main.tf
│
├── dev.tfvars
├── staging.tfvars
├── prod.tfvars
│
├── .gitignore
│
└── modules/
    │
    ├── vpc/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    ├── security-group/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── ec2-instance/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

---

# Why This Structure Is Best Practice

Benefits:

* Separation of concerns
* Easier maintenance
* Better collaboration
* Reusable modules
* Scalable architecture
* Industry-standard layout

File responsibilities:

| File         | Purpose                 |
| ------------ | ----------------------- |
| providers.tf | Providers and backend   |
| variables.tf | Input variables         |
| locals.tf    | Derived values          |
| main.tf      | Resource definitions    |
| outputs.tf   | Output values           |
| modules/     | Reusable infrastructure |

---

# .gitignore

```gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfvars
.terraform.lock.hcl
```

Reason:

* Prevent state exposure
* Avoid leaking secrets
* Reduce repository clutter

---

# Root Module Configuration

## providers.tf

```hcl
terraform {
  required_version = ">= 1.5"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

---

## locals.tf

```hcl
locals {

  environment = terraform.workspace

  name_prefix = "${var.project_name}-${local.environment}"

  common_tags = {
    Project     = var.project_name
    Environment = local.environment
    ManagedBy   = "Terraform"
    Workspace   = terraform.workspace
  }
}
```

---

## variables.tf

```hcl
variable "project_name" {
  type    = string
  default = "terraweek"
}

variable "vpc_cidr" {
  type = string
}

variable "subnet_cidr" {
  type = string
}

variable "instance_type" {
  type = string
}

variable "ingress_ports" {
  type = list(number)

  default = [22, 80]
}
```

---

# Custom Module 1: VPC Module

## modules/vpc/variables.tf

```hcl
variable "cidr" {}
variable "public_subnet_cidr" {}
variable "environment" {}
variable "project_name" {}
```

## modules/vpc/main.tf

```hcl
resource "aws_vpc" "this" {

  cidr_block = var.cidr

  tags = {
    Name        = "${var.project_name}-${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {

  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.public_subnet_cidr
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-${var.environment}-public-subnet"
  }
}

resource "aws_internet_gateway" "igw" {

  vpc_id = aws_vpc.this.id

  tags = {
    Name = "${var.project_name}-${var.environment}-igw"
  }
}

resource "aws_route_table" "public" {

  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public" {

  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

## modules/vpc/outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.this.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}
```

---

# Custom Module 2: Security Group Module

## modules/security-group/variables.tf

```hcl
variable "vpc_id" {}
variable "ingress_ports" {}
variable "environment" {}
variable "project_name" {}
```

## modules/security-group/main.tf

```hcl
resource "aws_security_group" "this" {

  name   = "${var.project_name}-${var.environment}-sg"
  vpc_id = var.vpc_id

  dynamic "ingress" {

    for_each = var.ingress_ports

    content {

      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }

  egress {

    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

## modules/security-group/outputs.tf

```hcl
output "sg_id" {
  value = aws_security_group.this.id
}
```

---

# Custom Module 3: EC2 Instance Module

## modules/ec2-instance/variables.tf

```hcl
variable "ami_id" {}
variable "instance_type" {}
variable "subnet_id" {}
variable "security_group_ids" {}
variable "environment" {}
variable "project_name" {}
```

## modules/ec2-instance/main.tf

```hcl
resource "aws_instance" "this" {

  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = var.security_group_ids

  tags = {
    Name = "${var.project_name}-${var.environment}-server"
  }
}
```

## modules/ec2-instance/outputs.tf

```hcl
output "instance_id" {
  value = aws_instance.this.id
}

output "public_ip" {
  value = aws_instance.this.public_ip
}
```

---

# Root main.tf

```hcl
data "aws_ami" "amazon_linux" {

  most_recent = true

  owners = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*"]
  }
}

module "vpc" {

  source = "./modules/vpc"

  cidr               = var.vpc_cidr
  public_subnet_cidr = var.subnet_cidr

  environment  = local.environment
  project_name = var.project_name
}

module "security_group" {

  source = "./modules/security-group"

  vpc_id = module.vpc.vpc_id

  ingress_ports = var.ingress_ports

  environment  = local.environment
  project_name = var.project_name
}

module "ec2" {

  source = "./modules/ec2-instance"

  ami_id = data.aws_ami.amazon_linux.id

  instance_type = var.instance_type

  subnet_id = module.vpc.subnet_id

  security_group_ids = [
    module.security_group.sg_id
  ]

  environment  = local.environment
  project_name = var.project_name
}
```

---

# Root outputs.tf

```hcl
output "vpc_id" {
  value = module.vpc.vpc_id
}

output "subnet_id" {
  value = module.vpc.subnet_id
}

output "security_group_id" {
  value = module.security_group.sg_id
}

output "instance_id" {
  value = module.ec2.instance_id
}

output "public_ip" {
  value = module.ec2.public_ip
}
```

---

# Environment Variables Files

## dev.tfvars

```hcl
vpc_cidr      = "10.0.0.0/16"
subnet_cidr   = "10.0.1.0/24"
instance_type = "t2.micro"

ingress_ports = [
  22,
  80
]
```

### Characteristics

* Smallest environment
* SSH enabled
* HTTP enabled
* Lowest cost

---

## staging.tfvars

```hcl
vpc_cidr      = "10.1.0.0/16"
subnet_cidr   = "10.1.1.0/24"
instance_type = "t2.small"

ingress_ports = [
  22,
  80,
  443
]
```

### Characteristics

* Pre-production testing
* SSH enabled
* HTTP enabled
* HTTPS enabled

---

## prod.tfvars

```hcl
vpc_cidr      = "10.2.0.0/16"
subnet_cidr   = "10.2.1.0/24"
instance_type = "t3.small"

ingress_ports = [
  80,
  443
]
```

### Characteristics

* Production workload
* SSH disabled
* HTTP enabled
* HTTPS enabled

---

# Deployment Steps

## Initialize Terraform

```bash
terraform init
```

---

## Create Workspaces

```bash
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod
```

---

## Deploy Dev

```bash
terraform workspace select dev

terraform plan -var-file="dev.tfvars"

terraform apply -var-file="dev.tfvars"
```

---

## Deploy Staging

```bash
terraform workspace select staging

terraform plan -var-file="staging.tfvars"

terraform apply -var-file="staging.tfvars"
```

---

## Deploy Production

```bash
terraform workspace select prod

terraform plan -var-file="prod.tfvars"

terraform apply -var-file="prod.tfvars"
```

---

# Validation

```bash
terraform fmt -recursive

terraform validate
```

Expected Output:

```text
Success! The configuration is valid.
```

---

# Verification Checklist

Verify the following in AWS Console:

* Three VPCs created
* Three Subnets created
* Three Security Groups created
* Three EC2 Instances created
* Three Internet Gateways created
* Separate CIDR ranges
* Environment-specific tags

Expected Resources:

| Environment | VPC CIDR    | Instance Type |
| ----------- | ----------- | ------------- |
| Dev         | 10.0.0.0/16 | t2.micro      |
| Staging     | 10.1.0.0/16 | t2.small      |
| Prod        | 10.2.0.0/16 | t3.small      |

Expected Instance Names:

```text
terraweek-dev-server
terraweek-staging-server
terraweek-prod-server
```

---

# Workspace Outputs

Execute:

```bash
terraform workspace select dev
terraform output

terraform workspace select staging
terraform output

terraform workspace select prod
terraform output
```

Take screenshots and include them here.

## Screenshot Placeholder

### Dev Workspace Output

(Add Screenshot)

### Staging Workspace Output

(Add Screenshot)

### Prod Workspace Output

(Add Screenshot)

---

# AWS Console Screenshots

Add screenshots showing:

* Dev environment
* Staging environment
* Production environment

All running simultaneously.

## Screenshot Placeholder

(Add Screenshot Here)

---

# Terraform Best Practices Guide

## 1. File Structure

Separate:

* providers.tf
* variables.tf
* locals.tf
* main.tf
* outputs.tf

---

## 2. State Management

* Use remote backend
* Enable encryption
* Enable state locking
* Enable versioning

---

## 3. Variables

* Never hardcode values
* Use tfvars files
* Use validation blocks

---

## 4. Modules

* One responsibility per module
* Define inputs
* Define outputs
* Version modules

---

## 5. Workspaces

* Use workspaces for environment isolation
* Reference terraform.workspace

---

## 6. Security

* Ignore tfstate files
* Ignore tfvars files
* Restrict backend access
* Encrypt state

---

## 7. Commands

Always run:

```bash
terraform fmt
terraform validate
terraform plan
```

Before:

```bash
terraform apply
```

---

## 8. Tagging

Tag every resource:

```text
Project
Environment
ManagedBy
Workspace
```

---

## 9. Naming Standards

Pattern:

```text
<project>-<environment>-<resource>
```

Examples:

```text
terraweek-dev-vpc
terraweek-prod-server
```

---

## 10. Cleanup

Always destroy unused environments.

---

# Destroy Infrastructure

## Destroy Production

```bash
terraform workspace select prod

terraform destroy -var-file="prod.tfvars"
```

## Destroy Staging

```bash
terraform workspace select staging

terraform destroy -var-file="staging.tfvars"
```

## Destroy Development

```bash
terraform workspace select dev

terraform destroy -var-file="dev.tfvars"
```

---

# Delete Workspaces

```bash
terraform workspace select default

terraform workspace delete dev
terraform workspace delete staging
terraform workspace delete prod
```

---

# Final Verification

Confirm:

* All EC2 instances removed
* All VPCs removed
* All Security Groups removed
* All Internet Gateways removed
* No billable resources remain

AWS account should be completely clean.

---

# TerraWeek Learning Summary

| Day | Concepts Learned                                                          |
| --- | ------------------------------------------------------------------------- |
| 61  | Infrastructure as Code, HCL, Terraform Basics, Init, Plan, Apply, Destroy |
| 62  | Providers, Resources, Dependencies, Lifecycle Rules                       |
| 63  | Variables, Outputs, Data Sources, Locals, Functions                       |
| 64  | Remote Backend, State Locking, Import, Drift Detection                    |
| 65  | Custom Modules, Registry Modules, Versioning                              |
| 66  | EKS Provisioning Using Terraform Modules                                  |
| 67  | Terraform Workspaces, Multi-Environment Infrastructure, Capstone Project  |

---

# Key Takeaways

* One codebase can manage multiple environments.
* Terraform Workspaces provide isolated state management.
* Custom modules improve reusability and maintainability.
* Environment-specific tfvars simplify configuration management.
* Consistent tagging and naming improve governance.
* Infrastructure should always be version-controlled and reproducible.
* Terraform enables scalable, production-grade Infrastructure as Code practices.

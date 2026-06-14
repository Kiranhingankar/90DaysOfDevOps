# Day 65 - Terraform Modules: Build Reusable Infrastructure

## Objective

Today I learned how to create reusable Terraform modules and use public registry modules to build scalable Infrastructure as Code (IaC). Instead of writing everything in a single `main.tf` file, I separated infrastructure into reusable components that can be shared across projects and environments.

---

# What is a Terraform Module?

A Terraform module is a collection of Terraform configuration files stored in a directory.

Modules allow us to:

* Reuse infrastructure code
* Reduce duplication
* Improve maintainability
* Standardize deployments
* Scale infrastructure across environments

Terraform modules are similar to functions in programming:

* Write once
* Use many times
* Pass inputs
* Return outputs

---

# Root Module vs Child Module

## Root Module

The root module is the main Terraform configuration that Terraform executes directly.

Examples:

* `main.tf`
* `variables.tf`
* `outputs.tf`
* `providers.tf`

Responsibilities:

* Calls child modules
* Manages overall infrastructure
* Passes values into modules

---

## Child Module

A child module is a reusable module called by another Terraform configuration.

Examples:

* EC2 Module
* Security Group Module

Responsibilities:

* Manage a specific resource or service
* Accept inputs through variables
* Return outputs

---

# Project Structure

```text
terraform-modules/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
└── modules/
    ├── ec2-instance/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── security-group/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

---

# Custom EC2 Module

## modules/ec2-instance/variables.tf

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "subnet_id" {
  type = string
}

variable "security_group_ids" {
  type = list(string)
}

variable "instance_name" {
  type = string
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

---

## modules/ec2-instance/main.tf

```hcl
resource "aws_instance" "this" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = var.security_group_ids

  tags = merge(
    {
      Name = var.instance_name
    },
    var.tags
  )
}
```

---

## modules/ec2-instance/outputs.tf

```hcl
output "instance_id" {
  value = aws_instance.this.id
}

output "public_ip" {
  value = aws_instance.this.public_ip
}

output "private_ip" {
  value = aws_instance.this.private_ip
}
```

---

# Custom Security Group Module

## modules/security-group/variables.tf

```hcl
variable "vpc_id" {
  type = string
}

variable "sg_name" {
  type = string
}

variable "ingress_ports" {
  type    = list(number)
  default = [22, 80]
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

---

## modules/security-group/main.tf

```hcl
resource "aws_security_group" "this" {
  name   = var.sg_name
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

  tags = var.tags
}
```

---

## modules/security-group/outputs.tf

```hcl
output "sg_id" {
  value = aws_security_group.this.id
}
```

---

# Root Module Configuration

## providers.tf

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

---

## locals.tf

```hcl
locals {
  common_tags = {
    Environment = "Dev"
    Project     = "Terraform-Modules"
    Owner       = "Kiran"
  }
}
```

---

# Using the Official Terraform Registry VPC Module

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "terraweek-vpc"
  cidr = "10.0.0.0/16"

  azs = [
    "ap-south-1a",
    "ap-south-1b"
  ]

  public_subnets = [
    "10.0.1.0/24",
    "10.0.2.0/24"
  ]

  private_subnets = [
    "10.0.3.0/24",
    "10.0.4.0/24"
  ]

  enable_nat_gateway   = false
  enable_dns_hostnames = true

  tags = local.common_tags
}
```

---

# Amazon Linux AMI Data Source

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true

  owners = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*"]
  }
}
```

---

# Security Group Module Call

```hcl
module "web_sg" {
  source        = "./modules/security-group"
  vpc_id        = module.vpc.vpc_id
  sg_name       = "terraweek-web-sg"
  ingress_ports = [22, 80, 443]
  tags          = local.common_tags
}
```

---

# EC2 Module Calls

## Web Server

```hcl
module "web_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  instance_type      = "t2.micro"
  subnet_id          = module.vpc.public_subnets[0]
  security_group_ids = [module.web_sg.sg_id]

  instance_name = "terraweek-web"

  tags = local.common_tags
}
```

---

## API Server

```hcl
module "api_server" {
  source             = "./modules/ec2-instance"
  ami_id             = data.aws_ami.amazon_linux.id
  instance_type      = "t2.micro"
  subnet_id          = module.vpc.public_subnets[0]
  security_group_ids = [module.web_sg.sg_id]

  instance_name = "terraweek-api"

  tags = local.common_tags
}
```

---

# Root Outputs

## outputs.tf

```hcl
output "web_server_ip" {
  value = module.web_server.public_ip
}

output "api_server_ip" {
  value = module.api_server.public_ip
}
```

---

# Terraform Commands Used

Initialize Terraform

```bash
terraform init
```

Validate Configuration

```bash
terraform validate
```

View Execution Plan

```bash
terraform plan
```

Create Infrastructure

```bash
terraform apply
```

Upgrade Module Versions

```bash
terraform init -upgrade
```

View State

```bash
terraform state list
```

Destroy Infrastructure

```bash
terraform destroy
```

---

# Module Download Location

Terraform downloads registry modules into:

```text
.terraform/modules/
```

This directory contains all downloaded module source code and metadata.

---

# State File Example

```text
module.vpc.aws_vpc.this[0]

module.web_sg.aws_security_group.this

module.web_server.aws_instance.this

module.api_server.aws_instance.this
```

This shows how Terraform organizes resources created by modules.

---

# Comparison: Hand-Written VPC vs Registry VPC Module

## Hand-Written VPC

Resources typically created manually:

* VPC
* Internet Gateway
* Public Subnet
* Private Subnet
* Route Table
* Route Table Association

Approximate Resources:

```text
5-8 Resources
```

---

## Registry VPC Module

Automatically creates:

* VPC
* Internet Gateway
* Public Subnets
* Private Subnets
* Route Tables
* Route Table Associations
* Network ACLs
* DHCP Options
* Additional Networking Components

Approximate Resources:

```text
15+ Resources
```

Benefits:

* Less code
* Production-ready architecture
* Community maintained
* Frequently updated
* Easier to scale

---

# Verification

After deployment:

* Two EC2 instances were successfully created.
* Both instances used the same Security Group.
* Both instances were deployed using the same reusable EC2 module.
* Instances had different names:

  * terraweek-web
  * terraweek-api
* Infrastructure was successfully provisioned using custom and registry modules.

---

# Screenshot Section

Add the following screenshots:

## Screenshot 1

Terraform Project Structure

![Project Structure Screenshot](images/project-structure.png)

---

## Screenshot 2

Terraform Apply Successful

![Terraform Apply Screenshot](images/terraform-apply.png)

---

## Screenshot 3

Terraform State List

![Terraform State Screenshot](images/state-list.png)

---

## Screenshot 4

AWS Console Showing Both EC2 Instances

![EC2 Instances Screenshot](images/ec2-instances.png)

---

# Five Terraform Module Best Practices

## 1. Always Pin Module Versions

Pin versions for registry modules to avoid unexpected changes.

Example:

```hcl
version = "~> 5.0"
```

---

## 2. Keep Modules Focused

Each module should have a single responsibility.

Examples:

* EC2 Module
* Security Group Module
* VPC Module

---

## 3. Use Variables for Configuration

Avoid hardcoded values and make modules reusable through variables.

---

## 4. Always Define Outputs

Expose important resource information such as IDs, ARNs, and IP addresses.

---

## 5. Add Documentation

Every module should include a README explaining:

* Purpose
* Inputs
* Outputs
* Usage examples

---

# Key Takeaways

* Terraform modules are reusable infrastructure components.
* Child modules help reduce duplication.
* Dynamic blocks generate repeated configurations efficiently.
* Registry modules accelerate development.
* Outputs allow modules to communicate.
* Version pinning improves stability.
* Modules are essential for scalable Infrastructure as Code.

---

# Conclusion

Today I built reusable Terraform modules for EC2 instances and Security Groups, deployed multiple servers using the same module, and leveraged the official Terraform Registry VPC module to simplify networking infrastructure. This exercise demonstrated how modules enable scalable, maintainable, and production-ready Infrastructure as Code.

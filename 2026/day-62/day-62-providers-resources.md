# Day 62 – Providers, Resources and Dependencies

## Objective

Build a complete AWS networking stack using Terraform and understand how Terraform manages dependencies between resources.

---

# What I Learned

Today I learned how Terraform uses providers, resources, implicit dependencies, explicit dependencies, lifecycle rules, and dependency graphs to build and manage infrastructure in the correct order.

Terraform does not execute resources randomly. It analyzes references between resources and creates a dependency graph to determine the correct creation and destruction order.

---

# Project Structure

```text
terraform-aws-infra/
├── providers.tf
├── main.tf
├── .terraform.lock.hcl
└── graph.png
```

---

# Task 1: AWS Provider Configuration

## providers.tf

```hcl
terraform {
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

## Initialize Terraform

```bash
terraform init
```

Example output:

```text
Initializing provider plugins...

Installing hashicorp/aws v5.99.1...
```

---

## What Does `.terraform.lock.hcl` Do?

Terraform automatically creates a lock file after initialization.

Purpose:

* Locks provider versions
* Ensures consistency across environments
* Prevents unexpected provider upgrades
* Makes team collaboration predictable

Example:

```hcl
provider "registry.terraform.io/hashicorp/aws" {
  version = "5.99.1"
}
```

---

## Provider Version Constraints

### `~> 5.0`

Allows:

```text
5.0
5.1
5.50
5.99
```

Blocks:

```text
6.0+
```

Equivalent:

```text
>= 5.0
< 6.0
```

Recommended for production.

---

### `>= 5.0`

Allows:

```text
5.x
6.x
7.x
```

May introduce breaking changes.

---

### `= 5.0.0`

Only allows:

```text
5.0.0
```

Very strict version pinning.

---

# Task 2: Build a VPC from Scratch

## Complete Infrastructure Configuration

### VPC

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "TerraWeek-VPC"
  }
}
```

Purpose:

* Creates an isolated AWS network
* CIDR block provides 65,536 IP addresses

---

### Public Subnet

```hcl
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "TerraWeek-Public-Subnet"
  }
}
```

Purpose:

* Creates a subnet inside the VPC
* Automatically assigns public IPs

---

### Internet Gateway

```hcl
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "TerraWeek-IGW"
  }
}
```

Purpose:

* Allows internet access to the VPC

---

### Route Table

```hcl
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name = "TerraWeek-Public-RT"
  }
}
```

Purpose:

* Routes internet traffic through the Internet Gateway

---

### Route Table Association

```hcl
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

Purpose:

* Connects subnet to route table

---

## Terraform Plan

```bash
terraform plan
```

Expected output:

```text
Plan: 5 to add, 0 to change, 0 to destroy
```

---

## Terraform Apply

```bash
terraform apply
```

Expected result:

```text
Apply complete!
```

AWS Console should show:

* VPC
* Public Subnet
* Internet Gateway
* Route Table
* Route Table Association

All connected together.

---

# Task 3: Understanding Implicit Dependencies

Terraform automatically creates resources in the correct order by analyzing references.

Example:

```hcl
vpc_id = aws_vpc.main.id
```

Terraform understands:

```text
Subnet depends on VPC
```

Therefore:

```text
Create VPC
↓
Create Subnet
```

---

## Implicit Dependencies Found

### Subnet

```text
aws_subnet.public
    ↓
aws_vpc.main
```

---

### Internet Gateway

```text
aws_internet_gateway.igw
    ↓
aws_vpc.main
```

---

### Route Table

```text
aws_route_table.public
    ↓
aws_vpc.main

aws_route_table.public
    ↓
aws_internet_gateway.igw
```

---

### Route Table Association

```text
aws_route_table_association.public
    ↓
aws_subnet.public

aws_route_table_association.public
    ↓
aws_route_table.public
```

---

## How Terraform Knows Creation Order

Terraform scans resource references.

Whenever one resource uses another resource's attribute, Terraform automatically creates a dependency relationship.

Example:

```hcl
subnet_id = aws_subnet.public.id
```

Terraform knows:

```text
Subnet must exist first.
```

---

## What Happens if Subnet Is Created Before VPC?

AWS would return an error:

```text
VPC does not exist
```

Terraform prevents this by calculating dependencies before execution.

---

# Task 4: Add Security Group and EC2 Instance

## Security Group

```hcl
resource "aws_security_group" "main" {
  name   = "terraweek-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "TerraWeek-SG"
  }
}
```

Purpose:

* Allows SSH access (22)
* Allows HTTP access (80)
* Allows all outbound traffic

---

## EC2 Instance

```hcl
resource "aws_instance" "main" {
  ami                    = "ami-xxxxxxxx"
  instance_type          = "t2.micro"

  subnet_id = aws_subnet.public.id

  vpc_security_group_ids = [
    aws_security_group.main.id
  ]

  associate_public_ip_address = true

  tags = {
    Name = "TerraWeek-Server"
  }
}
```

Purpose:

* Launches Amazon Linux instance
* Places instance inside subnet
* Associates security group
* Assigns public IP address

---

## New Dependencies

```text
aws_instance.main
    ↓
aws_subnet.public

aws_instance.main
    ↓
aws_security_group.main
```

---

# Task 5: Explicit Dependencies Using depends_on

## S3 Bucket

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "terraweek-logs-demo-12345"

  depends_on = [
    aws_instance.main
  ]
}
```

---

## Why Use depends_on?

Terraform cannot always detect logical dependencies.

Example:

```text
EC2 Instance
↓
Application Setup
↓
S3 Bucket Usage
```

No direct resource reference exists.

Use:

```hcl
depends_on = [aws_instance.main]
```

to force Terraform to create the EC2 instance first.

---

## Real-World Examples

### Example 1

Create EC2 instance before running a provisioning script.

```text
EC2
↓
Remote Provisioner
```

---

### Example 2

Create IAM role before Lambda function deployment.

```text
IAM Role
↓
Lambda Function
```

---

# Dependency Graph

Command:

```bash
terraform graph | dot -Tpng > graph.png
```

Alternative:

```bash
terraform graph
```

Example visualization:

```text
aws_vpc.main
│
├── aws_subnet.public
│   │
│   ├── aws_route_table_association.public
│   │
│   └── aws_instance.main
│
├── aws_internet_gateway.igw
│
├── aws_route_table.public
│   │
│   └── aws_route_table_association.public
│
└── aws_security_group.main
    │
    └── aws_instance.main
        │
        └── aws_s3_bucket.logs
```

---

# Implicit vs Explicit Dependencies

## Implicit Dependency

Created automatically through references.

Example:

```hcl
vpc_id = aws_vpc.main.id
```

Terraform automatically understands the dependency.

Examples:

* Subnet → VPC
* Route Table → Internet Gateway
* EC2 → Security Group

---

## Explicit Dependency

Created manually using:

```hcl
depends_on
```

Example:

```hcl
depends_on = [aws_instance.main]
```

Used when Terraform cannot automatically determine the relationship.

---

# Task 6: Lifecycle Rules

## create_before_destroy

```hcl
lifecycle {
  create_before_destroy = true
}
```

Purpose:

* Creates replacement resource first
* Destroys old resource later
* Minimizes downtime

Example:

* Replacing EC2 instances
* Load balancer updates

---

## prevent_destroy

```hcl
lifecycle {
  prevent_destroy = true
}
```

Purpose:

* Prevents accidental deletion

Example:

* Production databases
* Critical storage buckets

---

## ignore_changes

```hcl
lifecycle {
  ignore_changes = [
    tags
  ]
}
```

Purpose:

* Ignores modifications made outside Terraform

Example:

* AWS-generated tags
* Changes by another automation tool

---

## Example Lifecycle Configuration

```hcl
resource "aws_instance" "main" {

  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

---

# Terraform Destroy

Command:

```bash
terraform destroy
```

Terraform destroys resources in reverse dependency order.

Example:

```text
aws_s3_bucket.logs
↓
aws_instance.main
↓
aws_security_group.main
↓
aws_route_table_association.public
↓
aws_route_table.public
↓
aws_internet_gateway.igw
↓
aws_subnet.public
↓
aws_vpc.main
```

Reason:

A parent resource cannot be deleted while dependent resources still exist.

---

# Key Takeaways

1. Providers allow Terraform to communicate with cloud platforms.
2. Resources represent infrastructure components.
3. Terraform automatically creates implicit dependencies through references.
4. Explicit dependencies are created using `depends_on`.
5. Dependency graphs determine creation and destruction order.
6. Lifecycle rules control how resources are updated and destroyed.
7. Terraform focuses on desired state rather than execution steps.
8. Infrastructure can be visualized using `terraform graph`.
9. Terraform destroys resources in reverse dependency order.
10. Understanding dependencies is essential for building production infrastructure.

---

# Screenshots to Include

## Screenshot 1

Terraform Apply Output

Insert screenshot here:

```text
docs/images/terraform-apply.png
```

---

## Screenshot 2

AWS VPC Console

Insert screenshot here:

```text
docs/images/aws-vpc-console.png
```

---

## Screenshot 3

Dependency Graph

Insert screenshot here:

```text
docs/images/terraform-graph.png
```

---

# Conclusion

Today I built a complete AWS networking stack using Terraform, including a VPC, public subnet, internet gateway, route table, security group, EC2 instance, and S3 bucket. I learned how Terraform automatically determines resource creation order through implicit dependencies and how explicit dependencies can be defined using `depends_on`. I also explored lifecycle rules and dependency graph visualization using `terraform graph`.

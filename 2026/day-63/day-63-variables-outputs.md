# Day 63 – Variables, Outputs, Data Sources and Expressions

## Objective

The goal of Day 63 is to make Terraform configurations dynamic, reusable, and environment-aware by removing hardcoded values and replacing them with variables, outputs, data sources, locals, and expressions.

---

# Task 1: Extract Variables

## variables.tf

```hcl
variable "region" {
  description = "AWS Region"
  type        = string
  default     = "ap-south-1"
}

variable "vpc_cidr" {
  description = "VPC CIDR Block"
  type        = string
  default     = "10.0.0.0/16"
}

variable "subnet_cidr" {
  description = "Subnet CIDR Block"
  type        = string
  default     = "10.0.1.0/24"
}

variable "instance_type" {
  description = "EC2 Instance Type"
  type        = string
  default     = "t2.micro"
}

variable "project_name" {
  description = "Project Name"
  type        = string
}

variable "environment" {
  description = "Environment Name"
  type        = string
  default     = "dev"
}

variable "allowed_ports" {
  description = "Allowed Ports"
  type        = list(number)

  default = [
    22,
    80,
    443
  ]
}

variable "extra_tags" {
  description = "Additional Resource Tags"
  type        = map(string)

  default = {}
}
```

## Terraform Variable Types

Terraform supports several variable types. The most commonly used are:

| Type   | Example                   |
| ------ | ------------------------- |
| string | `"dev"`                   |
| number | `8080`                    |
| bool   | `true`                    |
| list   | `[22, 80, 443]`           |
| map    | `{ environment = "dev" }` |

---

# Replacing Hardcoded Values

Before:

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

After:

```hcl
provider "aws" {
  region = var.region
}
```

Before:

```hcl
instance_type = "t2.micro"
```

After:

```hcl
instance_type = var.instance_type
```

Terraform now prompts for any variable that has no default value:

```bash
terraform plan
```

Example:

```text
var.project_name
  Project Name

Enter a value:
```

---

# Task 2: Variable Files and Precedence

## terraform.tfvars

```hcl
project_name  = "terraweek"
environment   = "dev"
instance_type = "t2.micro"
```

## prod.tfvars

```hcl
project_name  = "terraweek"
environment   = "prod"
instance_type = "t3.small"

vpc_cidr      = "10.1.0.0/16"
subnet_cidr   = "10.1.1.0/24"
```

---

## Using terraform.tfvars

```bash
terraform plan
```

Terraform automatically loads `terraform.tfvars`.

---

## Using prod.tfvars

```bash
terraform plan -var-file="prod.tfvars"
```

---

## CLI Override

```bash
terraform plan -var="instance_type=t2.nano"
```

---

## Environment Variable Override

```bash
export TF_VAR_environment="staging"

terraform plan
```

---

# Variable Precedence

Lowest Priority → Highest Priority

```text
1. Variable Defaults
2. TF_VAR_* Environment Variables
3. terraform.tfvars
4. *.auto.tfvars
5. -var-file
6. -var
```

### Example

Default:

```hcl
instance_type = "t2.micro"
```

terraform.tfvars:

```hcl
instance_type = "t3.micro"
```

CLI:

```bash
terraform plan -var="instance_type=t2.nano"
```

Result:

```text
t2.nano
```

CLI variables always win.

---

# Task 3: Outputs

## outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}

output "instance_id" {
  value = aws_instance.web.id
}

output "instance_public_ip" {
  value = aws_instance.web.public_ip
}

output "instance_public_dns" {
  value = aws_instance.web.public_dns
}

output "security_group_id" {
  value = aws_security_group.web_sg.id
}
```

---

## Verify Outputs

Apply infrastructure:

```bash
terraform apply
```

Example output:

```text
Outputs:

vpc_id              = vpc-0a1b2c3d4e5f6g7h
subnet_id           = subnet-0a1b2c3d4e5f6g7h
instance_id         = i-0123456789abcdef0
instance_public_ip  = 13.233.xxx.xxx
instance_public_dns = ec2-13-233-xxx-xxx.ap-south-1.compute.amazonaws.com
security_group_id   = sg-0123456789abcdef0
```

### Screenshot

Insert screenshot here after successful apply.

```text
[Screenshot of terraform apply outputs]
```

---

## Useful Output Commands

Show all outputs:

```bash
terraform output
```

Show specific output:

```bash
terraform output instance_public_ip
```

JSON format:

```bash
terraform output -json
```

---

# Task 4: Data Sources

## Amazon Linux 2 AMI Lookup

```hcl
data "aws_ami" "amazon_linux" {

  most_recent = true

  owners = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  filter {
    name   = "root-device-type"
    values = ["gp2"]
  }
}
```

Use it in EC2:

```hcl
resource "aws_instance" "web" {

  ami           = data.aws_ami.amazon_linux.id
  instance_type = var.instance_type
}
```

---

## Availability Zones Data Source

```hcl
data "aws_availability_zones" "available" {}
```

Use first available AZ:

```hcl
availability_zone = data.aws_availability_zones.available.names[0]
```

---

# Resource vs Data Source

| Resource               | Data Source                |
| ---------------------- | -------------------------- |
| Creates infrastructure | Reads infrastructure       |
| Managed by Terraform   | Read-only                  |
| Changes state          | Does not change state      |
| Example: EC2 Instance  | Example: Latest AMI Lookup |

---

# Task 5: Locals for Dynamic Values

## Locals Block

```hcl
locals {

  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

---

## Dynamic Name Tags

VPC:

```hcl
Name = "${local.name_prefix}-vpc"
```

Subnet:

```hcl
Name = "${local.name_prefix}-subnet"
```

Instance:

```hcl
Name = "${local.name_prefix}-server"
```

---

## Tag Merging

```hcl
tags = merge(
  local.common_tags,
  {
    Name = "${local.name_prefix}-server"
  },
  var.extra_tags
)
```

Result:

```text
Project=terraweek
Environment=dev
ManagedBy=Terraform
Name=terraweek-dev-server
```

---

# Task 6: Built-in Functions and Expressions

## String Functions

Uppercase:

```hcl
upper("terraweek")
```

Output:

```text
TERRAWEEK
```

---

Join:

```hcl
join("-", ["terra", "week", "2026"])
```

Output:

```text
terra-week-2026
```

---

Format:

```hcl
format("arn:aws:s3:::%s", "my-bucket")
```

Output:

```text
arn:aws:s3:::my-bucket
```

---

## Collection Functions

Length:

```hcl
length(["a", "b", "c"])
```

Output:

```text
3
```

---

Lookup:

```hcl
lookup({dev = "t2.micro", prod = "t3.small"}, "dev")
```

Output:

```text
t2.micro
```

---

ToSet:

```hcl
toset(["a", "b", "a"])
```

Output:

```text
["a", "b"]
```

---

## Networking Function

```hcl
cidrsubnet("10.0.0.0/16", 8, 1)
```

Output:

```text
10.0.1.0/24
```

---

## Conditional Expression

```hcl
instance_type = var.environment == "prod" ? "t3.small" : "t2.micro"
```

Meaning:

```text
If environment is prod:
    t3.small

Else:
    t2.micro
```

---

# Five Most Useful Terraform Functions

## 1. merge()

Combines multiple maps.

```hcl
merge(map1, map2)
```

Useful for tags and configuration maps.

---

## 2. lookup()

Retrieves values from maps.

```hcl
lookup(map, key)
```

Useful for environment-specific settings.

---

## 3. cidrsubnet()

Creates subnets dynamically.

```hcl
cidrsubnet(base_cidr, newbits, netnum)
```

Useful for VPC design.

---

## 4. length()

Counts elements in collections.

```hcl
length(list)
```

Useful for loops and validations.

---

## 5. format()

Builds formatted strings.

```hcl
format("arn:aws:s3:::%s", bucket_name)
```

Useful for ARNs, URLs, and resource names.

---

# Difference Between Variable, Local, Output, and Data

| Component   | Purpose                                        |
| ----------- | ---------------------------------------------- |
| Variable    | Accepts input values from users                |
| Local       | Stores reusable calculated values              |
| Output      | Displays values after deployment               |
| Data Source | Reads information from existing infrastructure |

Examples:

```hcl
variable "environment" {}
```

User input.

```hcl
local.name_prefix = "terraweek-dev"
```

Reusable value.

```hcl
output "instance_public_ip" {}
```

Displays information.

```hcl
data "aws_ami" "amazon_linux" {}
```

Reads AWS information.

---

# Key Learnings

* Removed hardcoded values using variables
* Used tfvars files for multiple environments
* Learned variable precedence
* Added outputs for infrastructure details
* Used data sources for dynamic AMI lookup
* Used availability zones dynamically
* Created reusable local values
* Implemented consistent tagging strategy
* Practiced Terraform functions
* Used conditional expressions for environment-aware deployments

---

# Conclusion

Day 63 transformed a static Terraform configuration into a reusable and production-ready infrastructure codebase.

The configuration now supports:

* Multiple environments
* Dynamic AMI selection
* Reusable variables
* Consistent tagging
* Output automation
* Conditional infrastructure sizing

This approach follows Infrastructure as Code best practices and makes Terraform configurations easier to maintain, scale, and reuse across projects.

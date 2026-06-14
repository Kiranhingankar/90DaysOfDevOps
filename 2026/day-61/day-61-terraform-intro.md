# Day 61 – Introduction to Terraform and Your First AWS Infrastructure

## Objective

Today I learned the fundamentals of Terraform and Infrastructure as Code (IaC). I installed Terraform, configured AWS credentials, created AWS resources using code, explored Terraform state management, modified infrastructure, and finally destroyed all created resources.

---

# What is Infrastructure as Code (IaC)?

Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure through code instead of manually creating resources through cloud consoles. Using IaC allows teams to define servers, storage, networking, and other cloud resources in configuration files that can be version-controlled and reused.

IaC is important in DevOps because it enables automation, consistency, repeatability, and collaboration. Instead of manually creating resources every time, infrastructure can be deployed reliably using code.

---

# Problems Solved by IaC

Traditional manual provisioning creates several challenges:

* Human errors during configuration
* Inconsistent environments
* Lack of version control
* Difficult disaster recovery
* Time-consuming infrastructure setup

IaC solves these problems by:

* Automating infrastructure deployment
* Maintaining consistent environments
* Allowing infrastructure versioning through Git
* Enabling quick recovery and recreation
* Reducing manual effort

---

# Terraform vs Other Tools

## Terraform

Terraform is an Infrastructure Provisioning tool used to create and manage cloud resources such as:

* EC2 Instances
* S3 Buckets
* VPCs
* Databases
* Kubernetes Clusters

Terraform uses HashiCorp Configuration Language (HCL).

---

## AWS CloudFormation

CloudFormation is AWS's native Infrastructure as Code service.

### Advantages

* Deep AWS integration
* Managed by AWS

### Limitations

* Works only with AWS

Terraform supports multiple cloud providers including AWS, Azure, Google Cloud, Kubernetes, Docker, and GitHub.

---

## Ansible

Ansible focuses on Configuration Management.

Terraform creates infrastructure.

Example:

* Create EC2 instance → Terraform
* Install Nginx on EC2 → Ansible

---

## Pulumi

Pulumi allows infrastructure provisioning using programming languages such as:

* Python
* JavaScript
* TypeScript
* Go
* C#

Terraform uses HCL, while Pulumi uses general-purpose programming languages.

---

# Declarative and Cloud-Agnostic Concepts

## Declarative

Terraform is declarative, meaning we describe the desired end state rather than the exact steps required to create resources.

Example:

```hcl
resource "aws_instance" "web" {
  instance_type = "t2.micro"
}
```

Terraform determines how to create the resource automatically.

---

## Cloud-Agnostic

Terraform can manage resources across different cloud providers using the same workflow.

Examples:

AWS:

```hcl
resource "aws_instance" "web" {}
```

Azure:

```hcl
resource "azurerm_linux_virtual_machine" "vm" {}
```

Google Cloud:

```hcl
resource "google_compute_instance" "vm" {}
```

---

# Installing Terraform

## Linux Installation

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update

sudo apt install terraform
```

## Verify Installation

```bash
terraform -version
```

Expected Output:

```text
Terraform v1.x.x
```

---

# AWS CLI Configuration

## Configure AWS Credentials

```bash
aws configure
```

Provide:

```text
AWS Access Key ID
AWS Secret Access Key
Default Region (ap-south-1)
Output Format (json)
```

## Verify AWS Access

```bash
aws sts get-caller-identity
```

Expected Output:

```json
{
  "UserId": "...",
  "Account": "...",
  "Arn": "..."
}
```

This confirms successful authentication with AWS.

---

# Creating the Terraform Project

Create a working directory:

```bash
mkdir terraform-basics
cd terraform-basics
```

Create the main Terraform configuration file:

```bash
touch main.tf
```

---

# Terraform Configuration

## main.tf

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

resource "aws_s3_bucket" "mybucket" {
  bucket = "terraweek-yourname-2026"
}

resource "aws_instance" "web" {
  ami           = "ami-0f5ee92e2d63afc18"
  instance_type = "t2.micro"

  tags = {
    Name = "TerraWeek-Day1"
  }
}
```

---

# Terraform Lifecycle Commands

## terraform init

```bash
terraform init
```

Purpose:

* Initializes Terraform working directory
* Downloads required providers
* Creates the `.terraform` directory

### What Does It Download?

Terraform downloads provider plugins such as:

```text
hashicorp/aws
```

These plugins are stored in:

```text
.terraform/
```

---

## terraform validate

```bash
terraform validate
```

Checks configuration syntax and validates Terraform files.

---

## terraform fmt

```bash
terraform fmt
```

Formats Terraform code according to standard conventions.

---

## terraform plan

```bash
terraform plan
```

Creates an execution plan showing what Terraform will do before making changes.

Example:

```text
+ create aws_s3_bucket
+ create aws_instance
```

No resources are created during this step.

---

## terraform apply

```bash
terraform apply
```

Applies the planned changes and creates resources.

Expected Result:

* S3 Bucket created
* EC2 Instance launched

---

# Resource Verification

## S3 Bucket Verification

Navigate to:

```text
AWS Console → S3
```

Verify the bucket exists.

---

## EC2 Verification

Navigate to:

```text
AWS Console → EC2 → Instances
```

Verify the instance is running and tagged:

```text
Name = TerraWeek-Day1
```

---

# How Terraform Knows Existing Resources

Terraform tracks all managed resources using the state file:

```text
terraform.tfstate
```

When running:

```bash
terraform plan
```

Terraform compares:

```text
Current State
vs
Desired Configuration
```

If the S3 bucket already exists in the state file, Terraform does not attempt to recreate it.

---

# Understanding Terraform State

Terraform stores resource information in:

```text
terraform.tfstate
```

This file acts as Terraform's source of truth.

---

# State Commands

## Show Entire State

```bash
terraform show
```

Displays all managed resources in a human-readable format.

---

## List Managed Resources

```bash
terraform state list
```

Example Output:

```text
aws_s3_bucket.mybucket
aws_instance.web
```

---

## Show S3 Bucket Details

```bash
terraform state show aws_s3_bucket.mybucket
```

Displays:

* Bucket Name
* ARN
* Tags
* Metadata

---

## Show EC2 Details

```bash
terraform state show aws_instance.web
```

Displays:

* Instance ID
* Public IP
* Private IP
* AMI
* Tags

---

# What Does the State File Store?

Terraform state stores:

* Resource IDs
* ARNs
* Current attributes
* Metadata
* Dependencies
* Resource mappings

Examples:

* EC2 Instance IDs
* S3 Bucket Names
* Resource Tags
* Network Details

---

# Why You Should Never Edit the State File

Manual modifications can:

* Corrupt Terraform state
* Cause resource duplication
* Cause accidental deletions
* Break infrastructure management

Terraform should always manage the state automatically.

---

# Why State Files Should Not Be Committed to Git

State files may contain:

* Infrastructure metadata
* Resource identifiers
* Sensitive information

Recommended `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.backup
.terraform.lock.hcl
```

For production environments, remote backends such as S3 should be used for state storage.

---

# Modifying Infrastructure

Change the EC2 tag:

From:

```hcl
Name = "TerraWeek-Day1"
```

To:

```hcl
Name = "TerraWeek-Modified"
```

Run:

```bash
terraform plan
```

Terraform displays:

```text
~ update in-place
```

Apply the changes:

```bash
terraform apply
```

Verify the updated tag in the AWS Console.

---

# Terraform Plan Symbols

## Create

```text
+
```

Example:

```text
+ aws_instance.web
```

Meaning: Terraform will create a resource.

---

## Update

```text
~
```

Example:

```text
~ tags
```

Meaning: Terraform will modify an existing resource.

---

## Destroy

```text
-
```

Example:

```text
- aws_instance.web
```

Meaning: Terraform will remove a resource.

---

# Destroying Infrastructure

Run:

```bash
terraform destroy
```

Terraform displays resources that will be deleted:

```text
- aws_instance.web
- aws_s3_bucket.mybucket
```

Type:

```text
yes
```

Terraform removes all managed infrastructure.

---

# Verify Resource Deletion

Check:

* AWS S3 Console
* AWS EC2 Console

Both resources should no longer exist.

---

# Terraform Project Structure

```text
terraform-basics/
│
├── main.tf
├── terraform.tfstate
├── terraform.tfstate.backup
├── .terraform/
├── .terraform.lock.hcl
├── .gitignore
└── day-61-terraform-intro.md
```

---

# Screenshots

## Screenshot 1: Terraform Apply Output

Insert screenshot showing:

```bash
terraform apply
```

Successfully creating:

* S3 Bucket
* EC2 Instance

Screenshot Path:

```text
screenshots/terraform-apply.png
```

---

## Screenshot 2: AWS S3 Console

Insert screenshot showing created S3 bucket.

Screenshot Path:

```text
screenshots/s3-bucket.png
```

---

## Screenshot 3: AWS EC2 Console

Insert screenshot showing running EC2 instance.

Screenshot Path:

```text
screenshots/ec2-instance.png
```

---

# Command Summary

| Command              | Purpose                                     |
| -------------------- | ------------------------------------------- |
| terraform init       | Initialize Terraform and download providers |
| terraform validate   | Validate Terraform configuration            |
| terraform fmt        | Format Terraform code                       |
| terraform plan       | Preview infrastructure changes              |
| terraform apply      | Create or update infrastructure             |
| terraform destroy    | Remove infrastructure                       |
| terraform show       | Display current state                       |
| terraform state list | List managed resources                      |
| terraform state show | Show details of a specific resource         |

---

# Key Learnings

* Terraform enables Infrastructure as Code.
* Infrastructure can be created, modified, and destroyed using configuration files.
* Terraform providers allow interaction with cloud platforms such as AWS.
* Terraform state tracks managed resources.
* The state file is critical and should not be manually edited.
* Terraform's workflow consists of init, plan, apply, modify, and destroy.
* Infrastructure becomes reproducible, automated, and version-controlled using Terraform.

---

# Conclusion

Today I completed my first Terraform project by provisioning AWS infrastructure through code. I successfully configured Terraform, created an S3 bucket and EC2 instance, explored Terraform state management, modified infrastructure, and cleaned up resources using Terraform destroy. This exercise demonstrated how Infrastructure as Code simplifies cloud resource management and forms the foundation of modern DevOps practices.

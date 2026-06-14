# Day 64 – Terraform State Management and Remote Backends

## Objective

Today I learned how Terraform state works, how to migrate state from a local file to a remote backend using Amazon S3, how state locking prevents concurrent modifications using DynamoDB, how to import existing infrastructure into Terraform, perform state surgery using state commands, and detect/reconcile infrastructure drift.

---

# Architecture Diagram

## Local State

```text
Developer Machine
│
├── main.tf
├── variables.tf
└── terraform.tfstate
```

### Problems with Local State

* State exists only on one machine
* Difficult for teams to collaborate
* Easy to lose or corrupt
* No locking mechanism
* No version history

---

## Remote State

```text
Developer
    │
    ▼
Terraform CLI
    │
    ▼
S3 Bucket
(terraform.tfstate)
    │
    ▼
Versioning Enabled
    │
    ▼
DynamoDB Table
(State Locking)
```

### Benefits of Remote State

* Shared across teams
* Secure centralized storage
* State versioning
* Disaster recovery
* State locking
* Better collaboration

---

# Task 1 – Inspect Terraform State

## Commands Used

```bash
terraform show
terraform state list
terraform state show aws_instance.web
terraform state show aws_vpc.main
```

---

## Results

### How Many Resources Does Terraform Track?

Example:

```text
4 Resources
```

Resources:

```text
aws_vpc.main
aws_subnet.public
aws_security_group.web
aws_instance.web
```

---

### What Attributes Does Terraform Store for an EC2 Instance?

Terraform stores significantly more information than defined in configuration.

Examples:

* Instance ID
* Public IP
* Private IP
* AMI ID
* ARN
* Availability Zone
* Security Groups
* Tags
* Network Interfaces
* Root Block Device
* Instance State
* Owner Information

---

### Terraform State Serial Number

Located inside:

```text
terraform.tfstate
```

Example:

```json
{
  "serial": 18
}
```

The serial number increases every time Terraform updates the state file and helps detect newer versions of state.

---

# Task 2 – Configure S3 Remote Backend

## Create S3 Bucket

```bash
aws s3api create-bucket \
  --bucket terraweek-state-kiran \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

---

## Enable Bucket Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket terraweek-state-kiran \
  --versioning-configuration Status=Enabled
```

---

## Create DynamoDB Lock Table

```bash
aws dynamodb create-table \
  --table-name terraweek-state-lock \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region ap-south-1
```

---

## Backend Configuration

```hcl
terraform {
  backend "s3" {
    bucket         = "terraweek-state-kiran"
    key            = "dev/terraform.tfstate"
    region         = "ap-south-1"
    dynamodb_table = "terraweek-state-lock"
    encrypt        = true
  }
}
```

---

## State Migration

```bash
terraform init -migrate-state
```

Terraform successfully migrated the local state file into S3.

---

## Verification

```bash
terraform plan
```

Output:

```text
No changes.
```

This confirms state migration was successful.

---

## Screenshot

Add screenshot:

```text
screenshots/s3-state-file.png
```

---

# Task 3 – State Locking Test

## Terminal 1

```bash
terraform apply
```

Wait for approval prompt.

---

## Terminal 2

```bash
terraform plan
```

Terraform returns:

```text
Error acquiring the state lock

ConditionalCheckFailedException

Lock Info:
ID: xxxxxxxx
Operation: OperationTypePlan
```

---

## Why State Locking Matters

Without locking:

* Multiple users can modify state simultaneously
* State corruption may occur
* Infrastructure can become inconsistent

Locking ensures only one Terraform operation can modify state at a time.

---

## Force Unlock Command

```bash
terraform force-unlock <LOCK_ID>
```

Use only when certain no other Terraform operation is running.

---

## Screenshot

Add screenshot:

```text
screenshots/terraform-lock-error.png
```

---

# Task 4 – Import Existing Resource

## Create Bucket Manually

Created manually in AWS Console:

```text
terraweek-import-test-kiran
```

---

## Terraform Configuration

```hcl
resource "aws_s3_bucket" "imported" {
  bucket = "terraweek-import-test-kiran"
}
```

---

## Import Command

```bash
terraform import aws_s3_bucket.imported terraweek-import-test-kiran
```

---

## Verification

```bash
terraform state list
```

Output:

```text
aws_s3_bucket.imported
```

---

## Terraform Plan

```bash
terraform plan
```

Result:

```text
No changes.
```

---

## Difference Between Import and Create

### terraform apply

Creates a new AWS resource.

### terraform import

Adds an existing AWS resource into Terraform state without creating anything.

---

# Task 5 – Terraform State Surgery

## Rename Resource Using state mv

### Before

```text
aws_s3_bucket.imported
```

### Command

```bash
terraform state mv \
aws_s3_bucket.imported \
aws_s3_bucket.logs_bucket
```

### Updated Configuration

```hcl
resource "aws_s3_bucket" "logs_bucket" {
  bucket = "terraweek-import-test-kiran"
}
```

### Verification

```bash
terraform plan
```

Output:

```text
No changes.
```

---

## When to Use state mv

Common scenarios:

* Renaming resources
* Refactoring Terraform modules
* Moving resources between modules
* Reorganizing Terraform code

---

## Remove Resource from State

```bash
terraform state rm aws_s3_bucket.logs_bucket
```

Resource remains in AWS but Terraform stops managing it.

---

## Re-import Resource

```bash
terraform import \
aws_s3_bucket.logs_bucket \
terraweek-import-test-kiran
```

---

## When to Use state rm

Common scenarios:

* Resource moved to another Terraform project
* Resource should no longer be managed by Terraform
* Recovery from state issues

---

# Task 6 – Simulate and Fix State Drift

## Initial State

```bash
terraform apply
```

Everything synchronized.

---

## Manual Change

Changed EC2 tag manually:

### Before

```text
Name = WebServer
```

### After

```text
Name = ManuallyChanged
```

---

## Detect Drift

```bash
terraform plan
```

Terraform detected drift:

```text
~ tags = {
    Name = "ManuallyChanged"
  }

->

    Name = "WebServer"
```

---

## Reconcile Drift

### Option A (Selected)

```bash
terraform apply
```

Terraform restored infrastructure to match code.

---

## Verification

```bash
terraform plan
```

Output:

```text
No changes.
```

---

## How Teams Prevent Drift

Best practices:

* Restrict direct console access
* Use GitOps workflows
* Use CI/CD pipelines
* Require pull request approvals
* Run periodic drift detection
* Monitor Terraform plans regularly

---

# Important Terraform State Commands

| Command                       | Purpose                               |
| ----------------------------- | ------------------------------------- |
| terraform show                | Display state                         |
| terraform state list          | List tracked resources                |
| terraform state show          | View resource attributes              |
| terraform import              | Import existing resource              |
| terraform state mv            | Rename resource in state              |
| terraform state rm            | Remove resource from state            |
| terraform force-unlock        | Remove stale lock                     |
| terraform refresh             | Refresh state from infrastructure     |
| terraform apply -refresh-only | Update state only                     |
| terraform init -migrate-state | Migrate local state to remote backend |

---

# Key Learnings

* Terraform state is the source of truth for infrastructure.
* Remote state is essential for team collaboration.
* S3 provides centralized and versioned storage.
* DynamoDB prevents concurrent state modifications.
* Existing resources can be imported into Terraform.
* State surgery commands allow safe refactoring.
* Drift occurs when infrastructure changes outside Terraform.
* Infrastructure should be managed through Terraform and CI/CD pipelines to avoid drift.

---

# Conclusion

Day 64 focused on one of the most important Terraform topics: state management. I migrated state from a local backend to Amazon S3, enabled state locking with DynamoDB, imported existing AWS resources, performed state surgery using Terraform state commands, and simulated infrastructure drift. Understanding Terraform state is critical for safely managing infrastructure in production environments.

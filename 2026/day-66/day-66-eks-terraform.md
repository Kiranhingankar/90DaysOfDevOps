# Day 66 - Provision an EKS Cluster with Terraform Modules

## Overview

Today I provisioned a complete Amazon EKS (Elastic Kubernetes Service) cluster using Terraform Registry Modules. Instead of manually creating AWS resources through the console, the entire infrastructure was defined as code and deployed with a single Terraform command.

This project demonstrates real-world Infrastructure as Code (IaC) practices used by DevOps and Platform Engineering teams.

---

# Architecture

```text
Terraform
    │
    ▼
┌─────────────┐
│ AWS VPC     │
│ Public &    │
│ Private     │
│ Subnets     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Amazon EKS  │
│ Cluster     │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Node Group  │
│ 2 x t3.medium
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ Nginx App   │
│ 3 Replicas  │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ LoadBalancer│
└──────┬──────┘
       │
       ▼
    Internet
```

---

# Project Structure

```text
terraform-eks/
│
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── vpc.tf
├── eks.tf
├── outputs.tf
│
└── k8s/
    └── nginx-deployment.yaml
```

---

# Prerequisites

* AWS Account
* Terraform
* AWS CLI
* kubectl
* IAM User with EKS, EC2, VPC and IAM permissions

Verification Commands:

```bash
terraform version
aws --version
kubectl version --client
aws sts get-caller-identity
```

---

# providers.tf

```hcl
terraform {
  required_version = ">= 1.7"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }

    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.30"
    }
  }
}

provider "aws" {
  region = var.region
}
```

---

# variables.tf

```hcl
variable "region" {
  type = string
}

variable "cluster_name" {
  type    = string
  default = "terraweek-eks"
}

variable "cluster_version" {
  type    = string
  default = "1.31"
}

variable "node_instance_type" {
  type    = string
  default = "t3.medium"
}

variable "node_desired_count" {
  type    = number
  default = 2
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}
```

---

# terraform.tfvars

```hcl
region = "ap-south-1"
```

---

# VPC Configuration

## vpc.tf

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "terraweek-vpc"

  cidr = var.vpc_cidr

  azs = [
    "${var.region}a",
    "${var.region}b"
  ]

  public_subnets = [
    "10.0.1.0/24",
    "10.0.2.0/24"
  ]

  private_subnets = [
    "10.0.11.0/24",
    "10.0.12.0/24"
  ]

  enable_nat_gateway = true
  single_nat_gateway = true

  enable_dns_hostnames = true

  public_subnet_tags = {
    "kubernetes.io/role/elb" = 1
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = 1
  }
}
```

---

# Why EKS Needs Public and Private Subnets

## Public Subnets

Used for:

* Internet-facing Load Balancers
* NAT Gateway
* Public AWS services

## Private Subnets

Used for:

* Worker Nodes
* Application Pods
* Internal workloads

This improves security because worker nodes are not directly exposed to the internet.

---

# Why Subnet Tags Are Required

Public Subnets:

```hcl
"kubernetes.io/role/elb" = 1
```

Allows AWS to place public load balancers in these subnets.

Private Subnets:

```hcl
"kubernetes.io/role/internal-elb" = 1
```

Allows AWS to place internal load balancers in private subnets.

Without these tags, Kubernetes LoadBalancer services may fail.

---

# EKS Configuration

## eks.tf

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = var.cluster_name
  cluster_version = var.cluster_version

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access = true

  eks_managed_node_groups = {
    terraweek_nodes = {

      ami_type = "AL2_x86_64"

      instance_types = [
        var.node_instance_type
      ]

      min_size     = 1
      max_size     = 3
      desired_size = var.node_desired_count
    }
  }

  tags = {
    Environment = "dev"
    Project     = "TerraWeek"
    ManagedBy   = "Terraform"
  }
}
```

---

# Outputs

## outputs.tf

```hcl
output "cluster_name" {
  value = module.eks.cluster_name
}

output "cluster_endpoint" {
  value = module.eks.cluster_endpoint
}

output "cluster_region" {
  value = var.region
}
```

---

# Terraform Initialization

```bash
terraform init
```

Terraform downloaded:

* AWS Provider
* Kubernetes Provider
* VPC Module
* EKS Module

---

# Terraform Plan

```bash
terraform plan
```

Resources identified:

* VPC
* Public Subnets
* Private Subnets
* Route Tables
* NAT Gateway
* Internet Gateway
* EKS Cluster
* IAM Roles
* Security Groups
* Managed Node Group

Total Resources Created:

> Replace with your actual count from terraform apply output.

Example:

```text
Plan: 37 to add, 0 to change, 0 to destroy.
```

---

# Terraform Apply

```bash
terraform apply
```

Deployment time:

Approximately 10-15 minutes.

## Screenshot

Insert screenshot:

```text
screenshots/terraform-apply.png
```

---

# Configure kubectl

```bash
aws eks update-kubeconfig \
  --name terraweek-eks \
  --region ap-south-1
```

---

# Verify Cluster

## Nodes

```bash
kubectl get nodes
```

Expected:

```text
2 Ready Nodes
```

### Screenshot

Insert screenshot:

```text
screenshots/kubectl-get-nodes.png
```

---

# Verify System Pods

```bash
kubectl get pods -A
```

Expected:

* coredns
* kube-proxy
* aws-node

All running successfully.

---

# Deploy Nginx Application

## nginx-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-terraweek
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80

---
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
  - port: 80
    targetPort: 80
```

---

# Deploy Application

```bash
kubectl apply -f k8s/nginx-deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
```

---

# Nginx Verification

Wait for external Load Balancer:

```bash
kubectl get svc nginx-service -w
```

Access:

```text
http://<load-balancer-url>
```

Expected Output:

```text
Welcome to nginx!
```

### Screenshot

Insert screenshot:

```text
screenshots/nginx-running.png
```

---

# Cleanup Process

## Delete Kubernetes Resources

```bash
kubectl delete -f k8s/nginx-deployment.yaml
```

Wait until Load Balancer is removed.

---

## Destroy Infrastructure

```bash
terraform destroy
```

Terraform removed:

* Nginx Infrastructure
* Node Groups
* EKS Cluster
* IAM Roles
* Security Groups
* NAT Gateway
* Subnets
* VPC

Destroy time:

Approximately 10-15 minutes.

---

# Verification After Destroy

Verified:

✅ No EKS Clusters

✅ No Worker Nodes

✅ No NAT Gateways

✅ No Elastic IPs

✅ No Load Balancers

✅ No VPC Resources

AWS account successfully cleaned up.

---

# Key Learnings

* Terraform Registry Modules significantly simplify EKS deployment.
* EKS requires both public and private subnets for secure networking.
* Subnet tagging is mandatory for Kubernetes LoadBalancer services.
* Managed Node Groups simplify worker node management.
* Infrastructure as Code provides repeatable and reliable deployments.
* Always delete Kubernetes LoadBalancer services before running Terraform destroy.
* Cloud resources should always be cleaned up to avoid unnecessary costs.

---

# Reflection: EKS vs Kind/Minikube

| Feature               | Kind/Minikube | Amazon EKS |
| --------------------- | ------------- | ---------- |
| Local Development     | Yes           | No         |
| Production Ready      | No            | Yes        |
| IAM Integration       | No            | Yes        |
| Managed Control Plane | No            | Yes        |
| Real Load Balancers   | No            | Yes        |
| High Availability     | No            | Yes        |
| Cloud Native          | Limited       | Full       |

Kind and Minikube are excellent learning tools, but EKS provides a production-grade Kubernetes platform with AWS-managed control plane, scalability, security, and integration with cloud services.

This exercise provided hands-on experience with how modern DevOps teams provision and manage Kubernetes infrastructure in production environments using Infrastructure as Code.

---

# Conclusion

Successfully provisioned a complete AWS EKS cluster using Terraform modules, deployed an Nginx workload, exposed it through an AWS Load Balancer, verified cluster functionality, and destroyed all resources cleanly.

A practical demonstration of Infrastructure as Code, Kubernetes orchestration, AWS networking, and cloud resource lifecycle management.

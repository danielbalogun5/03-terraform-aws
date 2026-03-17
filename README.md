# Project 3 — Terraform AWS Infrastructure

Infrastructure as Code (IaC) using Terraform to provision a production-ready AWS environment with a custom VPC, RDS PostgreSQL database, and ECS Fargate cluster — all managed through remote state stored in S3 and DynamoDB.

## Architecture

```
                        AWS Account
┌───────────────────────────────────────────────────────────────┐
│                                                               │
│   S3 Bucket (terraform state)  +  DynamoDB (state lock)      │
│                                                               │
│  ┌─────────────────── VPC (10.0.0.0/16) ──────────────────┐  │
│  │                                                         │  │
│  │  Public Subnets (AZ-a, AZ-b)                           │  │
│  │  ┌──────────────────────────────────────────────┐      │  │
│  │  │  Internet Gateway  ──►  ECS Fargate Service  │      │  │
│  │  └──────────────────────────────────────────────┘      │  │
│  │                                                         │  │
│  │  Private Subnets (AZ-a, AZ-b)                          │  │
│  │  ┌──────────────────────────────────────────────┐      │  │
│  │  │  RDS PostgreSQL (db.t3.micro)                │      │  │
│  │  └──────────────────────────────────────────────┘      │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Stack

| Service | Purpose |
|---------|---------|
| S3 + DynamoDB | Remote state backend + state locking |
| VPC | Isolated network with public/private subnets across 2 AZs |
| RDS PostgreSQL 15 | Managed database in private subnet |
| ECS Fargate | Serverless container execution |
| IAM | Least-privilege roles for ECS task execution |
| Terraform Workspaces | Separate dev and prod environments |

## Project Structure

```
03-terraform-aws/
├── backend.tf          # S3 remote state configuration
├── main.tf             # Root module — calls vpc, rds, ecs modules
├── variables.tf        # Input variable declarations
├── outputs.tf          # VPC ID, RDS endpoint, ECS cluster name
├── modules/
│   ├── vpc/            # VPC, subnets, IGW, route tables
│   ├── rds/            # RDS instance, subnet group, security group
│   └── ecs/            # Fargate cluster, task definition, service
└── environments/
    ├── dev.tfvars      # Dev environment values
    └── prod.tfvars     # Prod environment values
```

## Why Remote State?

Local state (`terraform.tfstate`) is dangerous:
- Lost if your laptop breaks
- Causes conflicts when two people run `apply` simultaneously
- Not visible to CI/CD pipelines

**Remote state in S3** solves all three:
- S3 stores the state file durably with versioning
- DynamoDB lock table prevents concurrent `apply` runs
- Any machine (or GitHub Actions) can run Terraform safely

## Setup

### Prerequisites
- AWS CLI configured (`aws configure`)
- Terraform >= 1.5 installed
- An S3 bucket and DynamoDB table already created for state

### 1. Create the state backend resources (one-time)
```bash
aws s3api create-bucket --bucket your-tfstate-bucket --region us-east-1
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

### 2. Update backend.tf with your bucket name
```hcl
terraform {
  backend "s3" {
    bucket         = "your-tfstate-bucket"
    key            = "devops-portfolio/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### 3. Initialize
```bash
terraform init
```

### 4. Select or create a workspace
```bash
terraform workspace new dev
# or
terraform workspace select dev
```

### 5. Plan and apply
```bash
terraform plan -var-file=environments/dev.tfvars
terraform apply -var-file=environments/dev.tfvars
```

### 6. View outputs
```bash
terraform output
# vpc_id, rds_endpoint, ecs_cluster_name
```

### 7. Destroy when done (avoid ongoing costs)
```bash
terraform destroy -var-file=environments/dev.tfvars
```

## Key Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `aws_region` | Target AWS region | `us-east-1` |
| `environment` | Environment name | `dev` / `prod` |
| `db_username` | RDS master username | `dbadmin` |
| `db_password` | RDS master password | (use secrets manager) |
| `container_image` | ECS Docker image | `danbalogun/app:latest` |

## What This Demonstrates

- **Infrastructure as Code** — cloud resources defined in version-controlled code
- **Remote state management** — team-safe state storage with S3 + DynamoDB
- **Terraform modules** — reusable, composable infrastructure components
- **Workspaces** — dev and prod from the same codebase, different state files
- **Network segmentation** — public subnets for compute, private subnets for databases
- **ECS Fargate** — serverless containers with no EC2 instances to manage
- **Least-privilege IAM** — each component only has the permissions it needs
- **Multi-AZ design** — subnets in two availability zones for high availability

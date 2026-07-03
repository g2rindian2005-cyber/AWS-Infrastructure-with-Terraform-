# AWS Infrastructure with Terraform

Provisions a production-style, highly available AWS environment:

- **VPC** with DNS support enabled
- **2 Public Subnets** (across 2 AZs) — for the ALB / NAT Gateway
- **2 Private Subnets** (across 2 AZs) — for EC2 app instances and RDS
- **Internet Gateway** — internet access for public subnets
- **NAT Gateway** — outbound internet access for private subnets
- **Application Load Balancer (ALB)** — routes HTTP traffic to app instances
- **Launch Template + Auto Scaling Group** — EC2 app servers (Amazon Linux 2023), CPU-based target tracking scaling policy
- **RDS (MySQL)** — in private subnets, only reachable from app instances

## File layout

```
provider.tf              # AWS provider, terraform version, AMI lookup
variables.tf              # All input variables
vpc.tf                     # VPC + Internet Gateway
subnets.tf                # Public + private subnets
nat.tf                      # NAT Gateway + EIP
routes.tf                  # Route tables + associations
security_groups.tf     # SGs for ALB, EC2, RDS
alb.tf                       # Load balancer, target group, listener
asg.tf                       # Launch template + Auto Scaling Group + scaling policy
rds.tf                       # RDS instance + subnet group
outputs.tf                # Useful outputs (ALB DNS, RDS endpoint, etc.)
terraform.tfvars.example
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.5.0
- AWS credentials configured (`aws configure`, environment variables, or an IAM role)
- An AWS account with permission to create VPC/EC2/RDS/ELB/IAM resources

## Usage

1. Copy the example variables file and edit it:
   ```bash
   cp terraform.tfvars.example terraform.tfvars
   ```
   At minimum, set a strong `db_password`. Do not commit `terraform.tfvars` (it's already gitignored).

2. Initialize Terraform:
   ```bash
   terraform init
   ```

3. Review the plan:
   ```bash
   terraform plan
   ```

4. Apply:
   ```bash
   terraform apply
   ```

5. Once applied, get the ALB URL:
   ```bash
   terraform output alb_dns_name
   ```
   Open `http://<alb_dns_name>` in your browser — it will route to the EC2 instances via the Auto Scaling Group.

6. To tear everything down:
   ```bash
   terraform destroy
   ```

## Notes & recommended hardening for production

- **Secrets**: `db_password` is marked sensitive but is still stored in state. Consider AWS Secrets Manager or SSM Parameter Store + `data` source instead of a plain variable.
- **NAT Gateway**: this template uses a single NAT Gateway (cost-optimized). For true multi-AZ resilience, create one NAT Gateway per public subnet and route each private subnet to its own AZ's NAT Gateway.
- **HTTPS**: the ALB listener here is HTTP only. Add an `aws_lb_listener` on port 443 with an ACM certificate, and redirect port 80 → 443.
- **SSH access**: `ssh_allowed_cidr` defaults to `0.0.0.0/0` for convenience — restrict this to your office/VPN CIDR, or remove direct SSH entirely and use AWS Systems Manager Session Manager instead.
- **State**: for team use, enable the S3 backend block (commented out in `provider.tf`) with state locking via DynamoDB.
- **RDS**: `skip_final_snapshot = true` and `deletion_protection = false` are set for easy teardown in dev/test. Flip both for production.

## Estimated cost

This is a non-trivial environment (ALB + NAT Gateway + RDS + 2+ EC2 instances all incur hourly charges). Run `terraform destroy` when you're done testing to avoid ongoing charges.

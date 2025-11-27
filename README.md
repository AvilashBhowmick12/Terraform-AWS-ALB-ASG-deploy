# Terraform-AWS-ALB-ASG-deploy
Deploy a scale-able, highly available web application on AWS using Terraform. this Project provisions an Application Load Balancer (ALB) and an Auto Scaling Group (ASG) of EC2 instances, each serving a randomly selected HTML page from a GitHub repository. Includes Dynamic AMI lookup, Instance refresh and proper Tagging

---
## Overview

This project uses Terraform to deploy an Application Load Balancer (ALB) and an Auto Scaling Group (ASG) of EC2 instances on AWS. Each EC2 instance serves a randomly selected HTML file from a specified GitHub repository. The setup includes dynamic AMI lookup, rolling instance refresh, and proper instance tagging for easy management.

---

## Prerequisites

- **AWS Account** with access to region `us-west-1`
- **Default VPC**: `vpc-0d2627eac5e0e37f9` (CIDR: `172.31.0.0/16`)
- **Availability Zone**: `us-west-1a`
- **Key Pair**: `avilashkp` (must exist in AWS)
- **Security Group**: `launch-wizard-18` (allows HTTP 80 and SSH 22)
- **Terraform**: v1.14.0 or later
- **Provider**: hashicorp/aws v6.23.0
- **GitHub Repo**: [AvilashBhowmick12/Terraform-ALB-ASG-AWS](https://github.com/AvilashBhowmick12/Terraform

- **Dynamic AMI Lookup**: Always uses the latest Amazon Linux 2 AMI.
- **Launch Template**: Modern, recommended way to launch EC2s in ASG.
- **Random HTML Selection**: Each instance serves a different HTML file.
- **Instance Refresh**: Rolling updates when the Launch Template changes.
- **Tagging**: All EC2 instances tagged as `from-terra` for easy identification.
- **ALB**: Distributes traffic across all healthy EC2 instances.

---

## Deployment Steps

1. **Clone this repository** and navigate to the project directory.

2. **Create and edit Terraform files**:
    - `main.tf`
    - `variables.tf`
    - `outputs.tf`

3. **Initialize Terraform**:
    ```bash
    terraform init
    ```

4. **Format and validate**:
    ```bash
    terraform fmt -recursive
    terraform validate
    ```

5. **Plan and apply**:
    ```bash
    terraform plan
    terraform apply -auto-approve
    ```

6. **Get the ALB DNS name**:
    ```bash
    terraform output alb_dns_name
    ```
    Open the DNS name in your browser. Refresh to see different HTML pages from different instances.

7. **Destroy resources when done**:
    ```bash
    terraform destroy
    ```

---

## Challenges Faced & Solutions

- **Validation error in aws_autoscaling_attachment** 
  *Fix:* Changed `alb_target_group_arn` to `lb_target_group_arn`.

- **AWS deprecated Launch Configurations** 
  *Fix:* Migrated to `aws_launch_template`.

- **Key Pair issues** 
  *Fix:* Verified and used the correct key pair (`avilashkp`).

- **Hardcoded AMI mismatch** 
  *Fix:* Used dynamic AMI lookup with `data "aws_ami"`.

- **Random HTML requirement** 
  *Fix:* Modified `user_data` to clone the repo and randomly select an HTML file.

- **Instance naming with count** 
  *Fix:* Removed `count` from ASG and used a static tag (`Name = from-terra`).

---

## File Structure

- `main.tf` — Resources: Launch Template, ASG, ALB, Instance Refresh, Tagging
- `variables.tf` — Input variables
- `outputs.tf` — ALB DNS output

---

## License

This project is licensed under the MIT License.

---

## Author

Avilash Bhowmick

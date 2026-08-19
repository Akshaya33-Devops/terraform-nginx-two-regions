# Terraform Nginx Deployment in Two AWS Regions

This project deploys one Amazon Linux EC2 instance running Nginx in each of these AWS regions:

| Region | Server |
| --- | --- |
| `ap-south-1` (Mumbai) | `nginx-mumbai` |
| `us-east-1` (Northern Virginia) | `nginx-virginia` |

Terraform creates separate VPCs, public subnets, internet gateways, route tables, and security groups. HTTP traffic on port 80 is publicly accessible; no SSH access is configured.

## Prerequisites

- Terraform 1.5 or later
- AWS CLI installed and authenticated
- An AWS account with permission to create EC2 and VPC resources in both regions

Verify the tools and AWS login:

```powershell
terraform --version
aws sts get-caller-identity
```

## Deploy

From this project directory, initialize and review the configuration:

```powershell
terraform init
terraform fmt
terraform validate
terraform plan -out=tfplan
```

Create the resources only after reviewing the plan:

```powershell
terraform apply tfplan
```

## Verify Nginx

Show the two public URLs:

```powershell
terraform output
```

Test each server:

```powershell
Invoke-WebRequest -Uri (terraform output -raw mumbai_nginx_url) -UseBasicParsing | Select-Object -ExpandProperty Content
Invoke-WebRequest -Uri (terraform output -raw virginia_nginx_url) -UseBasicParsing | Select-Object -ExpandProperty Content
```

Expected pages:

- `Nginx server: Mumbai (ap-south-1)`
- `Nginx server: Northern Virginia (us-east-1)`

The Nginx installation can take about a minute after Terraform finishes. If a request initially fails, wait briefly and retry.

## Destroy resources

AWS resources can incur charges while they exist. Remove everything when you are finished:

```powershell
terraform destroy
```

Review the destruction plan and type `yes` only when you are ready to delete the deployed infrastructure.

## Files

| File | Purpose |
| --- | --- |
| `main.tf` | Terraform and AWS provider configuration |
| `network-mumbai.tf` | Mumbai VPC and networking |
| `ec2-mumbai.tf` | Mumbai Nginx EC2 instance and URL output |
| `network-virginia.tf` | Northern Virginia VPC and networking |
| `ec2-virginia.tf` | Northern Virginia Nginx EC2 instance and URL output |

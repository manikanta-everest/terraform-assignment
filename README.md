AWS Infrastructure using Terraform

This project uses Terraform for basic AWS infrastructure configuration.
The configuration creates a VPC, public subnet, internet gateway, route table, security group, and an EC2 instance.

The EC2 instance is deployed inside the public subnet and allows SSH and HTTP access.

Prerequisites

User must have AWS account 

Install Terraform from:
https://developer.hashicorp.com/terraform/downloads

Configure AWS credentials:

1. aws configure

Resources Created
1. VPC
2. Public Subnet
3. Internet Gateway
4. Route Table
5. Security Group
6. EC2 Instance

Run these Terraform Commands
1. Initialize Terraform
terraform init

2. Validate Configuration
terraform validate

3. Preview Infrastructure
terraform plan

4. Deploy Infrastructure
terraform apply

Type yes when prompted.

Terraform will create all AWS resources.

5. Get EC2 Public IP

After deployment, Terraform will output:

public_ip = <EC2_PUBLIC_IP>

You can use this IP to connect to the instance.

6. Destroy Infrastructure

To delete all created resources:

terraform destroy

7. Output

Terraform outputs the public IP address of the EC2 instance:

output "public_ip"


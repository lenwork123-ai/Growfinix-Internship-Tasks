# Task 4: Virtual Machines & Basic Networking (VPC)

## What I built
A custom VPC in ap-south-1 with a public subnet, and a Linux EC2 instance (t2.micro) inside it. A security group allows HTTP and HTTPS from anywhere and SSH only from my own IP.

## Steps
1. Created VPC "growfinix-vpc" (10.0.0.0/16) with one public subnet.
2. Created security group "growfinix-web-sg" with HTTP, HTTPS, and SSH (My IP) inbound rules.
3. Launched an Amazon Linux 2023 EC2 instance in the public subnet with auto-assigned public IP.
4. Checked the instance was running and reachable.
5. Terminated the instance and deleted the VPC to avoid charges.

## Screenshots
- task4-vpc.png: VPC and public subnet
- task4-security-group.png: Security group inbound rules
- task4-ec2-running.png: Running EC2 instance

## Tools
AWS VPC, Amazon EC2, Security Groups
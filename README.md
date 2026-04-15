AWS High-Availability Architecture Deployment
Project Overview
This project demonstrates the manual implementation of a production-grade, fault-tolerant infrastructure on Amazon Web Services (AWS). The goal was to build a secure environment capable of handling traffic spikes while isolating application servers from public internet exposure.

Infrastructure Specifications
Region: us-east-1 (N. Virginia)

Virtual Private Cloud (VPC): Custom 10.0.0.0/16 network.

Subnet Strategy: 2 Public subnets for entry-level resources and 2 Private subnets for application security across two Availability Zones.

Compute: t3.micro instances running Ubuntu 22.04 LTS.

Security: Bastion Host (Jump Server) architecture to manage private instances via SSH.

Traffic Management: Application Load Balancer (ALB) for request distribution.

Scaling: Auto Scaling Group (ASG) maintaining a minimum of 2 healthy instances.

Technical Documentation and Proof of Work
1. Network Topology and Subnet Isolation
Documentation of the VPC configuration showing the CIDR blocks and the separation of public and private layers to reduce the attack surface.

2. Auto Scaling and Fault Tolerance
Verification of the Auto Scaling Group maintaining the desired capacity of two instances. This ensures the system can recover automatically if an instance fails.

3. Load Balancer Integration
Successful routing of external traffic through the ALB to the private instances. The screenshot below shows access via the ALB DNS name.

Implementation Challenges
Windows OpenSSH Configuration: Resolved permission issues for the .pem private key on Windows 11 by modifying NTFS inheritance and restricted access via icacls to satisfy SSH security requirements.

Internal Routing: Configured Target Groups and Health Checks on Port 8000 to ensure the Load Balancer only forwarded traffic to instances with active application services.

Secure Management: Utilized the Bastion Host as a proxy to securely deploy files and manage servers located within private subnets.

Technical Skills Demonstrated
Cloud Infrastructure: VPC, EC2, ALB, ASG, IAM, Security Groups.

System Administration: Linux/Ubuntu Server, Bash, OpenSSH.

Networking: Subnetting, Route Tables, Internet Gateways.

Tools: Git, VS Code, Windows PowerShell.

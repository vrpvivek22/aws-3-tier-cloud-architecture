# AWS 3 Tier Cloud Infrastructure

This project implements a highly available and secure 3-tier architecture on AWS using VPC network segmentation, NAT Gateway for controlled outbound access, and Application Load Balancer for traffic distribution.

The architecture isolates application and database tiers in private subnets while allowing secure outbound internet access through a NAT Gateway.

---

## ⚙️ Technology Stack

- Node.js – Application runtime

- Nginx – Reverse proxy server

- PM2 – Node.js process manager

- Amazon EC2 – Compute layer

- Amazon RDS (MySQL) – Database layer

- Amazon VPC – Network isolation

- Application Load Balancer – Traffic distribution

- NAT Gateway – Controlled outbound internet access

---

## 🏗 Architecture Components

- Custom VPC with defined CIDR block

- 2 Public Subnets (for ALB & NAT Gateway)

- 2 Private Subnets (for Application Tier)

- RDS (MySQL) in Private Subnet

- Application Load Balancer (ALB)

- Auto Scaling Group (ASG)

- NAT Gateway for outbound traffic from private subnets

- Internet Gateway (IGW)

- IAM Roles for EC2 instances

<p align="center">
  <img src="architecture/aws-3-tier-arch.png" width="700"/>
</p>

---

## 🌐 Network Design

### Public Subnets

- Host Application Load Balancer

- Host NAT Gateway

- Route: `0.0.0.0/0 → Internet Gateway`

### Private Subnets

- Host EC2 instances (Application tier)

- Host RDS database

- Route: `0.0.0.0/0 → NAT Gateway`

This ensures:

- No direct internet access to EC2 or RDS

- Secure outbound internet access via NAT Gateway

---

## 🔄 Traffic Flow

1. User sends HTTP request to Application Load Balancer.

2. ALB forwards traffic to EC2 instances in private subnets.

3. Nginx receives the request and acts as a reverse proxy.

4. Nginx forwards the request to the Node.js application running internally.

5. PM2 ensures the Node.js application automatically restarts on failure or instance reboot.

6. Node.js communicates with the RDS database.

---

## 🛠 Deployment Steps

### 1️⃣ Create VPC

- Define IPv4 CIDR block

- Enable DNS hostnames

### 2️⃣ Create Subnets

- 2 Public subnets (different AZs)

- 2 Private subnets (different AZs)

### 3️⃣ Attach Internet Gateway

- Attach IGW to VPC

- Update public route table

### 4️⃣ Create NAT Gateway

- Allocate Elastic IP

- Create NAT Gateway in Public Subnet

- Update private subnet route tables to route internet traffic via NAT

### 5️⃣ Configure Route Tables

- Public Subnet → Internet Gateway

- Private Subnet → NAT Gateway

### 6️⃣ Configure Security Groups

- ALB: Allow HTTP (80) from internet

- EC2: Allow traffic only from ALB Security Group

- RDS: Allow traffic only from EC2 Security Group

### 7️⃣ Launch EC2 via Launch Template

- Create a Launch Template using Amazon Linux AMI

- Attach an IAM Role to the instance

- Install Node.js runtime and required dependencies

- Install and configure Nginx as a reverse proxy

- Deploy the Node.js application code

- Install PM2 and start the application using PM2

- Configure PM2 startup to ensure automatic restart on reboot

### 8️⃣ Create Target Group

- Register EC2 instances

### 9️⃣ Create Application Load Balancer

- Attach to Public Subnets

- Configure listener on port 80

- Forward to target group

### 🔟 Create Auto Scaling Group

- Min: 2 instances

- Desired: 2 instances

- Attach to Target Group

### 1️⃣1️⃣ Create RDS Instance

- MySQL engine

- Deploy in Private Subnet

- Disable public access

---

## 🔐 Security Implementation

- Database isolated in private subnet

- No direct SSH access from internet (use SSM if implemented)

- IAM roles used instead of storing credentials

- Principle of least privilege applied to security groups

- Private subnet outbound traffic controlled via NAT Gateway

- Security groups configured using least-privilege access between tiers

---

## 📈 Future Enhancements

- Enable Multi-AZ for RDS

- Implement Infrastructure as Code (Terraform)

- Add CloudWatch Alarms & Monitoring

- Implement CI/CD pipeline

- Add AWS WAF in front of ALB

# AWS 3 Tier Cloud Infrastructure

This project implements a highly available 3-tier architecture on AWS to deploy a full stack application (React + Node.js + MySQL).

The architecture separates presentation, application, and database layers using VPC network segmentation, Application Load Balancer (ALB), Auto Scaling, and NAT Gateway for controlled outbound internet access.

The Web Tier is deployed in public subnets, while the Application and Database tiers are isolated in private subnets

---

## ⚙️ Technology Stack

- React – Frontend (Production build served via Nginx)

- Node.js – Backend application runtime

- Nginx – Static file server & reverse proxy

- PM2 – Node.js process manager

- Amazon EC2 – Compute layer

- Amazon RDS (MySQL) – Database layer

- Amazon VPC – Network isolation

- Application Load Balancer (ALB) – Layer 7 HTTP traffic distribution

- Auto Scaling Group (ASG) – High availability

- NAT Gateway – Secure outbound internet access

---

## 🏗 Architecture Components

- Custom VPC with defined CIDR block

- 2 Public Subnets (Web Tier, ALB, NAT Gateway)

- 2 Private Subnets (Application Tier & RDS)

- Public Application Load Balancer

- Web Tier EC2 instances (Nginx + React build)

- Internal Application Layer (Node.js via reverse proxy)

- Amazon RDS (MySQL) in private subnet

- Auto Scaling Group across multiple AZs

- Internet Gateway (IGW)

- NAT Gateway for outbound internet access from private subnets

- IAM Roles attached to EC2 instances

<p align="center">
  <img src="architecture/aws-3-tier-arch.png" width="700"/>
</p>

---

## 🌐 Network Design

### Public Subnets

- Host Application Load Balancer

- Host Web Tier EC2 instances

- Host NAT Gateway

- Route: `0.0.0.0/0 → Internet Gateway`

### Private Subnets

- Host EC2 instances (Application tier)

- Host RDS database

- Route: `0.0.0.0/0 → NAT Gateway`

This ensures:

- Application and Database tiers have no direct internet access

- Outbound internet traffic from private subnets is routed securely via NAT Gateway

- Database remains isolated from public access

---

## 🔄 Traffic Flow

1. User sends HTTP request to the Public Application Load Balancer.

2. ALB distributes traffic across Web Tier EC2 instances in public subnets.

3. Nginx serves the React production build (static files).

4. API requests are reverse proxied to the internal Node.js application.

5. PM2 manages the Node.js process and ensures automatic restart on failure or reboot.

6. The Node.js application communicates with Amazon RDS (MySQL) in private subnets.

---

## 🛠 Deployment Overview

### 1️⃣ VPC & Networking

- Create custom VPC with CIDR block

- Enable DNS resolution & hostnames

- Create 2 Public and 2 Private subnets across different Availability Zones

- Attach Internet Gateway

- Create NAT Gateway with Elastic IP

- Configure route tables:
  - Public Subnet → Internet Gateway

  - Private Subnet → NAT Gateway

### 2️⃣ Web Tier Setup (Public Subnet)

- Launch EC2 using Launch Template

- Install Node.js and dependencies

- Install and configure Nginx to:
  - Serve React static build files

  - Reverse proxy API requests

- Install PM2 and configure startup script

### 3️⃣ Application & Database Tier

- Launch Application Tier EC2 in Private Subnets

- Deploy Node.js backend

- Create Amazon RDS (MySQL) instance in Private Subnet

- Disable public access for RDS

### 4️⃣ Load Balancing & Scaling

- Create Target Group

- Create Application Load Balancer in Public Subnets

- Configure HTTP listener (Port 80)

- Attach ALB to Target Group

- Create Auto Scaling Group:
  - Minimum: 2 instances

  - Desired: 2 instances

  - Multi-AZ deployment

---

## 🔐 Security Implementation

- Database deployed in private subnet with public access disabled

- Application tier isolated from direct internet exposure

- Security Groups configured with least privilege access:
  - ALB → Web Tier

  - Web Tier → App Tier

  - App Tier → RDS

- IAM Roles used instead of hardcoded credentials

- Private subnet outbound traffic controlled via NAT Gateway

- No direct SSH exposure from internet (SSM recommended for access)

---

## 📈 Future Enhancements

- Enable HTTPS using ACM certificate

- Implement Infrastructure as Code (Terraform)

- Enable RDS Multi-AZ deployment

- Add CloudWatch monitoring & alarms

- Implement CI/CD pipeline (GitHub Actions)

- Add AWS WAF in front of ALB

- Move Web Tier to private subnets for enhanced security

# AWS Application Load Balancer with Two EC2 Web Servers and HTTPS

## Project Overview
This project demonstrates how to deploy two Ubuntu web servers inside a custom VPC and expose them through an Application Load Balancer.  
HTTPS is enabled using AWS Certificate Manager (ACM).

To verify load balancing, each EC2 instance serves a different index page.

Server 1 → "Server 1"  
Server 2 → "Server 2"

This confirms that traffic is distributed across both servers.

---

## Architecture

User
 |
HTTPS (443)
 |
Application Load Balancer
 |
Target Group
 |        |
EC2-1   EC2-2
(Server1) (Server2)

Both instances are inside a VPC with two subnets.

---

## AWS Services Used

- VPC
- Subnets
- EC2 (Ubuntu)
- Security Groups
- Application Load Balancer
- Target Group
- Route53 (Domain DNS)
- AWS Certificate Manager (ACM)

---

## Steps Performed

### 1 Create VPC
A custom VPC was created to host the infrastructure.

### 2 Create Two Subnets
Two subnets were created inside the VPC.

Subnet A → EC2 Server 1  
Subnet B → EC2 Server 2

### 3 Launch EC2 Instances
Two Ubuntu EC2 instances were launched.

Apache web server was installed on both instances.

### 4 Configure Web Servers
The default Apache page was modified to identify each server.

Server 1 index page:
Server 1

Server 2 index page:
Server 2

This allows verification that traffic is coming from different servers.

### 5 Create Target Group
A target group was created and both EC2 instances were registered.

### 6 Create Application Load Balancer
An Application Load Balancer was created and connected to the target group.

The website became accessible using the Load Balancer DNS.

### 7 Configure Domain
A domain was configured in Route53 and mapped to the ALB.

### 8 Enable HTTPS
An SSL certificate was created using AWS Certificate Manager.

DNS validation was completed using a CNAME record in Route53.

After validation, an HTTPS listener (443) was added to the Load Balancer.

---

## Result

The website is accessible via HTTPS.

Traffic is distributed between both servers.

Example behavior:

Refresh 1 → Server 1  
Refresh 2 → Server 2  

This confirms load balancing is working correctly.

---

## Learning Outcomes

- VPC networking basics
- Launching and configuring EC2 instances
- Installing Apache on Ubuntu
- Using Application Load Balancer
- Target group configuration
- Domain DNS configuration using Route53
- SSL certificate setup using AWS Certificate Manager
- HTTPS configuration on ALB

---

## Author

Sahil Dhiman  
DevOps / Cloud Learner
# Café Dynamic Website – AWS Challenge Lab

This repository documents my work on the **Challenge Lab: Creating a Dynamic Website for the Café** as part of the AWS Academy Cloud Architecting course.  
The project demonstrates how to design, configure, and deploy a **dynamic café ordering website** hosted on **Amazon EC2**, integrated with **Secrets Manager**, and replicated across multiple AWS Regions.

---

## Overview and Objectives
The café wanted to enhance its existing website by adding **online ordering capabilities**.  
The lab required deploying and configuring a PHP-based café application on EC2, backed by a relational database, and then replicating it across Regions for **development and production environments**.  

Key objectives:
- Connect to **AWS Cloud9 IDE** on an EC2 instance.  
- Analyze the EC2 environment and confirm web server accessibility.  
- Install and configure a **LAMP stack** (Linux, Apache, MariaDB, PHP).  
- Securely integrate the app with **AWS Secrets Manager**.  
- Test the web application’s ordering functionality.  
- Create an **AMI** from the EC2 instance.  
- Launch a duplicate **production environment** in another AWS Region.  

---

## Architecture
The final architecture consists of:  
- **Amazon VPC** with required networking resources.  
- **EC2 instances** running in public subnets:  
  - Development instance (us-east-1).  
  - Production instance (us-west-2).  
- **AWS Cloud9 IDE** installed on the development EC2 instance.  
- **Apache web server** with PHP and MariaDB configured.  
- **AWS Secrets Manager** to store sensitive configuration values.  
- **AMI-based replication** for multi-Region deployment.  

### Architecture Diagrams
**Starting architecture:**  
_Resources provisioned at the beginning of the lab._  

**Final architecture:**  

![overview](screenshots/overview.png) 

---

## Implementation Steps

### 1. Analyze Existing EC2 Instance
- Located the **aws-cloud9-CafeWebServer-...** instance in the EC2 console.  
- Verified:
  - Public subnet configuration.  
  - Public IPv4 address availability.  
  - Open TCP ports (22, 80, 443).  
  - Attached IAM role for accessing Secrets Manager.  

  ![analyze ec2](screenshots/ec2.png) 

### 2. Connect to Cloud9 IDE
- Opened the Cloud9 environment via the **Cloud9 URL**.  
- Verified presence of:
  - Bash terminal.  
  - File browser.  
  - File editor.  

  ![cloud9](screenshots/cloud9.png) 

### 3. Configure the LAMP Stack
- Verified operating system, web server, and PHP installation:

-bash
 cat /proc/version
 sudo httpd -v
 service httpd status
 php --version

![website](screenshots/thewebsite.png) 

# AWS Scalable E-Commerce Website

This project demonstrates a scalable and highly available e-commerce web application built on AWS using core cloud and DevOps services.

## 🚀 Project Overview
The application is hosted on Amazon EC2 and designed with an Application Load Balancer and Auto Scaling Group to handle variable traffic. Amazon RDS (MySQL) is used as the backend database, and Amazon S3 stores static assets. The infrastructure follows best practices for security, scalability, and high availability.

## 🏗️ Architecture
User → Application Load Balancer → Auto Scaling Group (EC2) → RDS  
Static Assets → Amazon S3

## ☁️ AWS Services Used
- Amazon EC2
- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- Amazon RDS (MySQL)
- Amazon S3
- Amazon VPC
- AWS IAM
- Amazon CloudWatch
- Route 53 (optional)

## ⚙️ Features
- Scalable architecture with Auto Scaling
- Load balancing for high availability
- Secure networking using VPC and Security Groups
- Database hosted in private subnet
- Static content served from S3
- Monitoring using CloudWatch

## 🧪 Auto Scaling Test
CPU-based scaling was tested using load generation, which triggered automatic instance scaling via Auto Scaling Group.

## 🔐 Security Best Practices
- IAM roles with least privilege
- RDS deployed in private subnet
- No credentials stored in source code

## 📌 Note
AWS resources are not included in this repository. This repository contains application code and documentation only.

## 📷 Screenshots
Screenshots of Load Balancer, Auto Scaling, and application output are available in the `screenshots` folder.

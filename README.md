# 🚀 AWS Infrastructure Automation Using Terraform

## 📌 Project Overview

This project demonstrates the implementation of a **highly available, scalable, and secure AWS infrastructure** using **Terraform**. The architecture is designed to host containerized applications using ECS, with a load balancer for traffic distribution and RDS for database management.

---

## 🏗️ Architecture Components

* **VPC (10.0.0.0/16)**
  Custom Virtual Private Cloud with public and private subnets across multiple Availability Zones.

* **Subnets**

  * Public Subnets → For Load Balancer & NAT Gateway
  * Private Subnets → For ECS instances & RDS database

* **Internet Gateway (IGW)**
  Enables internet access for public subnets.

* **NAT Gateway**
  Allows private subnet resources to access the internet securely.

* **Amazon ECS (EC2 Launch Type)**
  Container orchestration service running Docker containers on EC2 instances.

* **Auto Scaling Group (ASG)**
  Automatically scales ECS instances based on demand.

* **Application Load Balancer (ALB)**
  Distributes incoming traffic across ECS instances.

* **Amazon RDS (PostgreSQL)**
  Managed relational database deployed in private subnets with Multi-AZ support.

---

## ⚙️ Tools & Technologies

* Terraform
* AWS (ECS, EC2, VPC, ALB, RDS, IAM)
* Docker (NGINX container)
* AWS CLI

---

## 🌐 Architecture Flow

User Request → ALB → ECS (EC2 Instances) → Docker Container → (Optional) RDS Database

---

## 🔐 Security Implementation

* Private subnets for ECS and RDS
* NAT Gateway for outbound internet access
* Security Groups:

  * ALB → Public access (HTTP)
  * ECS → Only accessible from ALB
  * RDS → Only accessible from ECS

---

## 🚀 Deployment Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/AWS-Infrastructure-Automation-Using-Terraform.git
   cd AWS-Infrastructure-Automation-Using-Terraform
   ```

2. Initialize Terraform:

   ```bash
   terraform init
   ```

3. Plan the infrastructure:

   ```bash
   terraform plan
   ```

4. Apply the configuration:

   ```bash
   terraform apply
   ```

5. Access the application:

   * Copy ALB DNS from AWS Console
   * Open in browser:

     ```
     http://my-app-lb-1900737614.us-west-1.elb.amazonaws.com
     ```

---

## 📊 Features

* Highly available architecture (Multi-AZ)
* Scalable infrastructure using Auto Scaling
* Secure networking (public/private isolation)
* Infrastructure as Code (IaC)
* Load-balanced container deployment

---

## 📸 Screenshots (Add These)

* VPC Dashboard
* ECS Cluster
* Running EC2 Instances
* Load Balancer DNS Output
* NGINX Welcome Page
* RDS Instance

---

## 🎯 Learning Outcomes

* Hands-on experience with Terraform
* Understanding AWS networking (VPC, subnets, routing)
* ECS cluster setup with EC2 launch type
* Load balancing with ALB
* Secure database deployment with RDS

---

## 📌 Future Enhancements

* Integrate ECS service with RDS
* Use AWS Secrets Manager for credentials
* Add HTTPS (SSL) using ACM
* Implement CI/CD pipeline

---

## 👨‍💻 Author

**Mustafa Balasinorwala**

---

## ⭐ Conclusion

This project showcases a real-world AWS infrastructure setup using Terraform, following best practices for scalability, availability, and security.


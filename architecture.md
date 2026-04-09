# 🏗️ Architecture Overview

<img width="1376" height="768" alt="ad" src="https://github.com/user-attachments/assets/7dd312f4-9124-4472-b011-db7fc87e8c8a" />


This project implements a self-healing, containerized cloud infrastructure on Amazon Web Services (AWS). The architecture is designed to automatically detect failures, recover unhealthy components, and scale dynamically without human intervention.

---

### 🧭 System Overview

The system follows an event-driven, self-correcting architecture using AWS managed services:

• Users access the application through a public endpoint (ALB)  
• Traffic is routed to ECS Fargate containers running in private subnets  
• Load Balancer continuously performs health checks  
• CloudWatch monitors system metrics (CPU, memory, health)  
• If failures occur → ECS replaces unhealthy tasks automatically  
• SNS sends alerts for critical events  
• AWS Config enforces compliance rules  
• CloudTrail logs every API activity for auditing  

This creates a closed feedback loop where the system monitors, reacts, and heals itself.

---

### 🔄 Request & Recovery Flow

1. User sends request to Application Load Balancer (ALB)  
2. ALB distributes traffic across ECS Fargate tasks  
3. Containers process requests and return responses  
4. CloudWatch collects metrics (CPU, memory, health status)  
5. If a container becomes unhealthy → ALB marks it unhealthy  
6. ECS automatically stops and replaces the failed task  
7. Auto Scaling adjusts task count based on load  
8. SNS triggers alerts for anomalies  
9. CloudTrail logs all actions for auditing  

---

### 🧱 Architecture Components

#### - Amazon VPC
Provides an isolated network environment with public and private subnets across multiple Availability Zones.

#### - Public Subnets
Host internet-facing components such as the Application Load Balancer and NAT Gateways.

#### - Private Subnets
Run ECS Fargate containers securely without exposing them to the public internet.

#### - Internet Gateway
Enables inbound and outbound internet access for public resources.

#### - NAT Gateway
Allows ECS tasks in private subnets to access external services (e.g., pulling images from ECR).

#### - Application Load Balancer (ALB)
Distributes incoming traffic and performs health checks to detect unhealthy containers.

#### - Amazon ECS (Fargate)
Runs containerized applications in a serverless compute environment and automatically replaces failed tasks.

#### - Amazon ECR
Stores Docker container images used by ECS tasks.

#### - Amazon CloudWatch
Monitors system metrics, triggers alarms, and provides dashboards for observability.

#### - Amazon SNS
Sends real-time notifications when alarms are triggered.

#### - AWS Config
Continuously evaluates resource configurations and enforces compliance rules.

#### - AWS CloudTrail
Logs all API activity for auditing and traceability.

#### - Amazon S3
Stores CloudTrail logs and AWS Config snapshots.

---

### 🔐 Security and Monitoring

• Containers run in private subnets with no public IP exposure  
• Security groups restrict traffic (ALB → ECS only)  
• AWS Config enforces security best practices  
• CloudTrail provides a complete audit trail  
• CloudWatch enables real-time monitoring and alerting  

---

### ⚡ Key Characteristics

• Self-healing infrastructure (automatic failure recovery)  
• Auto scaling based on real-time load  
• Zero-trust networking architecture  
• Fully observable system with dashboards and alerts  
• Built using AWS native services (no external tools)  
• Highly available across multiple Availability Zones  

---

### 🏁 Summary

This architecture demonstrates how modern cloud systems can be designed to operate autonomously.

By combining ECS Fargate, ALB health checks, CloudWatch monitoring, and AWS Config compliance rules, the system becomes self-correcting by design minimizing downtime, reducing manual intervention, and ensuring reliability from the ground up.

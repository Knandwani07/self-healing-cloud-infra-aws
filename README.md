# 🔁 Self-Healing Cloud Infrastructure on AWS

### 📌 Project Level: Advanced  
A production-grade, self-healing cloud infrastructure built using AWS ECS Fargate, ALB, CloudWatch, and AWS Config.

---

### ⚡ What This Project Does

Infrastructure that fixes itself. No panic. No manual intervention.

• Automatically replaces failed containers  
• Scales application based on real-time demand  
• Monitors system health continuously  
• Sends alerts when things go wrong  
• Maintains audit logs and compliance  

---

### 🧠 How It Works

Think of it like a feedback loop:

User → ALB → ECS Fargate → CloudWatch → Auto Scaling / Alerts → Self-Healing  

• User sends request to Load Balancer  
• ALB routes traffic to ECS containers  
• ECS runs containers in private subnets  
• CloudWatch monitors metrics and health  
• If failure detected → ECS replaces task  
• If load increases → Auto Scaling kicks in  
• SNS sends alerts when thresholds are breached  

---

### 🧰 Tech Stack

• Amazon ECS (Fargate)  
• Application Load Balancer (ALB)  
• Amazon ECR  
• Amazon CloudWatch  
• Amazon SNS  
• AWS Config  
• AWS CloudTrail  
• Amazon VPC  

---

### 📂 Project Structure

| Directory        | Description                                      |
|------------------|--------------------------------------------------|
| architecture/    | Architecture diagram and system design           |
| infrastructure/  | Setup guides for VPC, ECS, ALB, scaling          |
| docker/          | Application container files                      |
| observability/   | Monitoring, alarms, and dashboard configs        |
| compliance/      | AWS Config rules and CloudTrail setup            |
| scripts/         | Deployment and cleanup scripts                   |

---

### 🚀 Key Features

• 🔁 Self-Healing System  
  Automatically replaces unhealthy ECS tasks within seconds  

• 📈 Auto Scaling  
  Scales between 1–4 containers based on CPU usage  

• 🔒 Zero Trust Networking  
  Private subnets, no direct public exposure  

• 📊 Live Monitoring Dashboard  
  Real-time metrics for CPU, memory, traffic, latency  

• 🧾 Audit & Compliance  
  Full visibility using CloudTrail and AWS Config  

• 🚨 Smart Alerts  
  SNS notifications for failures and high resource usage  

---

### 🎯 Why This Matters

Failures are inevitable. Downtime doesn’t have to be.

• Systems should recover automatically  
• Monitoring should be built-in, not added later  
• Infrastructure should be secure and auditable by design  

This project proves you can build **resilient, production-ready systems using only AWS native services**.

---

### 🏁 Outcome

• Designed a self-healing cloud architecture  
• Implemented auto scaling and health-based recovery  
• Built monitoring, alerting, and compliance systems  
• Gained hands-on experience with production-grade AWS infrastructure  

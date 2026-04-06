# 🛠️ Execution Guide: Self-Healing Cloud Infrastructure on AWS

Follow this step-by-step guide to deploy a fully automated, self-healing infrastructure on AWS.

---

## I. Create Networking (VPC Setup)

### Create a VPC<br>
- Name: self-healing-infra-vpc  
- CIDR: 10.0.0.0/16  
- Public Subnets: 2 (for ALB)  
- Private Subnets: 2 (for ECS workloads)  

### Create NAT Gateway<br>
- Attach an Elastic IP  
- Deploy in a public subnet  

### Update Route Tables<br>
- Private subnets → Route `0.0.0.0/0` via NAT Gateway  

---

## II. Configure Security Groups

### ALB Security Group (self-healing-infra-alb-sg)<br>
- Allow HTTP (80) from `0.0.0.0/0`  
- Allow HTTPS (443) from `0.0.0.0/0`  

### ECS Security Group (self-healing-infra-app-sg)<br>
- Allow HTTP (80) **only from ALB Security Group**  

---

## III. Enable Audit & Compliance

### Enable CloudTrail<br>
- Trail name: self-healing-infra-trail  
- Store logs in S3 bucket  

### Enable AWS Config<br>
- Track: All resources  
- Add rules:<br>
  • ec2-instance-no-public-ip<br>
  • restricted-ssh<br>
  • s3-bucket-public-read-prohibited  

---

## IV. Setup Alerts (SNS)

### Create SNS Topic<br>
- Name: self-healing-infra-alerts  

### Subscribe Email<br>
- Protocol: Email  
- Confirm subscription via inbox  

---

## V. Container Setup (ECR + Docker)

### Create ECR Repository<br>
- Name: self-healing-infra-app  

### Build & Push Docker Image<br>
- Authenticate using AWS CLI  
- Build Docker image  
- Tag image for ECR  
- Push image to repository  

---

## VI. Deploy Compute Layer (ECS Fargate)

### Create ECS Cluster<br>
- Name: self-healing-infra-cluster  
- Launch type: Fargate  

### Create Task Definition<br>
- Name: self-healing-infra-task  
- CPU: 0.5 vCPU  
- Memory: 1 GB  
- Container Port: 80  

---

## VII. Configure Load Balancing (ALB)

### Create Application Load Balancer<br>
- Name: self-healing-infra-alb  
- Scheme: Internet-facing  
- Subnets: Public  

### Create Target Group<br>
- Name: self-healing-infra-tg  
- Target type: IP (required for Fargate)  
- Health check path: `/`  

---

## VIII. Create ECS Service

### Service Configuration<br>
- Name: self-healing-infra-service  
- Desired Tasks: 2  

### Networking<br>
- Subnets: Private  
- Public IP: Disabled  

### Load Balancer Integration<br>
- Attach ALB  
- Link target group  
- Map container port 80  

---

## IX. Enable Auto Scaling

### Scaling Policy<br>
- Minimum Tasks: 1  
- Maximum Tasks: 4  
- Metric: ECSServiceAverageCPUUtilization  
- Target Value: 50%  

---

## X. Configure CloudWatch Alarms

### Unhealthy Hosts<br>
- Metric: UnHealthyHostCount  
- Condition: > 0  

### High CPU Usage<br>
- Metric: CPUUtilization  
- Condition: > 80%  

### High Memory Usage<br>
- Metric: MemoryUtilization  
- Condition: > 80%  

### Notifications<br>
- All alarms → SNS topic  

---

## XI. Build CloudWatch Dashboard

### Create Dashboard<br>
- Name: self-healing-infra-dashboard  

### Add Widgets<br>
- ECS CPU Utilization (Line Chart)  
- ECS Memory Utilization (Line Chart)  
- ALB Healthy vs Unhealthy Hosts (Line Chart)  
- Request Count (Bar Chart)  
- Target Response Time (Line Chart)  

---

## XII. Test the System

### Test 1 — Self-Healing<br>
- Stop a running ECS task  
- Observe automatic replacement (~60 seconds)  

### Test 2 — Audit Logs<br>
- Navigate to CloudTrail → Event history  
- Verify recorded actions  

### Test 3 — Compliance<br>
- Check AWS Config rules  
- Validate resource compliance  

### Test 4 — Monitoring<br>
- Open CloudWatch dashboard  
- Verify real-time metrics  

---

## XIII. Clean Up 

### Delete Resources in Order<br>
1. CloudWatch Alarms  
2. CloudWatch Dashboard  
3. ECS Service (set tasks to 0 first)  
4. ECS Cluster  
5. ECR Repository  
6. S3 Buckets  
7. SNS Subscription & Topic  
8. AWS Config (disable recording)  
9. CloudTrail  
10. ALB + Target Group  
11. NAT Gateway (wait for deletion)  
12. Elastic IPs  
13. Security Groups  
14. VPC  

---

## Final Outcome

- Infrastructure auto-recovers from failures  
- Scales dynamically based on load  
- Fully monitored and alert-driven  
- Secure and compliance-ready  

This is not just deployment.<br>
This is infrastructure that thinks for itself.

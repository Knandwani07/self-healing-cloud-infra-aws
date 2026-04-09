# 🐳 Building and Pushing Docker Image to Amazon ECR

This guide walks you through building a Docker image and pushing it to Amazon Elastic Container Registry (ECR) step by step.

No assumptions. No confusion. Just follow along.

---

## ⚙️ Prerequisites

Make sure you have:

• AWS CLI installed  
• Docker installed and running  
• An AWS account  
• IAM user with ECR access permissions  

---

## I. Configure AWS CLI

Run the following command:

aws configure

Enter your credentials:

• AWS Access Key ID  
• AWS Secret Access Key  
• Region: ap-south-1  
• Output format: json  

---

## II. Authenticate Docker with ECR

Run:

aws ecr get-login-password --region ap-south-1 \
| docker login --username AWS --password-stdin 971422709086.dkr.ecr.ap-south-1.amazonaws.com

✔ This connects Docker to your ECR registry

---

## III. Create Application Files

### Create Project Directory<br>
mkdir nginx-app  
cd nginx-app  

---

### Create HTML File<br>
nano index.html  

Add:

Hello from NGINX Docker

Save and exit.

---

### Create Dockerfile<br>
nano Dockerfile  

Add:

FROM nginx:latest  
COPY index.html /usr/share/nginx/html/index.html  

Save and exit.

---

## IV. Build Docker Image

Run:

docker build -t self-healing-infra-repo .

✔ This creates a local Docker image

---

## V. Tag Image for ECR

Run:

docker tag self-healing-infra-repo:latest \
971422709086.dkr.ecr.ap-south-1.amazonaws.com/self-healing-infra-repo:latest

✔ This prepares the image for pushing to ECR

---

## VI. Push Image to ECR

Run:

docker push 971422709086.dkr.ecr.ap-south-1.amazonaws.com/self-healing-infra-repo:latest

✔ Image is now stored in Amazon ECR

---

## VII. Verify Upload

• Go to AWS Console → ECR  
• Open repository: self-healing-infra-repo  
• You should see your image with the "latest" tag  

---

## ⚠️ Common Mistakes 

• Docker not running → login/build fails  
• Wrong region → authentication error  
• Missing IAM permissions → push denied  
• Typo in repository URI → image not found  

---

## 🧠 What Just Happened

• You created a Docker container image  
• Tagged it for AWS ECR  
• Pushed it to a private cloud registry  
• Made it ready for ECS deployment  

---

## 🚀 Next Step

Use this image in your ECS Task Definition to deploy your application.

---
## ⚠️ Note:

The commands shown below are specific to a particular AWS account and region. 
Your ECR repository URI, account ID, and region will be different.

Make sure to use the push commands generated in your own ECR repository under “View push commands” in the AWS Console.

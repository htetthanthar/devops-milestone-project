# DevOps Milestone Project

**Live:** http://13.212.11.190:5000/health
> Note: this is the ECS task public IP — it changes when the task restarts. There is no load balancer yet.

Small Flask app with a `/health` endpoint, Dockerised, deployed to AWS ECS Fargate with Terraform, and deployed automatically by GitHub Actions on every push to `main`.

## Architecture

<<<<<<< HEAD
```mermaid
flowchart LR
  Dev["Push to main"] --> GH["GitHub Actions"]
  GH --> ECR["ECR devops-milestone"]
  GH --> ECS["ECS Fargate service"]
  ECS --> App["Flask app 5000 health"]
  TF["Terraform"] --> VPC["VPC + 2 public subnets"]
  TF --> ECR
  TF --> ECS
  TF --> CW["CloudWatch Logs"]
=======
## Deploy to AWS
cd terraform
terraform init
terraform apply
then build, tag and push the image to ECR, and force a new ECS deployment


## Stack
Flask, Docker, Terraform, AWS (VPC, ECR, ECS Fargate, CloudWatch), ap-southeast-

1
>>>>>>> 767ba67 (Stage 5: README with architecture diagram)

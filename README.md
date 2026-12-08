# DevOps Milestone Project

Small Flask app with a `/health` endpoint, Dockerised, and deployed to AWS ECS Fargate with Terraform.

## Live
http://52.221.184.18:5000/health
> Note: this is the ECS task public IP — it will change if the task restarts.

## Run locally
docker build -t devops-milestone:stage1 .
docker run -d -p 5000:5000 --name milestone devops-milestone:stage1
curl http://localhost:5000/health

## Deploy to AWS
cd terraform
terraform init
terraform apply
then build, tag and push the image to ECR, and force a new ECS deployment


## Stack
Flask, Docker, Terraform, AWS (VPC, ECR, ECS Fargate, CloudWatch), ap-southeast-1

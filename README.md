# DevOps Milestone Project

**Live:** http://13.212.11.190:5000/health
> Note: this is the ECS task public IP — it changes when the task restarts. There is no load balancer yet.

Small Flask app with a `/health` endpoint, Dockerised, deployed to AWS ECS Fargate with Terraform, and deployed automatically by GitHub Actions on every push to `main`.

## Architecture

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

# GitHub Actions builds the Docker image, pushes it to ECR, then forces a new ECS deployment. Terraform provisions the VPC, subnets, security group, ECR repository, ECS cluster/service/task definition, IAM execution role, and CloudWatch log group.
Stack

# Flask 3.1.0, Python 3.12, Docker, Terraform, GitHub Actions, AWS (VPC, ECR, ECS Fargate, CloudWatch), ap-southeast-1
Run locally
bash

docker build -t devops-milestone:stage1 .
docker run -d -p 5000:5000 --name milestone devops-milestone:stage1
curl http://localhost:5000/health

# Deploy infrastructure
bash

cd terraform
terraform init
terraform apply

# CI/CD

# Push to main triggers .github/workflows/deploy.yml:
checkout → configure AWS credentials → login to ECR → build and push image → aws ecs update-service --force-new-deployment → wait for service stable.

AWS credentials are stored as GitHub repository secrets, never in the repo.
What broke and how I fixed it

    /health connection refused, no containers at all. I ran curl from ~/terraform-demo, not the Flask project folder. Rebuilt the app from scratch in ~/devops-milestone-project with app.py, requirements.txt, Dockerfile, then docker build and docker run.
    Terraform apply failed on the CloudWatch log group. terraform-user was not authorised for logs:PutRetentionPolicy. Added CloudWatchLogsFullAccess to the user and re-ran terraform apply; the tainted log group was replaced and apply completed.
    GitHub push failed with “Password authentication is not supported”. GitHub no longer accepts a password for Git pushes. Created a classic Personal Access Token with repo scope and used the token as the password instead.
    Push failed with 403 “Permission denied”. The token had been created without the repo scope ticked. Updated the token to include repo and the push worked.
    GitHub Actions file committed empty (0 insertions). cat > had truncated deploy.yml. Recreated the file, checked it with cat .github/workflows/deploy.yml, amended the commit, and pushed again. The run then succeeded in 3m 12s.
    ECS task showed CannotPullContainerError: ...:latest: not found. The image had not been pushed to ECR yet. Pushed the image first, then forced a new deployment.

Status

    Stage 1: Flask app in Git, Dockerised locally, /health returns {"status":"ok"} — done
    Stage 2: Terraform on AWS, ECS Fargate, live at the URL above — done
    Stage 3: GitHub Actions CI/CD on push to main — done, first run green in 3m 12s
    EOF

Then check it with cat README.md, and push it:

git add README.md
git commit -m "Stage 5: README with architecture diagram"
git push -u origin main

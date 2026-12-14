# Deploying to AWS (EC2 + Docker)

A reference guide for running the API container on AWS. This repo ships a `Dockerfile.backend` and `docker-compose.yml`.

## 1. Launch an instance
- EC2, Amazon Linux 2023 or Ubuntu 22.04, `t3.small` or larger.
- Security group: allow **22** (SSH, your IP only) and **8000** (or **80/443** behind a reverse proxy).

## 2. Install Docker
```bash
sudo yum install -y docker git        # Ubuntu: sudo apt-get install -y docker.io git
sudo systemctl enable --now docker
sudo usermod -aG docker $USER && newgrp docker
```

## 3. Configure secrets (never commit them)
```bash
git clone https://github.com/Sanyam9804/smart-expense-tracker.git && cd smart-expense-tracker
echo "SECRET_KEY=$(openssl rand -hex 32)" > .env
```

## 4. Run
```bash
docker compose up -d --build
curl http://localhost:8000/docs
```

## 5. Harden for production
- Put Nginx or an Application Load Balancer in front and terminate TLS (ACM certificate).
- Restrict CORS origins in `backend/main.py` instead of `*`.
- Move from SQLite to Amazon RDS (PostgreSQL) and set the connection string via env var.
- Ship container logs to CloudWatch.

## Alternative: ECR + ECS Fargate
Build and push the image to ECR, then run it as a Fargate service behind an ALB, with `SECRET_KEY` stored in AWS Secrets Manager.

# The Crated Table: Deploy to AWS ECS Fargate

A step-by-step guide to deploying the sample restaurant site on AWS.

- Frontend: nginx (port 80), which passes `/api` requests to the backend
- Backend: Node and Express (port 5000)
- Database: PostgreSQL on Amazon RDS
- Region: Europe (London), `eu-west-2`

Docker images are built on your computer, pushed to Docker Hub, then copied to Amazon ECR. The database is loaded from a temporary Ubuntu EC2 instance. If something goes wrong, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Replace these placeholders

| Placeholder | Replace with |
|---|---|
| `<ACCOUNT_ID>` | Your 12-digit AWS account ID |
| `<DOCKERHUB_USERNAME>` | Your Docker Hub username |
| `<RDS_ENDPOINT>` | Your database endpoint (Step 7) |

If you use another region, replace every `eu-west-2`, including inside ARNs and image addresses. Console labels change over time. If one looks different, pick the closest match.

## Cost warning (read first)

This setup is **not completely free**. Fargate and the load balancer are billed per hour, and each public IPv4 address costs about $0.005 an hour. Left running for a month it can cost roughly $45 before the database. Check your plan, credits and expiry date under Billing and Cost Management.

Set a budget alert before creating anything:

1. Billing and Cost Management, then Budgets, then Create budget.
2. Choose the monthly cost budget template and set a small amount, such as $10.
3. Enter your email address and create the budget.

Delete everything when you finish (see "Clean up" at the end).

## What you will build

- One Fargate task with two containers: `frontend` and `backend`
- An Application Load Balancer as the public entry point
- A private Amazon RDS PostgreSQL database
- Two ECR repositories: `restaurant-backend` and `restaurant-frontend`
- Two SecureString parameters in Parameter Store for the database password and JWT secret

Names used in this guide:

| Item | Name |
|---|---|
| ECS cluster | `crated` |
| Task definition | `crated-table` |
| Service | `crated-service` |
| Load balancer / target group | `crated-alb` / `crated-tg` |
| Database identifier | `crated-db` |
| Database name / master username | `restaurant` / `restaurantadmin` |
| Log group | `/ecs/crated` |

## Step 1: Prepare your computer

1. Create an AWS account and a free Docker Hub account. In AWS, do not work as the root user. Create an IAM user with console access.
2. Install Git, Node.js (LTS) and VS Code.
3. Install and start Docker Desktop.
4. Install AWS CLI v2 (version 2.32.0 or later), then reopen VS Code.
5. Give your IAM user these policies: `SignInLocalDevelopmentAccess`, `AmazonEC2ContainerRegistryPowerUser` and `AmazonECS_FullAccess`.
6. Sign in and check:

```powershell
aws --version
aws login
aws configure set region eu-west-2
aws sts get-caller-identity
```

Get the code (fork it first if you want your own copy on GitHub):

```powershell
git clone https://github.com/Jamesokooboh/London-restaurant.git
cd London-restaurant
```

Optional local test: run `docker compose up -d --build`, open http://localhost, then run `docker compose down`.

Commands are for PowerShell. On macOS or Linux, set variables without the leading `$` and without spaces, for example `HUB=yourname`.

## Step 2: Create the ECR repositories

1. Switch the console region to Europe (London).
2. ECR, then Create repository. Choose Private and name it `restaurant-backend`.
3. Repeat for `restaurant-frontend`.

## Step 3: Build and push to Docker Hub

Create the Docker Hub repositories `restaurant-backend` and `restaurant-frontend`, or let the first push create them. Never put passwords or keys inside an image.

```powershell
docker login -u <DOCKERHUB_USERNAME>
$HUB = "<DOCKERHUB_USERNAME>"
docker build --platform linux/amd64 -t "$HUB/restaurant-backend:latest" ./backend
docker push "$HUB/restaurant-backend:latest"
docker build --platform linux/amd64 -t "$HUB/restaurant-frontend:latest" ./frontend
docker push "$HUB/restaurant-frontend:latest"
```

## Step 4: Copy the images from Docker Hub to ECR

```powershell
$HUB = "<DOCKERHUB_USERNAME>"
$ACCOUNT = "<ACCOUNT_ID>"
$REGION = "eu-west-2"
$ECR = "$ACCOUNT.dkr.ecr.$REGION.amazonaws.com"

aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin $ECR

docker pull --platform linux/amd64 "$HUB/restaurant-backend:latest"
docker tag "$HUB/restaurant-backend:latest" "$ECR/restaurant-backend:latest"
docker push "$ECR/restaurant-backend:latest"

docker pull --platform linux/amd64 "$HUB/restaurant-frontend:latest"
docker tag "$HUB/restaurant-frontend:latest" "$ECR/restaurant-frontend:latest"
docker push "$ECR/restaurant-frontend:latest"
```

Check that each ECR repository shows an image tagged `latest`, and that the frontend and backend images are different (different digests).

## Step 5: Create the security groups

EC2, then Security Groups, then Create. Use the default VPC, create them in this order, and keep the default outbound rule.

| Name | Inbound rules |
|---|---|
| `alb-sg` | HTTP 80 from Anywhere-IPv4 |
| `ecs-sg` | HTTP 80 from `alb-sg` |
| `db-helper-sg` | SSH 22 from your IP address |
| `rds-sg` | PostgreSQL 5432 from `ecs-sg`, and PostgreSQL 5432 from `db-helper-sg` |

## Step 6: Create the database

RDS, then Databases, then Create database.

1. Choose Standard create, engine PostgreSQL, default engine version.
2. Template: Free tier (or Sandbox / Dev/Test). Single instance, not Multi-AZ.
3. DB instance identifier: `crated-db`.
4. Master username: `restaurantadmin`.
5. Credentials: **Self managed** (not Secrets Manager, which is charged). Set a strong password and save it somewhere safe.
6. Instance class: `db.t4g.micro` or `db.t3.micro`. Storage: 20 GiB, autoscaling off.
7. Connectivity: default VPC, Public access **No**, security group `rds-sg` (remove `default`).
8. Additional configuration, Initial database name: `restaurant`. Do not leave this blank.
9. Create the database. When the status is Available, copy the **Endpoint**.

## Step 7: Load the menu from an Ubuntu EC2 instance

Launch the instance (EC2, then Launch instance):

1. Name: `db-helper`. AMI: Ubuntu Server LTS, 64-bit (x86).
2. Instance type: one marked Free tier eligible, such as `t3.micro`.
3. Key pair: proceed without one (EC2 Instance Connect does not need one).
4. Network: default VPC, Auto-assign public IP enabled, security group `db-helper-sg`.
5. Launch and wait for the status checks to pass, then connect with EC2 Instance Connect.

On the instance, run:

```bash
sudo apt update
sudo apt install -y postgresql-client git
git clone https://github.com/Jamesokooboh/London-restaurant.git
cd London-restaurant
psql "host=<RDS_ENDPOINT> port=5432 user=restaurantadmin dbname=restaurant sslmode=require" -v ON_ERROR_STOP=1 -f init.sql
```

Type the database password when asked. Nothing appears while you type. You should see `CREATE TABLE`, `INSERT 0 25` and `UPDATE 25`. Check the result:

```bash
psql "host=<RDS_ENDPOINT> port=5432 user=restaurantadmin dbname=restaurant sslmode=require" -c "SELECT count(*) FROM menu;"
```

The count should be `25`. Run `init.sql` only once. A second run fails with "relation already exists". Then terminate the instance (Instance state, then Terminate).

## Step 8: Store the secrets

Generate a JWT secret in your VS Code terminal:

```powershell
node -e "console.log(require('crypto').randomBytes(48).toString('base64'))"
```

Systems Manager, then Parameter Store. Create two parameters in `eu-west-2`:

| Field | First | Second |
|---|---|---|
| Name | `/crated/db-password` | `/crated/jwt-secret` |
| Tier | Standard | Standard |
| Type | SecureString | SecureString |
| KMS key | `alias/aws/ssm` | `alias/aws/ssm` |
| Value | Your RDS password | The generated string |

Names are case-sensitive and must start with `/crated/`. Never commit these values to GitHub.

## Step 9: Set up the task execution role

1. IAM, then Roles. If `ecsTaskExecutionRole` does not exist, create it: AWS service, Elastic Container Service Task, attach `AmazonECSTaskExecutionRolePolicy`.
2. Open the role, then Add permissions, then Create inline policy, then JSON. Paste this and name it `crated-read-params`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameters",
      "Resource": "arn:aws:ssm:eu-west-2:<ACCOUNT_ID>:parameter/crated/*"
    }
  ]
}
```

## Step 10: Create the log group and cluster

1. CloudWatch, then Log groups, then Create log group. Name: `/ecs/crated`, retention 7 days.
2. ECS, then Clusters, then Create cluster. Name: `crated`, infrastructure Fargate only.

## Step 11: Create the task definition

Easiest method: ECS, then Task definitions, then Create new task definition with JSON. Paste the JSON below after replacing `<ACCOUNT_ID>` and `<RDS_ENDPOINT>`.

```json
{
  "family": "crated-table",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024",
  "runtimePlatform": {
    "cpuArchitecture": "X86_64",
    "operatingSystemFamily": "LINUX"
  },
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "backend",
      "image": "<ACCOUNT_ID>.dkr.ecr.eu-west-2.amazonaws.com/restaurant-backend:latest",
      "essential": true,
      "environment": [
        { "name": "DB_HOST", "value": "<RDS_ENDPOINT>" },
        { "name": "DB_USER", "value": "restaurantadmin" },
        { "name": "DB_NAME", "value": "restaurant" },
        { "name": "DB_SSL", "value": "true" },
        { "name": "PORT", "value": "5000" }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:ssm:eu-west-2:<ACCOUNT_ID>:parameter/crated/db-password"
        },
        {
          "name": "JWT_SECRET",
          "valueFrom": "arn:aws:ssm:eu-west-2:<ACCOUNT_ID>:parameter/crated/jwt-secret"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/crated",
          "awslogs-region": "eu-west-2",
          "awslogs-stream-prefix": "backend"
        }
      }
    },
    {
      "name": "frontend",
      "image": "<ACCOUNT_ID>.dkr.ecr.eu-west-2.amazonaws.com/restaurant-frontend:latest",
      "essential": true,
      "portMappings": [{ "containerPort": 80, "protocol": "tcp" }],
      "environment": [{ "name": "BACKEND_HOST", "value": "127.0.0.1" }],
      "dependsOn": [{ "containerName": "backend", "condition": "START" }],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/crated",
          "awslogs-region": "eu-west-2",
          "awslogs-stream-prefix": "frontend"
        }
      }
    }
  ]
}
```

Important points:

- Do not add `awslogs-create-group`. The log group already exists and the role cannot create one.
- To change a task definition later, use **Create new revision**. You cannot edit an existing revision.
- Search the JSON for typos in the region, such as `euwest-2` instead of `eu-west-2`.

## Step 12: Create the load balancer

EC2, then Load Balancers, then Create load balancer.

1. Application Load Balancer: name `crated-alb`, Internet-facing, IPv4.
2. Default VPC, at least two Availability Zones, security group `alb-sg` only.
3. Listener HTTP 80. Create a target group: type **IP addresses**, name `crated-tg`, HTTP port 80, health check path `/`. Create it without registering targets.
4. Back on the load balancer page, refresh, select `crated-tg`, and create the load balancer.

## Step 13: Create the service

ECS, then Clusters, then `crated`, then Services, then Create.

| Section | Settings |
|---|---|
| Service details | Task definition family `crated-table` (latest revision); service name `crated-service` |
| Compute | Launch type FARGATE, platform version LATEST |
| Deployment | Replica; desired tasks 1; health check grace period 60 |
| Networking | Default VPC; public subnets; security group `ecs-sg` only; public IP on |
| Load balancing | Application Load Balancer; existing `crated-alb`; container `frontend` 80; existing HTTP:80 listener; existing target group `crated-tg` |

## Step 14: Test

1. Wait for the task to show **Running**.
2. EC2, then Target Groups, then `crated-tg`. Wait for **Healthy**.
3. Open `http://<load balancer DNS name>`. The DNS name is on the load balancer's details page.
4. Check the menu and photos, then sign up and sign in.

Use the load balancer address, not the task's public IP. The task only accepts traffic from the load balancer.

## Clean up (stop the charges)

Delete in this order:

1. ECS service `crated-service` (set desired tasks to 0, then delete), then the cluster `crated`
2. Load balancer `crated-alb`, then target group `crated-tg`
3. RDS database `crated-db` (skip the final snapshot if you do not need it)
4. ECR repositories, Parameter Store parameters, and the `/ecs/crated` log group
5. Security groups, after the resources above are gone
6. Confirm the `db-helper` EC2 instance is terminated

## Pushing your changes to GitHub

You need write access to the repository. If you cloned someone else's repo, fork it or create your own and point `origin` at it:

```powershell
git remote set-url origin https://github.com/<YOUR_USERNAME>/London-restaurant.git
git add .
git commit -m "Describe the change"
git push -u origin main
```

Never commit passwords, `.env` files or access keys.

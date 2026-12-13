# Troubleshooting: The Crated Table on AWS ECS Fargate

Problems seen while deploying this project, with the cause and the fix for each. Where to look first when a task fails:

1. ECS, then cluster `crated`, then the **Tasks** tab. Include stopped tasks (filter: Any desired status).
2. Click the task and read **Stopped reason**.
3. Open the **Logs** tab, or the `/ecs/crated` log group in CloudWatch, and read the last lines.

## Quick index

| Symptom or message | Section |
|---|---|
| Frontend image shows under the backend repo | 1 |
| PowerShell: "Unexpected token" or it just prints the image name | 2 |
| `psql: Connection timed out` | 3 |
| `password authentication failed` | 4 |
| `could not translate host name "port=5432"` | 5 |
| Tables created but the app finds no data | 6 |
| `logGroupNamePrefix failed to satisfy constraint` | 7 |
| Task keeps restarting using the wrong task definition | 8 |
| `ssm.euwest-2.amazonaws.com ... no such host` | 9 |
| `invalid ssm parameters` | 10 |
| `CannotPullContainerError` or `exec format error` | 11 |
| Task starts but the site is unreachable | 12 |
| `git push` returns 403 | 13 |
| ECS cannot create the log group | 14 |

## 1. The image appears in the backend repository, not the frontend

**Cause:** The frontend image was tagged or pushed to the wrong repository, or the Docker Hub `restaurant-frontend` image is actually the backend build.

**Fix:**

```powershell
docker pull --platform linux/amd64 "$HUB/restaurant-frontend:latest"
docker tag "$HUB/restaurant-frontend:latest" "$ECR/restaurant-frontend:latest"
docker push "$ECR/restaurant-frontend:latest"
```

Check the result:

```powershell
docker images --digests | Select-String "restaurant"
aws ecr describe-images --repository-name restaurant-frontend --region eu-west-2
```

If the frontend and backend share the same image ID or digest, the Docker Hub frontend image is wrong. Rebuild it from the `frontend` folder, push it to Docker Hub, then repeat the copy to ECR. If the push says the repository does not exist, create `restaurant-frontend` in ECR first (same region).

## 2. PowerShell prints the image name or shows "Unexpected token"

**Cause:** A line that is only a quoted string, such as `"$ECR/restaurant-frontend:latest"`, is not a command. PowerShell just prints it. A stray character after it causes the "Unexpected token" error.

**Fix:** Run full commands only (`docker tag ...`, `docker push ...`). Check that `$ECR` and `$HUB` are set by typing `$ECR` on its own line. Variables only last for the current terminal window.

## 3. `psql: connection to server ... failed: Connection timed out`

**Cause:** A security group is blocking port 5432. A timeout (rather than "refused" or an authentication error) almost always means this.

**Fix:**

1. RDS, then your database, then Connectivity and security. Open its VPC security group (`rds-sg`).
2. Check there is an inbound rule: PostgreSQL, port 5432, source `db-helper-sg` (and `ecs-sg` for the app).
3. Check the EC2 helper instance uses `db-helper-sg` and is in the same VPC as the database.
4. Test the port: `nc -zv <RDS_ENDPOINT> 5432`. It should say "succeeded".

## 4. `FATAL: password authentication failed for user "restaurantadmin"`

**Cause:** Wrong password, or wrong username.

**Fix:**

1. Check the master username on the database's Configuration tab.
2. AWS cannot show an existing password. Reset it: RDS, then Modify, then enter a new Master password, then Continue, then Apply immediately.
3. Wait until the status is Available, then try again.
4. Update the same password in the Parameter Store value `/crated/db-password`.

## 5. `could not translate host name "port=5432" to address`

**Cause:** The connection string has `host=` with nothing after it, so psql reads `port=5432` as the host name.

**Fix:** Always include the endpoint:

```bash
psql "host=<RDS_ENDPOINT> port=5432 user=restaurantadmin dbname=restaurant sslmode=require" -c "SELECT count(*) FROM menu;"
```

## 6. Tables exist but the app cannot find them

**Cause:** `init.sql` was loaded into a different database than the one the backend uses. For example, it was loaded into `postgres` while the backend uses `DB_NAME=restaurant`.

**Fix:** Run the load against the database named in the task definition:

```bash
psql "host=<RDS_ENDPOINT> port=5432 user=restaurantadmin dbname=restaurant sslmode=require" -v ON_ERROR_STOP=1 -f init.sql
```

If the `restaurant` database does not exist, you left the Initial database name blank when creating the database. Create it with `psql ... dbname=postgres -c "CREATE DATABASE restaurant;"`, then load `init.sql`. Or change `DB_NAME` in the task definition to match where the data is. A second run of `init.sql` in the same database fails with "relation already exists".

## 7. `Value at 'logGroupNamePrefix' failed to satisfy constraint`

**Cause:** A log setting in the task definition contains a character AWS does not allow. Allowed characters are letters, numbers and `. - _ / #`. A space, bracket or `*` breaks it.

**Fix:** In each container's Logging section, retype the values by hand:

- `awslogs-group`: `/ecs/crated`
- `awslogs-region`: `eu-west-2`
- `awslogs-stream-prefix`: `backend` or `frontend`

## 8. The service uses the wrong task definition

**Cause:** The service points at a different family or an older revision. Task definition names cannot be renamed, and revisions cannot be edited.

**Fix:**

1. To change a task definition: Task definitions, then the family, then **Create new revision**.
2. To change the family name: create a new revision and change the family name at the top of the form. This makes a new family.
3. Then ECS, then the cluster, then the service, then **Update**. Choose the correct family and revision, tick **Force new deployment**, and click Update.

## 9. `lookup ssm.euwest-2.amazonaws.com ... no such host`

**Cause:** A typo in the region. The name is missing a hyphen: `euwest-2` instead of `eu-west-2`. It is usually in a secret's `valueFrom` ARN in the task definition.

**Fix:** Create a new revision and correct every ARN to `arn:aws:ssm:eu-west-2:<ACCOUNT_ID>:parameter/crated/...`. Check the JSON tab and search for `euwest`. Update the service to the new revision.

## 10. `invalid ssm parameters: /crated/db_password`

**Cause:** The name in the task definition does not exactly match a parameter in Parameter Store. Names are case-sensitive, and `db_password` is different from `db-password`. The parameter may also be in a different region.

**Fix:**

1. Systems Manager, then Parameter Store, in region `eu-west-2`. Find the exact name.
2. Either create the parameter with the exact name the task definition uses, or change the task definition to match the existing name.
3. The name must start with `/crated/` so the IAM policy covers it.
4. Create a new revision and update the service with Force new deployment.

## 11. `CannotPullContainerError` or `exec format error`

**CannotPullContainerError causes and fixes:**

- The image address is wrong. It must be exactly `<ACCOUNT_ID>.dkr.ecr.eu-west-2.amazonaws.com/restaurant-frontend:latest` (or backend), and the image must exist in ECR.
- `ecsTaskExecutionRole` is missing `AmazonECSTaskExecutionRolePolicy`.
- The task is in a public subnet without a public IP. Turn on **Public IP** in the service networking settings.

**exec format error (exit code 255):** The image was built for the wrong CPU type. Rebuild with `--platform linux/amd64`, push, and copy to ECR again. The task definition must use `Linux/X86_64`.

## 12. The task is running but the site does not load

1. **Use the load balancer address.** The task's public IP will time out, because `ecs-sg` only accepts traffic from `alb-sg`. This is correct and secure. Use `http://<load balancer DNS name>` (EC2, then Load Balancers, then the DNS name).
2. **Use `http://`, not `https://`.** There is no HTTPS listener yet.
3. **Target group health:** EC2, then Target Groups, then `crated-tg`. If targets are Unhealthy, check the health check path is `/`, the port is 80, and `ecs-sg` allows port 80 from `alb-sg`.
4. **Both containers must be running.** The frontend depends on the backend. If the backend stopped, read its logs (usually a database or environment variable problem).
5. **502 Bad Gateway:** the frontend cannot reach the backend. Check `BACKEND_HOST` is `127.0.0.1` and the backend `PORT` is 5000.

## 13. `git push` returns 403 / "Permission denied"

**Cause:** You are signed in as a GitHub user who has no write access to the repository. This happens when you cloned someone else's repo.

**Fix (choose one):**

- Create your own empty repo, then:

```powershell
git remote set-url origin https://github.com/<YOUR_USERNAME>/London-restaurant.git
git push -u origin main
```

- Fork the original repo and point `origin` at your fork.
- Ask the owner to add you as a collaborator, accept the invite, and push again.

If Windows keeps using old credentials, open Credential Manager, then Windows Credentials, remove the `git:https://github.com` entry, and push again. Sign in with a personal access token, not your account password.

"nothing to commit, working tree clean" means everything is already committed. There is nothing new to push.

## 14. ECS cannot create the log group

**Cause:** The task definition contains `awslogs-create-group: true`, but `ecsTaskExecutionRole` cannot create log groups.

**Fix:** Create the `/ecs/crated` log group in CloudWatch first, and remove the `awslogs-create-group` option from the task definition. Or add `logs:CreateLogGroup` to the execution role.

## Handy commands

```powershell
# Who am I in AWS?
aws sts get-caller-identity

# What images are in ECR?
aws ecr describe-images --repository-name restaurant-frontend --region eu-west-2
aws ecr describe-images --repository-name restaurant-backend --region eu-west-2

# Test the database port from the helper instance
nc -zv <RDS_ENDPOINT> 5432
```

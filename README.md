# 📝 Todo App — End-to-End DevOps Deployment

A Django-based Todo application deployed on AWS EC2, containerized with Docker, automated using Jenkins CI/CD and GitHub Webhooks, and made highly available with Amazon S3 and AWS Load Balancer.

---

## 📌 Project Overview

This project demonstrates a complete DevOps workflow — from writing application code to deploying it in a scalable, automated, and production-ready environment on AWS.

**Tech Stack / Tools Used:**
- **Git & GitHub** – Version control and source code management
- **Python & Django** – Application framework
- **Docker** – Containerization
- **Jenkins** – CI/CD pipeline automation
- **AWS EC2** – Application hosting
- **AWS S3** – Static/media file storage
- **AWS Load Balancer (ELB)** – Traffic distribution & high availability

---

## 🏗️ Architecture

```
 Developer → GitHub → Jenkins (CI/CD) → Docker Build → EC2 Instance(s)
                                                        ↓
                                            AWS Load Balancer
                                                        ↓
                                              Amazon S3 (static/media)
```

1. Code is pushed to GitHub.
2. Jenkins pulls the latest code and builds a Docker image.
3. The Docker container is deployed on EC2 instance(s).
4. An AWS Load Balancer distributes incoming traffic across EC2 instances.
5. Static/media files are served from an S3 bucket.

---

## ⚙️ Setup & Deployment Guide

### 1. Launch and Configure EC2

```bash
# Connect to EC2 via Git Bash / SSH
ssh -i "your-key.pem" ec2-user@<EC2-Public-IP>

# Clone the repository
git clone https://github.com/aditya-yadav0808/Todo-App.git

# Install required packages
sudo yum install python3 -y
sudo yum install python3-pip -y
sudo yum install docker -y
```

### 2. Run the Django App (manual test)

```bash
cd django-todo
python3 manage.py migrate
python3 manage.py runserver 0.0.0.0:8000
```

> If you hit a `DisallowedHost` error, edit `todoApp/settings.py`:
> ```python
> ALLOWED_HOSTS = ['*']
> ```

Run it in the background so it survives terminal exit:

```bash
nohup python3 manage.py runserver 0.0.0.0:8001 &
```

Check what's running on a port:

```bash
lsof -i :8001
```

Access the app at: `http://<EC2-Public-IP>:8001/`

---

### 3. Dockerize the Application

**Dockerfile:**

```dockerfile
FROM python:3
RUN pip install django==6.1
COPY . .
RUN python3 manage.py migrate
CMD ["python", "manage.py", "runserver", "0.0.0.0:8001"]
```

**Build and run the container:**

```bash
# Start Docker daemon if not running
sudo systemctl start docker
sudo systemctl enable docker

# Build the image
sudo docker build . -t todo-app

# Verify the image
docker images

# Run the container
sudo docker run -d -p 8001:8001 <IMAGE_ID>

# Verify it's running
sudo docker ps
```

---

### 4. Set Up Jenkins for CI/CD

```bash
# Pull and run Jenkins in Docker
docker pull jenkins/jenkins:lts
sudo docker run -d -p 8080:8080 docker.io/jenkins/jenkins:latest
```

Access Jenkins at `http://<EC2-Public-IP>:8080/`

Retrieve the initial admin password:

```bash
sudo docker ps -a
sudo docker exec <CONTAINER_ID> cat /var/jenkins_home/secrets/initialAdminPassword
```

- Install **suggested plugins**
- Create your first admin user
- Complete setup and access the Jenkins dashboard

**Sample Jenkins Build Step (Execute Shell):**

```bash
cd /projects/django-todo
sudo docker build . -t todo-dev
sudo docker run -d -p 8000:8000 todo-dev
```

Configure this as a Jenkins **Freestyle/Pipeline job** with a GitHub webhook so every push triggers a fresh build and deployment automatically.

---

### 5. Configure Amazon S3

Used to store static files, media uploads, or deployment artifacts.

- Create an S3 bucket (e.g., `todo-app-static-files`)
- Update Django settings to use `django-storages` + `boto3` for static/media file handling
- Set proper bucket policy / IAM permissions for read/write access from EC2

### 6. Configure AWS Load Balancer

- Create an **Application Load Balancer (ALB)** in the AWS Console
- Register your EC2 instance(s) as targets on the appropriate port (e.g., 8000/8001)
- Configure a **health check** path (e.g., `/`)
- Point your domain (or use the ALB DNS name) to access the app through the load balancer for high availability and traffic distribution

---
## 🔄 CI/CD Pipeline Workflow

This project uses Jenkins and GitHub Webhooks to automate the build and deployment process.

### Pipeline Flow

Developer → GitHub → Jenkins → Docker Build → Docker Deploy → EC2

### Workflow Steps

1. Developer pushes code to the `develop` branch.
2. GitHub webhook automatically triggers Jenkins.
3. Jenkins pulls the latest source code from GitHub.
4. Jenkins builds a new Docker image.
5. Jenkins stops and removes the old container.
6. Jenkins deploys a new container with the latest code.
7. Application becomes available on the EC2 public IP.

### Jenkins Build Script

```bash
docker build -t todo-dev .

docker stop todo-app || true
docker rm todo-app || true

docker run -d \
  --name todo-app \
  -p 8001:8001 \
  todo-dev
```

### Benefits

- Automated deployment
- Faster release cycle
- Reduced manual effort
- Consistent build process
- Easy rollback and maintenance

### GitHub Webhook

Configured GitHub webhook endpoint:

http://<EC2-PUBLIC-IP>:8080/github-webhook/

Every push to the repository automatically triggers a Jenkins build and deployment.

## 🚀 Running the Project

| Component | URL/Command |
|---|---|
| Django Dev Server | `http://<EC2-IP>:8001/` |
| Dockerized App | `http://<EC2-IP>:8001/` |
| Jenkins Dashboard | `http://<EC2-IP>:8080/` |
| Load Balancer | `http://<ALB-DNS-Name>/` |

---

## 🧰 Useful Commands

```bash
sudo systemctl status docker      # Check Docker service status
sudo docker ps                    # List running containers
sudo docker ps -a                 # List all containers
docker images                     # List built images
lsof -i :<port>                   # Check what's using a port
```

---

## 📌 Future Improvements

- Add a `docker-compose.yml` for multi-container orchestration (app + DB)
- Move Jenkins pipeline to a `Jenkinsfile` (Pipeline-as-Code)
- Add automated testing stage in CI/CD
- Use RDS instead of SQLite for production database
- Add HTTPS via ACM certificate on the Load Balancer

---

## 👤 Author

**Aditya Yadav**
📧 adityadav0808@gmail.com

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

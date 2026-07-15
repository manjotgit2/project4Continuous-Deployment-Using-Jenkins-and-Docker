# Continuous Deployment Using Jenkins and Docker 🚀


## Project Overview

This project demonstrates Continuous Deployment using Jenkins and Docker.

Continuous Deployment is a DevOps practice where application deployment is automated whenever new code changes are available.

In this project, Jenkins is used as an automation server to fetch application code from GitHub, build a Docker image, create a Docker container, and deploy the application automatically.

The main goal of this project is to understand how CI/CD pipelines work in real-world DevOps environments.


---

# Objectives

- Understand Continuous Deployment concepts.
- Automate application deployment using Jenkins.
- Build Docker images automatically.
- Run applications inside Docker containers.
- Integrate GitHub with Jenkins.
- Learn practical CI/CD workflow.


---

# Tools and Technologies Used

| Technology | Purpose |
|------------|---------|
| Jenkins | Automation and deployment server |
| Docker | Containerization platform |
| GitHub | Source code management |
| Linux | Server operating system |
| AWS EC2 | Cloud infrastructure |
| Java | Required for Jenkins |
| Dockerfile | Creates Docker image |


---

# Project Architecture


```
Developer
    |
    |
    v
GitHub Repository
    |
    |
    v
Jenkins
    |
    |
    v
Docker Image
    |
    |
    v
Docker Container
    |
    |
    v
Application Running
```


---

# Project Workflow

1. Developer uploads application code to GitHub.

2. Jenkins pulls the latest source code from GitHub.

3. Jenkins executes build commands.

4. Docker image is created using Dockerfile.

5. Docker container is created and started.

6. Application becomes available through browser.


---

# Implementation Steps


## 1. AWS EC2 Setup

Created an EC2 Linux instance.

Configured security ports:

- SSH : 22
- HTTP : 80
- Jenkins : 8080


---

## 2. Jenkins Installation

Installed Jenkins automation server.

Commands used:

```
sudo systemctl start jenkins

sudo systemctl enable jenkins

sudo systemctl status jenkins
```


---

## 3. Docker Installation

Installed Docker for container deployment.

Commands:

```
docker --version

sudo systemctl start docker

sudo systemctl enable docker
```


---

## 4. Jenkins Docker Integration

Allowed Jenkins to access Docker:

```
sudo usermod -aG docker jenkins
```

Restarted Jenkins service.


---

## 5. Docker Image Creation

Created Dockerfile to define application image.

Example:

```
FROM nginx

COPY index.html /usr/share/nginx/html/

EXPOSE 80
```


---

## 6. GitHub Integration

Uploaded project files to GitHub using:

```
git init

git add .

git commit -m "Initial commit"

git push origin main
```


---

## 7. Jenkins Build Configuration

Created Jenkins Freestyle Project.

Configured GitHub repository.

Added build commands:


```
docker build -t my-web-app .

docker stop my-container || true

docker rm my-container || true

docker run -d -p 80:80 --name my-container my-web-app
```


---

# Project Output

After successful deployment:

Application was accessible using EC2 public IP.


Example:

```
http://EC2-PUBLIC-IP
```


---

# Screenshots

## Jenkins Dashboard

Screenshots are available in the screenshots folder.


## Docker Container Running

Screenshots are available in the screenshots folder.


## Application Output

Screenshots are available in the screenshots folder.


---

# Skills Learned

Through this project I learned:

- Jenkins installation and configuration
- Docker image creation
- Docker container management
- Git and GitHub workflow
- CI/CD pipeline concepts
- AWS EC2 deployment
- Linux server management


---

# Conclusion

This project successfully demonstrated Continuous Deployment using Jenkins and Docker.

Jenkins automated the deployment process, while Docker provided a consistent environment for running applications.

This project gave practical experience with DevOps tools and real-world deployment workflows.


---

# Author

**Manjot Kaur**

Master of Computer Applications (MCA)

DevOps Learner

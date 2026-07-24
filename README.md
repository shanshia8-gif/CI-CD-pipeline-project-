# End-to-End CI/CD Pipeline

## Project Overview
Automated application build, testing, containerization, and deployment using Jenkins, GitHub, Docker, Ansible, and AWS EC2.

## Technologies
- AWS EC2
- Jenkins
- GitHub
- Docker
- Ansible
- Linux

## Pipeline Flow
Developer → GitHub → Jenkins → Build → Test → Docker Build → Ansible Deployment → EC2

## Project Structure
- Jenkinsfile - CI/CD pipeline
- Dockerfile - Docker image configuration
- index.html - Application
- ansible/ - Deployment automation

## How It Works
1. Code is pushed to GitHub.
2. Jenkins checks out the source code.
3. Jenkins builds and tests the application.
4. Docker containerizes the application.
5. Ansible deploys the application to the target EC2 server.

## Result
Successfully automated application deployment using a CI/CD pipeline.

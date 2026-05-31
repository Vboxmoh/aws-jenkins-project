# AWS Jenkins Project

## Project Overview
This project demonstrates how to set up a Jenkins CI/CD server on AWS EC2 using Docker and create automated pipelines for building and deploying applications.

## Architecture
- AWS EC2 instance (Jenkins Server)
- Docker installed on EC2
- Jenkins running inside a Docker container
- Security Group allowing SSH (22) and HTTP (8080) traffic

## Project Structure
jenkins-project/
├── main.tf
├── providers.tf
├── Jenkinsfile
├── Jenkinsfile-docker
└── .gitignore
## Steps Completed

### 1. Jenkins Concepts Research
Researched and explained key Jenkins concepts including Jobs, Pipelines, Triggers and Plugins.

### 2. EC2 Instance Setup
Used Terraform to provision an EC2 instance with a Security Group allowing SSH and HTTP traffic on port 8080.

### 3. Docker Installation
Installed Docker on the EC2 instance using yum package manager and started the Docker service.

### 4. Jenkins Installation
Ran Jenkins as a Docker container using the official jenkins/jenkins:lts image exposed on port 8080.

### 5. Basic Jenkinsfile
Created a basic Jenkinsfile with three stages : Build, Test and Deploy using echo commands to demonstrate pipeline structure.

### 6. Docker Jenkinsfile
Created an advanced Jenkinsfile that automates building a Docker image, testing it and pushing it to Docker Hub.

### 7. Reflection
Written a 200-300 word reflection on Jenkins in CI/CD automation.

## Key Commands
- terraform apply - Provision EC2 infrastructure
- sudo yum install docker -y - Install Docker
- sudo docker run -d -p 8080:8080 jenkins/jenkins:lts - Run Jenkins
- sudo docker ps - List running containers

## Key Concepts Learned
- CI/CD with Jenkins
- Jenkins Jobs and Pipelines
- Jenkinsfile structure and stages
- Docker integration with Jenkins
- Difference between Jenkins and GitHub Actions
- Jenkins Plugins and Triggers

## Screenshots
All screenshots are available in the screenshots folder.

## Technologies Used
- Jenkins
- Docker
- AWS EC2
- Terraform
- Amazon Linux 2023
- Groovy (Jenkinsfile syntax)

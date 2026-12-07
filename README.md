# Docker Hub Image Deployment on AWS EC2

## Project Overview
This project demonstrates how to deploy a Python application stored in Docker Hub onto an AWS EC2 instance using Docker.

The application is deployed inside a Docker container and made accessible through the EC2 public IP address using HTTP.

## Architecture

Developer → Docker Hub → AWS EC2 → Docker Container → Web Browser

## Technologies Used
- AWS EC2
- Amazon Linux 2023
- Docker
- Docker Hub
- Python 3.12
- Linux
- PuTTY (SSH connection)

## Project Implementation

### 1. EC2 Instance Setup
- Created an AWS EC2 instance.
- Configured a Security Group.
- Allowed inbound SSH traffic on port 22.
- Allowed inbound HTTP traffic on port 80.

### 2. Docker Installation
Connected to EC2 through SSH and installed Docker.

```bash
sudo dnf update -y
sudo dnf install docker -y
sudo systemctl start docker
sudo systemctl enable docker
```

### 3. Pull Docker Image

Downloaded the existing application image from Docker Hub.

```bash
sudo docker pull sudhakar0404/python-devops-app:latest
```

### 4. Run Docker Container

Started the application container and mapped EC2 port 80 to container port 5000.

```bash
sudo docker run -d \
  --name python-devops-app \
  -p 80:5000 \
  sudhakar0404/python-devops-app:latest
```

### 5. Verify Deployment

Checked whether the container was running:

```bash
sudo docker ps
```

Checked application logs:

```bash
sudo docker logs python-devops-app
```

Opened the application using the EC2 public IP:

```text
http://<EC2-PUBLIC-IP>
```

## Key Learning Outcomes
- Learned how to install and manage Docker on AWS EC2.
- Practiced pulling images from Docker Hub.
- Learned how to run Docker containers in detached mode.
- Understood Docker port mapping.
- Deployed a containerized Python application on AWS EC2.
- Learned how Security Groups control inbound network traffic.

## Docker Image

Docker Hub: https://hub.docker.com/r/sudhakar0404/python-devops-app

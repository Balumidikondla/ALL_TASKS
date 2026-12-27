# Task 4.10: Share Docker Image on Docker Hub and Scan It

## Objective
The objective of this task is to upload a Docker image to Docker Hub, download and run it, and scan it for security vulnerabilities using Trivy.

## Tools Used
- Docker
- Docker Hub
- Trivy
- Amazon Linux 2023
- Python Flask

## Step 1: Build Docker Image

Built the Docker image using the existing Dockerfile.

docker build -t myapp:2.0 /opt/task-4.8

## Step 2: Login to Docker Hub

Logged in to Docker Hub using:

docker login

## Step 3: Tag Docker Image

Tagged the image using the Docker Hub username.

docker tag myapp:2.0 YOUR_USERNAME/myapp:1.0.0

## Step 4: Push Image to Docker Hub

Uploaded the image to Docker Hub.

docker push YOUR_USERNAME/myapp:1.0.0

## Step 5: Remove Local Image Tag

Removed the local image tag to verify the registry image.

docker rmi YOUR_USERNAME/myapp:1.0.0

## Step 6: Run Image from Docker Hub

Downloaded and started the image from Docker Hub.

docker run -d -p 5002:5000 YOUR_USERNAME/myapp:1.0.0

Verified the running container using:

docker ps

## Step 7: Install Trivy

Configured the Trivy repository and installed Trivy on Amazon Linux 2023.

dnf install trivy -y

Verified the installation:

trivy --version

## Step 8: Scan Docker Image

Scanned the original Docker image for HIGH and CRITICAL vulnerabilities.

trivy image --severity HIGH,CRITICAL myapp:2.0

### Initial Scan Results

- HIGH: 2
- CRITICAL: 0
- Total: 2

## Step 9: Update Dockerfile

Updated the Python base image.

Before:
FROM python:3.11-slim

After:
FROM python:3.12-slim

## Step 10: Rebuild Docker Image

Built the updated image.

docker build --pull -t myapp:2.1 /opt/task-4.8

## Step 11: Scan Updated Image

Scanned the updated Docker image.

trivy image --severity HIGH,CRITICAL myapp:2.1

### Updated Scan Results

- HIGH: 53
- CRITICAL: 0
- Total: 53

## Security Scan Comparison

| Severity | Before | After |
|----------|--------|-------|
| HIGH | 2 | 53 |
| CRITICAL | 0 | 0 |
| Total | 2 | 53 |

## Observation

The number of HIGH vulnerabilities increased after updating the Python base image.

This shows that a newer base image does not always have fewer security vulnerabilities.

The vulnerable packages should be investigated before using the updated image in production.

## Why Use Version Tags Instead of Latest?

Specific version tags like 1.0.0 help maintain consistent deployments and make rollback easier.

## Interview Questions

### 1. What is a Docker Registry?

A Docker registry stores and distributes Docker images.

### 2. Name Two Docker Registries.

- Docker Hub
- Amazon Elastic Container Registry (ECR)

### 3. Why Do We Scan Docker Images?

Docker images are scanned to identify known security vulnerabilities and reduce security risks before deployment.

## Screenshots

### 1. Docker Image Build
![Docker Build](screenshots/sss1.png)

### 2. Docker Hub Push
![Docker Hub Push](screenshots/sss2.png)

### 3. Running Container
![Running Container](screenshots/sss3.png)

### 4. Initial Trivy Scan
![Initial Scan](screenshots/sss4.png)


## Conclusion

Successfully built and pushed a Docker image to Docker Hub.

Downloaded and ran the image from the registry.

Installed Trivy and performed security vulnerability scans.

Compared the security results before and after updating the Docker base image.

Learned the importance of image scanning, version tagging, and secure container deployments.

# 🐳 Task 4.5: Make the Docker Image Smaller and Safer

**Level:** Intermediate

## 🎯 Objective

The objective of this task is to optimize a Docker image by reducing its size and improving container security.

This is achieved by:
- Using a lightweight Python base image.
- Creating a `.dockerignore` file.
- Running the container as a non-root user.
- Comparing Docker image sizes before and after optimization.

## 🛠️ Step 1: Check Existing Docker Image

Check the existing Docker image and its size.

    docker images myapp

**Existing Image Details:**
- Image Name: myapp
- Tag: 1.0
- Size: 133MB

### Screenshot
![Existing Image](screenshots/image_before.png)

## 🛠️ Step 2: Create a .dockerignore File

Create a `.dockerignore` file to exclude unnecessary and sensitive files from the Docker build context.

    vi .dockerignore

Add the following content:

    .git
    __pycache__
    *.md
    .env

This helps reduce unnecessary files in the build context and prevents accidental copying of sensitive files.

### Screenshot
![Dockerignore](screenshots/dockerignore.png)

## 🛠️ Step 3: Modify the Dockerfile

Update the Dockerfile to use a lightweight Python image and a non-root user.

    FROM python:3.12-slim

    RUN useradd -m appuser

    WORKDIR /app

    COPY requirements.txt .

    RUN pip install --no-cache-dir -r requirements.txt

    COPY --chown=appuser . .

    USER appuser

    CMD ["python", "app.py"]

### Explanation

- FROM: Uses a lightweight Python base image.
- RUN useradd: Creates a non-root user.
- WORKDIR: Sets the application directory.
- COPY: Copies application files.
- --no-cache-dir: Prevents pip from storing its download cache.
- USER: Runs the application as appuser.
- CMD: Starts the Python application.

### Screenshot
![Dockerfile](screenshots/dockerfile(2).png).

## 🛠️ Step 4: Build the Optimized Docker Image

Build the new Docker image.

    docker build -t myapp:2.0 .

Check the image sizes.

    docker images myapp

### Screenshot
![Optimized Image](screenshots/image_after.png)

## 🛠️ Step 5: Run the Docker Container

Start the optimized container.

    docker run -d --name myapp2 -p 5001:5000 myapp:2.0

Check running containers.

    docker ps

Verify the container user.

    docker exec myapp2 whoami

**Expected Output:**

    appuser

This confirms that the container runs as a non-root user.

### Screenshot
![Non Root User](screenshots/appuser.png)

## 📊 Step 6: Before and After Comparison

| Feature | Before | After |
|---------|--------|-------|
| Image | myapp:1.0 | myapp:2.0 |
| Image Size | 133MB | To be updated |
| Container User | To be verified | appuser |
| Base Image | Original image | python:3.12-slim |
| Security | Original configuration | Non-root execution |
| Dockerignore | Not configured | Configured |

### Screenshot
![Comparison](screenshots/comparison.png)

## 🎤 Interview Questions

### 1. Why should containers not run as root?

Running containers as root increases security risks. If an attacker compromises the application, root privileges may allow more damage.

Running as a non-root user helps reduce these risks.

### 2. Why use a slim base image?

A slim base image contains fewer unnecessary packages.

Benefits:
- Smaller image size
- Faster downloads
- Reduced attack surface
- Less storage usage

### 3. What is .dockerignore?

A `.dockerignore` file excludes unnecessary files from the Docker build context.

Examples:
- Git files
- Cache files
- Documentation
- Environment files

It helps improve build efficiency and prevents unnecessary files from being copied.

## ✅ Conclusion

In this task, we optimized a Docker image using a lightweight Python base image, configured a `.dockerignore` file, and improved security by running the application as a non-root user.

We also learned how to build, run, and verify an optimized Docker container.

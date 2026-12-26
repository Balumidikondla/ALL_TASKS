
# Task 4.4: Build Your Own Docker Image Using a Dockerfile

## Objective
The goal of this task is to create a simple Python web application and run it inside a Docker container using our own Docker image.

## Tools Used
- Docker
- Python
- Flask
- Linux

## Step 1: Create a Project Folder

First, I created a folder for my application.

```bash
mkdir task-4.4
cd task-4.4
```

## Step 2: Create a Python Application

I created a file named `app.py`.

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return 'Hello from ProEdge'

@app.route('/health')
def health():
    return 'ok'

app.run(host='0.0.0.0', port=5000)
```

This application has two pages:
- `/` displays Hello from ProEdge.
- `/health` displays ok.

## Step 3: Create requirements.txt

I created a file named `requirements.txt`.

```text
flask==3.0.3
```

This file contains the Python package needed to run the application.

## Step 4: Create a Dockerfile

I created a file named `Dockerfile`.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

The Dockerfile contains instructions to build our Docker image.

## Step 5: Build Docker Image

I used the following command to build my Docker image.

```bash
docker build -t myapp:1.0 .
```

To check the image:

```bash
docker images
```

## Step 6: Run Docker Container

I started a container using my custom image.

```bash
docker run -d -p 5000:5000 --name myapp myapp:1.0
```

To check the running container:

```bash
docker ps
```

## Step 7: Test the Application

I tested the application using curl.

```bash
curl http://localhost:5000/health
```

Expected output:

```text
ok
```

I also tested the home page.

```bash
curl http://localhost:5000
```

Expected output:

```text
Hello from ProEdge
```

## Screenshots

### 1. Project Files
![Project Files](screenshots/project_files.png)

### 2. Dockerfile
![Dockerfile](screenshots/dockerfile.png)

### 3. Docker Image
![Docker Image](screenshots/dockercontainer_running.png

### 5. Health Check
screenshots/health_check.png

## What I Learned

- How to create a simple Python application.
- How to write a Dockerfile.
- How to build a custom Docker image.
- How to run a Docker container.
- How to test an application using curl.

## Conclusion

In this task, I created a simple Python Flask application, built my own Docker image, and ran it inside a Docker container. I also tested the application using curl.

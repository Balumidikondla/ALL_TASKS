# Task 4.1: Run Your First Docker Container

## Objective
To run an Nginx web server using Docker and understand basic container operations.

## Step 1: Check Docker Installation

Check whether Docker is installed.

docker --version

## Step 2: Run the First Container

Run the hello-world container to verify Docker is working.

docker run hello-world

## Step 3: Run Nginx Container

Create and run an Nginx container in the background.

docker run -d --name web -p 8080:80 nginx

Explanation:
- docker run: Creates and starts a container.
- -d: Runs the container in the background.
- --name web: Assigns the name "web".
- -p 8080:80: Maps host port 8080 to container port 80.
- nginx: Docker image used.

## Step 4: Verify Running Containers

Check running containers.

docker ps

Check all containers, including stopped containers.

docker ps -a

## Step 5: Test Nginx Web Server

Verify Nginx using curl.

curl http://localhost:8080

Expected Output:
Welcome to nginx!

## Step 6: Access Nginx in Browser

Open the following URL:

http://SERVER_PUBLIC_IP:8080
## Screenshots

### 1. nginx in browser
![Hello World](screenshots/browser.png)

### 3. Nginx Container
![Nginx Container](screenshots/terminal.png)


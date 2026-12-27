# Task 4.8: Run Multiple Containers Using Docker Compose

**Level:** Intermediate  
**Operating System:** Amazon Linux 2023  
**Tools:** Docker, Docker Compose, Docker Buildx, Flask, PostgreSQL

## Objective

The objective of this task is to run multiple Docker containers together using Docker Compose.

Docker Compose allows us to define and manage multiple containers using a single YAML configuration file.

In this task, we created a Flask web application and a PostgreSQL database and managed both containers using Docker Compose.

## Step 1: Create Project Directory

Created a directory for the project.

**Commands:**

`mkdir -p /opt/task-4.8`

`cd /opt/task-4.8`

## Step 2: Create Flask Application

Created an `app.py` file containing a simple Flask web application.

The application runs on port **5000**.

**File:** `app.py`

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello! Docker Compose Web Application is Running!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

## Step 3: Create Dockerfile

Created a Dockerfile to build the Flask application image.

**File:** `Dockerfile`

```dockerfile
FROM python:3.11-slim

WORKDIR /app

RUN pip install --no-cache-dir flask

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

## Step 4: Create Docker Compose File

Created a `docker-compose.yml` file to define two services:

- **web:** Flask application
- **db:** PostgreSQL database

**File:** `docker-compose.yml`

```yaml
services:
  web:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - db

  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: lab123
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

The `pgdata` volume stores PostgreSQL database files persistently.

## Step 5: Install Docker Compose and Buildx

Installed Docker Compose because it was not initially available on the server.

Also upgraded Docker Buildx to meet the minimum version requirement.

**Verified versions:**

- Docker Compose: v5.8.1
- Docker Buildx: v0.20.1

## Step 6: Start Multiple Containers

**Command:**

`docker compose up -d --build`

This command builds the web application image and starts both containers in the background.

**Result:**

- Flask web container started successfully.
- PostgreSQL database container started successfully.
- Docker network created.
- PostgreSQL named volume created.

## Step 7: Verify Running Containers

**Command:**

`docker compose ps`

**Result:**

Both containers were running successfully:

- `task-48-web-1`
- `task-48-db-1`

The Flask application was accessible through port 5000.

## Step 8: Check Application Logs

**Command:**

`docker compose logs web`

**Result:**

The logs confirmed that the Flask application started successfully and was listening on port 5000.

## Step 9: Test Web Application

**Command:**

`curl http://localhost:5000`

**Expected Output:**

`Hello! Docker Compose Web Application is Running!`

## Step 10: Stop Containers

**Command:**

`docker compose down`

This command stops and removes the containers and Compose network.

The named database volume remains available.

## Step 11: Restart Containers

**Command:**

`docker compose up -d`

Both containers were started again using the existing configuration.

## Step 12: Verify Volume Persistence

**Command:**

`docker volume ls`

**Result:**

The PostgreSQL named volume `task-48_pgdata` remained available after restarting the containers.

## Step 13: Remove Containers and Volumes

**Command:**

`docker compose down -v`

This command removes the containers, Compose network, and Compose-managed volumes.

## Step 14: Verify Volume Removal

**Command:**

`docker volume ls`

**Result:**

The `task-48_pgdata` volume was no longer listed.

This confirmed that the named volume was successfully removed.

## Screenshots

### 1. Docker Compose Version
![Docker Compose Version](screenshots/ss1.png)
![Docker Compose Version](screenshots/ss2.png)
![Docker Compose Version](screenshots/ss3.png)
![Docker Compose Version](screenshots/ss4.png)


Add screenshots of the following operations:

1. Docker Compose installation and version verification.
2. Starting containers using Docker Compose.
3. Running container status.
4. Flask application logs.
5. Testing the web application.
6. Stopping containers.
7. Verifying volume persistence.
8. Removing the PostgreSQL volume.

## Interview Questions

### 1. What is Docker Compose?

Docker Compose is a tool used to define and manage multiple Docker containers using a single YAML file.

### 2. What is the use of docker compose up -d?

It starts containers in the background.

### 3. What is the use of docker compose ps?

It displays the status of containers managed by Docker Compose.

### 4. What does docker compose down -v do?

It stops and removes containers, removes the Compose network, and deletes Compose-managed volumes.

### 5. What is the difference between docker compose down and docker compose down -v?

- `docker compose down` removes containers and the network but preserves named volumes.
- `docker compose down -v` also removes Compose-managed named volumes.

## Conclusion

In this task, I successfully created and managed multiple Docker containers using Docker Compose.

I learned how to start, stop, restart, and monitor multiple containers using a single configuration file.

I also understood how Docker named volumes preserve data and how to remove them when they are no longer required.

**Task Status: Successfully Completed ✅**

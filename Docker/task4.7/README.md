# Task 4.7: Let Containers Talk to Each Other

**Level:** Intermediate  
**Technology:** Docker, Python Flask, PostgreSQL

## Objective

The objective of this task is to understand how Docker containers communicate with each other using a custom Docker network.

We will create two containers:
- **api:** Python Flask application
- **db:** PostgreSQL database

Both containers will communicate using a Docker bridge network named `appnet`.

## Step 1: Create a Docker Network

Create a custom Docker network.

`docker network create appnet`

Verify the network:

`docker network ls`

This creates a bridge network that allows containers to communicate internally.

## Step 2: Run the PostgreSQL Container

Start the PostgreSQL database container:

`docker run -d --name db --network appnet -e POSTGRES_PASSWORD=lab123 postgres:16`

**Explanation:**
- `-d`: Runs the container in the background.
- `--name db`: Assigns the container name.
- `--network appnet`: Connects the container to the network.
- `-e`: Sets the database password.

The database port is not published to the host.

## Step 3: Create the Python Application

Create an application directory:

`mkdir myapp`

`cd myapp`

Create the Python application:

`vi app.py`

Add the following Python code:

~~~python
from flask import Flask
import socket

app = Flask(__name__)

@app.route("/")
def home():
    db_ip = socket.gethostbyname("db")
    return f"API container can find database container db at IP: {db_ip}\n"

@app.route("/health")
def health():
    return "API is running\n"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
~~~

This application uses Docker's internal DNS to resolve the database container name.

## Step 4: Create a Dockerfile

Create a Dockerfile:

`vi Dockerfile`

Add the following instructions:

~~~dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
~~~

Build the Docker image:

`docker build -t myapp:1.0 .`

Verify the image:

`docker images`

## Step 5: Run the API Container

Start the API container:

`docker run -d --name api --network appnet -p 5000:5000 myapp:1.0`

Both containers are now connected to the same Docker network.

Verify running containers:

`docker ps`

The API port is published, while the database port remains unpublished.

## Step 6: Test Container Communication

Execute the following command:

`docker exec api getent hosts db`

**Expected result:**

The command returns the IP address of the database container.

Example:

`172.18.0.2 db`

This confirms that the API container can resolve the database container by its name.

**Note:** This verifies Docker DNS resolution, not an actual PostgreSQL database connection.

## Step 7: Test the Application

Run:

`curl http://localhost:5000`

**Expected result:**

`API container can find database container db at IP: 172.18.0.2`

This confirms that the Flask application is accessible through port 5000 and can resolve the database container name.

## Step 8: Clean Up Resources

Remove both containers:

`docker rm -f api db`

Remove the custom Docker network:

`docker network rm appnet`

Verify network removal:

`docker network ls`

The `appnet` network should no longer appear.

## Screenshots

### 1. Docker Network Creation
![Network Creation](screenshots/ss1.png)

### 2. Running Containers
![Running Containers](screenshots/ss2.png)

## Expected Result

- Successfully created a custom Docker bridge network.
- Started two containers on the same network.
- Verified container name resolution.
- Published only the application port.
- Successfully removed the test containers and network.

## Interview Questions

**Q1. Which network type does Docker use by default?**

Docker uses the bridge network by default.

**Q2. Why publish only the application port?**

The application needs to be accessible to users, while the database should remain private for security.

**Q3. How do Docker containers communicate?**

Containers connected to the same user-defined Docker network can communicate using container names.

## Conclusion

Successfully completed Task 4.7 by creating a custom Docker network and connecting two containers.

This task helped me understand Docker networking, container name resolution, port publishing, and basic container network security.

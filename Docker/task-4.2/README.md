# Task 4.2: Docker Container Lifecycle Management

## Objective
To learn how to start, stop, inspect, and delete Docker containers.

## Step 1: Check Running Containers

```bash
docker ps
```

![Running Containers](screenshots/docker-ps.png)

## Step 2: Check Container Logs

```bash
docker logs web
docker logs -f web
```



## Step 3: Access the Container

```bash
docker exec -it web sh
ls /usr/share/nginx/html
exit
```



## Step 4: Stop the Container

```bash
docker stop web
docker ps
docker ps -a
```


## Step 5: Restart the Container

```bash
docker start web
docker ps
```

## Step 6: Delete the Container

```bash
docker rm -f web
docker ps -a
```



## What I Learned

- How to check Docker container logs.
- How to access a running container.
- How to stop and restart containers.
- Difference between `docker ps` and `docker ps -a`.
- How to delete containers.
- Importance of persistent storage using Docker volumes.

## Conclusion

Successfully practiced Docker container lifecycle operations, including checking logs, accessing containers, stopping, restarting, and deleting containers.

## SCREEN SHOTS
![Running Containers](screenshots/history.png)
![Running Containers](screenshots/container_in.png)



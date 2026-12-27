# Task 4.9: Fix a Container That Keeps Stopping

**Level:** Intermediate  
**Technology:** Docker

## Objective
Learn to troubleshoot containers that stop or fail to start by checking their status, logs, exit codes, environment variables, and port mappings.

## Prerequisites
- Docker installed and running.
- Access to a terminal with permission to run Docker commands.

## Case 1: Container Exits Immediately

Run BusyBox without a long-running process:

```bash
docker run -d --name c1 busybox
docker ps -a
docker logs c1
docker inspect c1 --format '{{.State.ExitCode}}'
```

**Observation:** `c1` exits normally with code `0`. Logs may be empty. The container has no process left to run.

**Fix:** Start BusyBox with a process that stays active for one hour:

```bash
docker rm c1
docker run -d --name c1 busybox sleep 3600
docker ps
```

**Result:** `c1` shows `Up` while `sleep` is running.

![Case 1: Container exited](screenshots/case1-exit.png)
![Case 1: Container running](screenshots/case1-fixed.png)

> Cleanup after testing: `docker stop c1 && docker rm c1`

## Case 2: Missing Environment Variable

Run a Python command that expects `DB_URL`:

```bash
docker run --name c2 python:3.12-slim python -c "import os; os.environ['DB_URL']"
docker logs c2
docker inspect c2 --format '{{.State.ExitCode}}'
```

**Observation:** The application raises `KeyError: 'DB_URL'` and exits with code `1` because the variable is missing.

**Fix:** Remove the failed container and provide the variable using `-e`:

```bash
docker rm c2
docker run --name c2 -e DB_URL=test python:3.12-slim python -c "import os; print(os.environ['DB_URL'])"
docker inspect c2 --format '{{.State.ExitCode}}'
```

**Result:** Python prints `test` and exits normally with code `0`. The container stops because the command has finished, not because it failed.

![Case 2: Missing DB_URL error](screenshots/case2-error.png)
![Case 2: Fixed environment variable](screenshots/case2-fixed.png)

## Case 3: Host Port Already in Use

Start two Nginx containers using the same host port:

```bash
docker run -d --name p1 -p 8080:80 nginx
docker run -d --name p2 -p 8080:80 nginx
docker ps -a
```

**Observation:** The second container fails to start because host port `8080` is already allocated to `p1`. The port-binding error is reported by Docker during startup; it may not appear in application logs.

**Fix:** Remove the failed container and use a different host port:

```bash
docker rm p2
docker run -d --name p2 -p 8081:80 nginx
docker ps
```

**Result:** Both containers show `Up`. `p1` uses host port `8080` and `p2` uses host port `8081`, each mapped to container port `80`.


## Troubleshooting Summary

| Case | Symptom | Commands Used | Reason | Fix |
|---|---|---|---|---|
| 1 | Container exits immediately (`0`) | `docker ps -a`, `docker logs c1`, `docker inspect c1` | No long-running process | Run `busybox sleep 3600` |
| 2 | Python exits with code `1` | `docker logs c2`, `docker inspect c2` | `DB_URL` is missing | Pass `-e DB_URL=test` |
| 3 | Second Nginx container fails to start | `docker run`, `docker ps -a` | Host port `8080` is occupied | Map `8081:80` instead |

## Common Exit Codes

| Exit Code | Meaning |
|---|---|
| `0` | Process finished successfully |
| `1` | General application error |
| `137` | Process received SIGKILL; possible causes include out-of-memory termination or a forced kill |

## Restart Policy

Configure `p1` to restart automatically unless manually stopped:

```bash
docker update --restart unless-stopped p1
docker inspect p1 --format '{{.HostConfig.RestartPolicy.Name}}'
```

**Expected output:** `unless-stopped`

![Result](screenshots/ss1.png)
![Result](screenshots/ss2.png)
![Result](screenshots/ss3.png)


## Interview Questions

**Q1. How do you find why a container stopped?**  
Run `docker ps -a` for its status, `docker logs CONTAINER` for application output, and `docker inspect CONTAINER` for state and exit code. Also read any error printed by `docker run`.

**Q2. What does exit code 137 mean?**  
The process was killed by SIGKILL (128 + 9). It may be caused by an out-of-memory kill, but not always.

**Q3. How do you restart a container automatically?**  
Use `--restart unless-stopped` with `docker run`, or `docker update --restart unless-stopped CONTAINER` on an existing container.

## Conclusion
In this task, I practiced diagnosing three Docker problems: a container with no ongoing process, a missing environment variable, and a host port conflict. I used Docker status, logs, and inspection commands to identify the causes and apply fixes. I also configured a restart policy.

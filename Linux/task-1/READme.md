
# Task 2.1: Know Your Server

**Level:** Basic

## Objective
Identify the operating system, kernel, uptime, users, CPU, memory, storage, timezone and hostname.

## Real-Time Scenario
As a Linux administrator, use these commands to practise know your server on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
cat /etc/os-release
uname -a
hostnamectl
uptime
who
last | head
lscpu | head -15
nproc
free -h
df -h
timedatectl
sudo timedatectl set-timezone Asia/Kolkata
sudo hostnamectl set-hostname lab-server-01
```

## Expected Result
Explain the server configuration and its current resource status.

## What I Learned
- Explain the server configuration and its current resource status.
- Practised reading command output and checking whether the expected result was achieved.





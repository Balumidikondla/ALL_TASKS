# Task 2.9: Process Management

**Level:** Basic

## Objective
Monitor and control foreground and background processes.

## Real-Time Scenario
As a Linux administrator, use these commands to practise process management on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
ps -ef | head
ps aux | grep nginx
pgrep -a nginx
pstree | head
sleep 300 &
jobs
nohup sleep 600 &
ps aux | grep sleep
nice -n 10 sleep 500 &
```

## Expected Result
Understand PIDs, signals, jobs and scheduling priority.

## What I Learned
- Understand PIDs, signals, jobs and scheduling priority.
- Practised reading command output and checking whether the expected result was achieved.




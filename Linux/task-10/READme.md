# Task 2.10: High CPU and Memory Troubleshooting

**Level:** Intermediate

## Objective
Identify processes consuming CPU and memory in a lab.

## Real-Time Scenario
As a Linux administrator, use these commands to practise high cpu and memory troubleshooting on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
yes > /dev/null &
top
ps aux --sort=-%cpu | head -5
uptime
nproc
free -h
vmstat 1 5
ps aux --sort=-%mem | head -5
sudo dmesg -T | grep -i "killed process"
sudo journalctl -k | grep -i oom
```

## Expected Result
Understand load average, memory usage and OOM investigation.

## What I Learned
- Understand load average, memory usage and OOM investigation.
- Practised reading command output and checking whether the expected result was achieved.

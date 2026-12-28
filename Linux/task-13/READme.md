# Task 2.13: Disk Full: Find and Fix

**Level:** Intermediate

## Objective
Diagnose disk space usage and safely clean test log files.

## Real-Time Scenario
As a Linux administrator, use these commands to practise disk full: find and fix on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
df -h
sudo du -xh /var --max-depth=2 | sort -rh | head
sudo find /var -type f -size +500M -exec ls -lh {} \;
df -i
sudo lsof +L1 | head
sudo truncate -s 0 /var/log/big-debug.log
sudo journalctl --vacuum-size=200M
sudo apt clean
```

## Expected Result
Understand disk blocks, inodes, deleted open files and log rotation.

## What I Learned
- Understand disk blocks, inodes, deleted open files and log rotation.
- Practised reading command output and checking whether the expected result was achieved.


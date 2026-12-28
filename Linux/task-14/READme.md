# Task 2.14: Read and Search Logs

**Level:** Intermediate

## Objective
Inspect system and application logs to identify errors.

## Real-Time Scenario
As a Linux administrator, use these commands to practise read and search logs on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo tail -f /var/log/syslog
sudo journalctl -f
sudo journalctl -u ssh -n 30 --no-pager
sudo journalctl -u nginx --since "1 hour ago"
sudo journalctl -p err -b
sudo grep -i "failed" /var/log/auth.log | tail
sudo awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
```

## Expected Result
Understand journalctl, grep and event counting.

## What I Learned
- Understand journalctl, grep and event counting.
- Practised reading command output and checking whether the expected result was achieved.

# Task 2.16: Schedule Jobs with Cron

**Level:** Intermediate

## Objective
Schedule recurring and one-time commands.

## Real-Time Scenario
As a Linux administrator, use these commands to practise schedule jobs with cron on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
crontab -e
crontab -l
cat /tmp/cron-test.txt
sudo grep CRON /var/log/syslog | tail
systemctl status cron
sudo apt install -y at
```

**Cron examples:**
```cron
* * * * * date >> /tmp/cron-test.txt
0 2 * * * find /tmp/lab -type f -mtime +7 -delete
```

## Expected Result
Understand cron fields and troubleshooting scheduled jobs.

## What I Learned
- Understand cron fields and troubleshooting scheduled jobs.
- Practised reading command output and checking whether the expected result was achieved.


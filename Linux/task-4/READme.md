# Task 2.4: Find, Search, Archive and Copy Files

**Level:** Basic

## Objective
Locate files, search their contents, archive data and compare file links.

## Real-Time Scenario
As a Linux administrator, use these commands to practise find, search, archive and copy files on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
find /var/log -name "*.log"
find /var/log -type f -size +10M
find ~/lab -mtime -1
grep -r "PermitRootLogin" /etc/ssh/
tar -czvf ~/lab/backup/docs.tar.gz -C ~/lab docs
tar -tzvf ~/lab/backup/docs.tar.gz
gzip ~/lab/docs/a.txt
gunzip ~/lab/docs/a.txt.gz
ln -s ~/lab/docs/a.txt ~/lab/soft
ln ~/lab/docs/a.txt ~/lab/hard
```

## Expected Result
Understand find, grep, tar, gzip, soft links and hard links.

## What I Learned
- Understand find, grep, tar, gzip, soft links and hard links.
- Practised reading command output and checking whether the expected result was achieved.


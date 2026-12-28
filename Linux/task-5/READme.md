# Task 2.5: User and Group Administration

**Level:** Basic

## Objective
Create and manage user accounts, group membership and password policies.

## Real-Time Scenario
As a Linux administrator, use these commands to practise user and group administration on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo adduser rahul
id rahul
grep rahul /etc/passwd
sudo usermod -aG developers rahul
groups rahul
sudo passwd rahul
sudo chage -d 0 rahul
sudo chage -l rahul
sudo usermod -L rahul
sudo passwd -S rahul
```

## Expected Result
Understand the account lifecycle and Linux user databases.

## What I Learned
- Understand the account lifecycle and Linux user databases.
- Practised reading command output and checking whether the expected result was achieved.


# Task 2.3: Permissions and Ownership

**Level:** Basic

## Objective
Manage access for a developers group and verify permissions for other users.

## Real-Time Scenario
As a Linux administrator, use these commands to practise permissions and ownership on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo groupadd developers
sudo useradd -m -G developers alice
sudo useradd -m -G developers bob
sudo useradd -m carol
sudo mkdir -p /srv/project
sudo chown alice:developers /srv/project
sudo chmod 775 /srv/project
ls -ld /srv/project
sudo -u bob touch /srv/project/bob.txt
sudo -u carol touch /srv/project/carol.txt
```

## Expected Result
Understand chmod, chown and numeric permissions.

## What I Learned
- Understand chmod, chown and numeric permissions.
- Practised reading command output and checking whether the expected result was achieved.

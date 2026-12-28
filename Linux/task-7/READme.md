# Task 2.7: Install, Update and Remove Packages

**Level:** Basic

## Objective
Install and manage packages using apt on Ubuntu or dnf on Amazon Linux.

## Real-Time Scenario
As a Linux administrator, use these commands to practise install, update and remove packages on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo apt update
sudo apt upgrade -y
apt search htop
apt show htop
sudo apt install -y htop curl nginx
apt list --installed | grep nginx
dpkg -L nginx | head
sudo apt remove -y htop
sudo apt purge -y nginx
sudo apt autoremove -y
```

## Expected Result
Understand repositories, dependencies, installation and removal.

## What I Learned
- Understand repositories, dependencies, installation and removal.
- Practised reading command output and checking whether the expected result was achieved.

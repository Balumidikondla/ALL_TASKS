# Task 2.6: Sudo Access and SSH Key Login

**Level:** Intermediate

## Objective
Configure key-based login and restricted sudo access for a DevOps user.

## Real-Time Scenario
As a Linux administrator, use these commands to practise sudo access and ssh key login on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
ssh-keygen -t ed25519
sudo adduser devuser
sudo mkdir -p /home/devuser/.ssh
sudo chown -R devuser:devuser /home/devuser/.ssh
sudo chmod 700 /home/devuser/.ssh
sudo chmod 600 /home/devuser/.ssh/authorized_keys
sudo visudo -f /etc/sudoers.d/devuser
sudo sshd -t
sudo systemctl reload ssh
```

**Configuration note:** Add your actual public key to `authorized_keys`; use `visudo` to allow only `/bin/systemctl restart nginx`. Test key login in a second session before disabling password SSH.

## Expected Result
Understand SSH public keys, least privilege and secure sudoers editing.

## What I Learned
- Understand SSH public keys, least privilege and secure sudoers editing.
- Practised reading command output and checking whether the expected result was achieved.

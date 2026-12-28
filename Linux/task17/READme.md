# Task 2.17: Share a Folder with NFS

**Level:** Advanced

## Objective
Export a directory on Server A and mount it from Server B.

## Real-Time Scenario
As a Linux administrator, use these commands to practise share a folder with nfs on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo apt install -y nfs-kernel-server
sudo mkdir -p /srv/share
sudo exportfs -ra
sudo systemctl restart nfs-kernel-server
sudo apt install -y nfs-common
showmount -e SERVER_A_IP
sudo mkdir -p /mnt/share
sudo mount -t nfs SERVER_A_IP:/srv/share /mnt/share
df -h /mnt/share
sudo umount /mnt/share
```

**Configuration note:** On Server A, add `/srv/share SERVER_B_IP(rw,sync,no_subtree_check)` to `/etc/exports`. Replace IP values with actual private addresses. Avoid `chmod 777` in production.

## Expected Result
Understand NFS exports, clients and shared storage.

## What I Learned
- Understand NFS exports, clients and shared storage.
- Practised reading command output and checking whether the expected result was achieved.

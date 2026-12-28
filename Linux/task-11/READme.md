# Task 2.11: Add a Disk, Make a Filesystem and Mount It

**Level:** Intermediate

## Objective
Partition a spare lab disk, format it and mount it persistently.

## Real-Time Scenario
As a Linux administrator, use these commands to practise add a disk, make a filesystem and mount it on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
lsblk
sudo fdisk -l
sudo fdisk /dev/sdb
sudo mkfs.ext4 /dev/sdb1
sudo mkdir -p /data
sudo mount /dev/sdb1 /data
df -h /data
sudo blkid /dev/sdb1
sudo mount -a
```

**Safety note:** `/dev/sdb` is an example only. Formatting destroys existing data. Use the real UUID in `/etc/fstab` and test with `mount -a`.

## Expected Result
Understand partitions, ext4, UUIDs and /etc/fstab.

## What I Learned
- Understand partitions, ext4, UUIDs and /etc/fstab.
- Practised reading command output and checking whether the expected result was achieved.

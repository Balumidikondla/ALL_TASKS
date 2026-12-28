# Task 2.12: LVM: Extend a Volume Without Downtime

**Level:** Advanced

## Objective
Create LVM storage and expand a logical volume online.

## Real-Time Scenario
As a Linux administrator, use these commands to practise lvm: extend a volume without downtime on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo apt install -y lvm2
sudo pvcreate /dev/sdb /dev/sdc
sudo vgcreate datavg /dev/sdb
sudo lvcreate -L 2G -n datalv datavg
sudo mkfs.ext4 /dev/datavg/datalv
pvs
vgs
lvs
sudo vgextend datavg /dev/sdc
sudo lvextend -r -L +2G /dev/datavg/datalv
df -h /data
```

**Safety note:** Use spare disks only, and mount the logical volume before extending it.

## Expected Result
Understand physical volumes, volume groups and logical volumes.

## What I Learned
- Understand physical volumes, volume groups and logical volumes.
- Practised reading command output and checking whether the expected result was achieved.


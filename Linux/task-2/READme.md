# Task 2.2: Files and Directories

**Level:** Basic

## Objective
Navigate the filesystem and create, copy, move, edit and delete files.

## Real-Time Scenario
As a Linux administrator, use these commands to practise files and directories on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
pwd
ls -la
mkdir -p ~/lab/{docs,logs,backup}
touch ~/lab/docs/a.txt ~/lab/docs/b.txt
ls -R ~/lab
cp ~/lab/docs/a.txt ~/lab/backup/
mv ~/lab/docs/b.txt ~/lab/docs/c.txt
echo "line one" > ~/lab/docs/a.txt
echo "line two" >> ~/lab/docs/a.txt
cat ~/lab/docs/a.txt
head -1 ~/lab/docs/a.txt
tail -1 ~/lab/docs/a.txt
wc -l ~/lab/docs/a.txt
```

## Expected Result
Understand paths and routine file management.

## What I Learned
- Understand paths and routine file management.
- Practised reading command output and checking whether the expected result was achieved.


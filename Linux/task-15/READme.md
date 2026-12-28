# Task 2.15: Networking and Firewall

**Level:** Intermediate

## Objective
Troubleshoot network connectivity and an application on port 8080.

## Real-Time Scenario
As a Linux administrator, use these commands to practise networking and firewall on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
ip a
ip route
cat /etc/resolv.conf
hostname -I
ping -c 3 8.8.8.8
dig google.com
curl -I https://www.google.com
python3 -m http.server 8080 --bind 127.0.0.1
ss -tulnp | grep 8080
curl -I http://localhost:8080
sudo ufw status
```

## Expected Result
Understand bind addresses, ports, DNS and firewall checks.

## What I Learned
- Understand bind addresses, ports, DNS and firewall checks.
- Practised reading command output and checking whether the expected result was achieved.

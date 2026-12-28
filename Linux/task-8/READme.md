# Task 2.8: Manage Services with systemctl

**Level:** Intermediate

## Objective
Start, enable and troubleshoot an nginx service.

## Real-Time Scenario
As a Linux administrator, use these commands to practise manage services with systemctl on a test server.

## Commands and Practice

> Run commands only on a lab machine. Check device names, usernames and paths before executing changes.

```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
systemctl status nginx
systemctl is-enabled nginx
sudo systemctl stop nginx
sudo systemctl start nginx
sudo systemctl reload nginx
sudo journalctl -u nginx -n 50 --no-pager
sudo nginx -t
sudo ss -tulnp | grep :80
curl -I http://localhost
```

## Expected Result
Understand service states, logs and configuration validation.

## What I Learned
- Understand service states, logs and configuration validation.
- Practised reading command output and checking whether the expected result was achieved.

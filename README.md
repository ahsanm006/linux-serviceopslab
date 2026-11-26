# Linux Service Operations Lab

I'm in the process of learning DevOps and doing projects related to it.

I took a Python webserver, turned it into a Linux service with systemd, broke it on purpose to lean how to find and fix problems. This was done on my Linux Mint (not on a VM); hence I only broke what I created.

## What I Built
A small webserver called 'webtest' that:
- servers a single 'index.html' page at 127.0.0.1:8000 (in my laptop)
- ran as normal user + root
- starts on systemboot; restart upon crashing

Service file is present in ['systemd/webtest.service']

webtest.service:
```ini
[Unit]
Description=Practice Python web server
After=network.target

[Service]
User=userrr100
WorkingDirectory=/home/userrr100/labs/webtest
ExecStart=/usr/bin/python3 -m http.server 8000 --bind 127.0.0.1
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

## What I Learned
**A 404 and "connection refused" are different problems.**
A 404 means the server is running and answered, but the file I asked for isn't there. "Connection refused" means nothing is listening on that port at all, so I should check whether the service is running before anything else.
 
**Active and enabled are two separate things.**
Active means it's running right now. Enabled means it will start at boot. A service can be one without the other.
 
**`0.0.0.0` and `127.0.0.1` are not the same.**
`0.0.0.0` listens on every network connection, so other devices on my Wi-Fi can reach it. `127.0.0.1` only listens on the laptop itself. For private tests I use `127.0.0.1`.
 
**A normal `kill` doesn't restart the service, but `kill -9` does.**
A normal `kill` politely asks the program to stop, and systemd treats that as intentional, so it stays stopped. `kill -9` ends it abruptly, systemd sees that as a crash, and `Restart=on-failure` brings it back. At first I thought the missing restart was a bug. It wasn't.
 
## Things that broke (and how I fixed them)
 
### 1. The missing space
 
**What I saw:** the service wouldn't start. `systemctl status webtest` showed `status=203/EXEC`, then a restart counter climbing, then "Start request repeated too quickly".
 
**What was wrong:** I had `/usr/bin/python3-m` instead of `/usr/bin/python3 -m`. The missing space meant systemd was looking for a program that doesn't exist. Code 203 means systemd couldn't run the command at all.
 
**How I fixed it:** added the space, then ran:
 
```bash
sudo systemctl daemon-reload
sudo systemctl reset-failed webtest
sudo systemctl start webtest
```
 
Then I checked it with `curl -I http://localhost:8000` and `ss -tlnp | grep 8000`.
 
### 2. The wrong working directory
 
**What I broke:** I changed `WorkingDirectory` to a folder that doesn't exist.
 
**What I saw:**
 
```
Active: failed (Result: exit-code)
(python3)[10966]: webtest.service: Changing to the requested working directory failed: No such file or directory
systemd[1]: webtest.service: Main process exited, code=exited, status=200/CHDIR
Nov 26 00:48:32 Ahsans-Notebook systemd[1]: webtest.service: Failed with result 'exit-code'
```
 
**How I found it:** from `systemctl status` and `journalctl` only, without opening the file first.
 
**How I fixed it:** put the correct path back, ran `daemon-reload`, `reset-failed` and `restart`, and confirmed with `curl`, `ss` and `status`.
 
## Proof it works
 
These lines are from `journalctl -u webtest`.
 
After I killed the process with `kill -9`, systemd restarted it within the same second:
 
```
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: webtest.service: Main process exited, code=killed, status=9/KILL
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: webtest.service: Failed with result 'signal'.
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: webtest.service: Scheduled restart job, restart counter is at 1.
Nov 25 00:39:06 Ahsans-Notebook systemd[1]: Started webtest.service - Practice Python web server.
```
 
After a normal `kill`, it was logged as a clean stop and did not restart:
 
```
Nov 25 00:37:24 Ahsans-Notebook systemd[1]: webtest.service: Deactivated successfully.
```
 
After I rebooted the laptop, the service started on its own without me typing anything:
 
```
-- Boot b272f2f1c048495aaa3fe3347012e52b --
Nov 26 00:12:56 Ahsans-Notebook systemd[1]: Started webtest.service - Practice Python web server.
```
 
## Runbook
 
This is what I'd follow if something goes wrong with `webtest`.
 
### Install
 
```bash
mkdir -p ~/labs/webtest
cd ~/labs/webtest
echo "hello" > index.html
 
sudo cp systemd/webtest.service /etc/systemd/system/webtest.service
sudo systemctl daemon-reload
sudo systemctl enable --now webtest
```
In the file, feel free to change the `User=` and `WorkingDirectory=` lines in the service file first.
 
### Health check
 
```bash
systemctl status webtest --no-pager
curl -I http://localhost:8000
ss -tlnp | grep 8000
```
 
Healthy looks like: `active (running)`, `HTTP/1.0 200 OK`, and `127.0.0.1:8000` listed.
 
### When something is wrong
 
| What I see | What it probably means | What I do |
|---|---|---|
| `curl` says connection refused | Nothing is listening on port 8000 | `systemctl status webtest`, then `journalctl -u webtest -n 20 --no-pager` |
| `status=203/EXEC` | systemd can't run the command, usually a typo or wrong path in `ExecStart` | Fix the line in the service file |
| `status=200/CHDIR` | The `WorkingDirectory` folder doesn't exist | Fix the path in the service file |
| "Start request repeated too quickly" | It failed several times in a row and systemd gave up | Fix the cause, then `reset-failed` |
| `curl` returns 404 | The server is fine, the file is missing | Check that `index.html` is in the working directory |
| Service stopped after a normal `kill` | Expected, a clean stop doesn't trigger a restart | `sudo systemctl start webtest` |
 
### Recovery
 
After any change to the service file:
 
```bash
sudo systemctl daemon-reload
sudo systemctl reset-failed webtest
sudo systemctl restart webtest
```
 
Then run the health check again.
 
## Commands I used
 
| Command | What it does |
|---|---|
| `curl -I URL` | Shows only the response headers |
| `ss -tlnp` | Lists ports that something is listening on |
| `systemctl status NAME` | Shows if a service is running, plus recent log lines |
| `systemctl enable NAME` | Makes a service start at boot |
| `systemctl is-enabled NAME` | Says whether it starts at boot |
| `journalctl -u NAME -n 20 --no-pager` | Shows the last 20 log lines for a service |
| `daemon-reload` | Makes systemd re-read service files |
| `reset-failed` | Clears the "failed" state so I can start again |
| `kill PID` / `kill -9 PID` | Politely stops a process / force-kills it |
 



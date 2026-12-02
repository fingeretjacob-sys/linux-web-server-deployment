# 06 - Nginx Troubleshooting

## Objective

The goal of this phase was to simulate a web server outage and troubleshoot it using the same systematic process that could be applied to a real Linux server.

Rather than immediately restarting Nginx, I intentionally verified the symptoms, checked the service, examined the listening ports, restored the service, and validated the recovery.

---

## Scenario

The simulated incident was:

> Users report that the website is unavailable.

Before the test, the environment was known to be healthy:

```text
Nginx configuration  → Valid
Nginx service        → Active
Nginx boot setting   → Enabled
TCP 80               → Listening
UFW HTTP rule        → Allowed
Website              → Reachable
```

This healthy baseline made it possible to compare the working and failed states.

---

## 1. Validate the Nginx Configuration

Before introducing the outage, I verified the Nginx configuration:

```bash
sudo nginx -t
```

The result was:

```text
syntax is ok
test is successful
```

This confirmed that the outage test would not involve an intentionally broken configuration.

---

## 2. Verify the Healthy Service State

I verified that Nginx was configured to start automatically:

```bash
systemctl is-enabled nginx
```

Result:

```text
enabled
```

I also checked its current state:

```bash
systemctl is-active nginx
```

Result:

```text
active
```

The distinction is important:

```text
is-enabled
     |
     +--- Should Nginx start automatically at boot?

is-active
     |
     +--- Is Nginx actually running right now?
```

---

## 3. Simulate the Outage

I intentionally stopped Nginx:

```bash
sudo systemctl stop nginx
```

This created a controlled service outage.

I then checked its state:

```bash
systemctl is-active nginx
```

Nginx reported:

```text
inactive
```

---

## 4. Verify the User-Facing Symptom

I attempted to reach the local website:

```bash
curl http://localhost
```

The request failed because there was no web server accepting connections on TCP port 80.

The website also became unavailable from the Windows client.

This reproduced the simulated incident:

```text
User
 |
 v
Website unavailable
```

---

## 5. Check the Service

I inspected the Nginx service:

```bash
systemctl status nginx --no-pager
```

The service was not active.

This identified the first major indicator of the problem.

Instead of immediately assuming that networking or the firewall was responsible, the service status showed that Nginx itself was stopped.

---

## 6. Check TCP Port 80

I then checked whether any process was listening on HTTP port 80:

```bash
sudo ss -tulpn | grep :80
```

The command returned no Nginx listener.

This supported the service-status finding:

```text
Nginx inactive
       +
Nothing listening on TCP 80
       =
HTTP service unavailable
```

Using both checks provided stronger evidence than relying on one command alone.

---

## 7. Restore Nginx

After identifying the cause of the outage, I started Nginx:

```bash
sudo systemctl start nginx
```

I verified the service again:

```bash
systemctl is-active nginx
```

Result:

```text
active
```

---

## 8. Verify TCP Port 80 After Recovery

I checked the listening sockets again:

```bash
sudo ss -tulpn | grep :80
```

Nginx was once again listening on:

```text
0.0.0.0:80
[::]:80
```

This confirmed that the HTTP service had returned.

---

## 9. Validate HTTP

Instead of only checking that the process was running, I performed an HTTP request:

```bash
curl -I http://localhost
```

The response included:

```text
HTTP/1.1 200 OK
Server: nginx
```

This confirmed that:

1. Nginx was running.
2. Port 80 was listening.
3. Nginx was responding to HTTP requests.
4. The web service had recovered.

The website was also successfully accessed again from the Windows client.

---

## 10. Review the Service Logs

After restoring the service, I reviewed Nginx-related systemd events:

```bash
sudo journalctl -u nginx --since "10 minutes ago" --no-pager
```

This provided a chronological view of the service activity surrounding the outage and recovery.

`journalctl` is useful because it provides systemd-managed service events separate from the HTTP requests stored in Nginx's own access log.

---

# Incident Report

## Incident

Nginx Web Service Unavailable

## Symptom

The hosted website could not be accessed from either the Ubuntu server or the Windows client.

## Investigation

The following checks were performed:

```bash
systemctl status nginx --no-pager

systemctl is-active nginx

sudo ss -tulpn | grep :80

curl http://localhost
```

## Findings

Nginx was inactive.

No process was listening on TCP port 80.

Because the service itself was stopped, the problem was isolated to the application/service layer rather than initially treating it as a firewall or network issue.

## Root Cause

The Nginx systemd service had been intentionally stopped as part of the controlled troubleshooting exercise.

## Resolution

The service was restored using:

```bash
sudo systemctl start nginx
```

## Validation

Recovery was validated using:

```bash
systemctl is-active nginx

sudo ss -tulpn | grep :80

curl -I http://localhost
```

The final HTTP test returned:

```text
HTTP/1.1 200 OK
```

The website was also reachable again from the Windows client.

---

## Troubleshooting Methodology

The exercise followed this sequence:

```text
Website unavailable
        |
        v
Check service status
        |
        v
Nginx inactive
        |
        v
Check listening ports
        |
        v
TCP 80 not listening
        |
        v
Start Nginx
        |
        v
Verify service active
        |
        v
Verify TCP 80 listening
        |
        v
Test HTTP response
        |
        v
HTTP 200 OK
        |
        v
Review logs
```

This approach helped isolate the failure instead of making unrelated configuration changes.

---

## Key Commands

```bash
sudo nginx -t

systemctl is-enabled nginx

systemctl is-active nginx

sudo systemctl stop nginx

systemctl status nginx --no-pager

sudo ss -tulpn | grep :80

curl http://localhost

sudo systemctl start nginx

curl -I http://localhost

sudo journalctl -u nginx --since "10 minutes ago" --no-pager
```

---

## What I Learned

This exercise reinforced the importance of troubleshooting from evidence instead of immediately changing configurations.

A website being unavailable does not automatically mean there is a network problem. The failure could exist at several layers:

```text
Client
   |
Network
   |
Firewall
   |
TCP Port
   |
systemd Service
   |
Nginx
   |
Website Files
```

By checking the service state and listening sockets first, I was able to quickly determine that Nginx itself was not running.

I also learned the importance of validating a fix at multiple levels. Starting the service alone was not considered sufficient proof of recovery.

The resolution was verified through:

```text
Service state    → active

Port state       → TCP 80 listening

Application test → HTTP 200 OK

Client test      → Website accessible
```

This provides a repeatable troubleshooting process that can be applied to other Linux services beyond Nginx.

---

# Lab Completion

At the completion of this project, the server had:

- Ubuntu 24.04 LTS
- Working VMware NAT networking
- OpenSSH remote administration
- Nginx web server
- Custom static website
- UFW firewall
- TCP 22 allowed for SSH
- TCP 80 allowed for HTTP
- Default-deny incoming firewall policy
- Validated Linux file permissions
- Nginx access and error logging
- systemd service management
- Documented troubleshooting and recovery procedures

The project demonstrated the complete lifecycle of deploying and administering a basic Linux web service:

```text
Prepare
   ↓
Deploy
   ↓
Secure
   ↓
Validate
   ↓
Monitor
   ↓
Troubleshoot
   ↓
Recover
   ↓
Document
```
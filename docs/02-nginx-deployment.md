# 02 - Nginx Deployment

## Objective

The goal of this phase was to deploy an Nginx web server on the Ubuntu virtual machine, confirm that the service was running correctly, and verify that the website was reachable from both the Ubuntu server and the Windows host.

## Environment

| Component | Configuration |
|---|---|
| Server Operating System | Ubuntu 24.04.5 LTS |
| Web Server | Nginx 1.24.0 |
| Virtualization Platform | VMware |
| Server Network Interface | ens33 |
| Server IP During Lab | 192.168.50.130 |
| Web Protocol | HTTP |
| Listening Port | TCP 80 |
| Web Root | `/var/www/html` |

> The server IP address was assigned dynamically through DHCP and may change between VM sessions.

---

## 1. Update the Package Index

Before validating or installing Nginx, I refreshed Ubuntu's local package index:

```bash
sudo apt update
```

The package repositories were reached successfully, confirming that the server had working internet connectivity and DNS resolution.

The system reported that package upgrades were available. However, a full system upgrade was not required to complete the web server deployment.

---

## 2. Install Nginx

I installed Nginx using Ubuntu's APT package manager:

```bash
sudo apt install nginx -y
```

The system reported that Nginx was already installed and was the newest available version for the configured Ubuntu repositories:

```text
nginx is already the newest version
```

This indicated that the package did not need to be reinstalled.

---

## 3. Verify the Nginx Service

I checked the service using:

```bash
systemctl status nginx --no-pager
```

The service reported:

```text
Loaded: loaded
Active: active (running)
```

The service was also enabled, meaning it was configured to start during system boot.

I verified that separately with:

```bash
systemctl is-enabled nginx
```

Result:

```text
enabled
```

I then verified its current state:

```bash
systemctl is-active nginx
```

Result:

```text
active
```

These commands confirmed two different conditions:

- `is-enabled` confirmed that Nginx was configured to start automatically.
- `is-active` confirmed that Nginx was running at the time of the test.

---

## 4. Validate the Nginx Configuration

Before making further changes, I tested the Nginx configuration:

```bash
sudo nginx -t
```

Result:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

This confirmed that the configuration contained no detected syntax errors.

Testing the configuration before restarting or reloading Nginx reduces the risk of taking a working website offline because of an invalid configuration change.

---

## 5. Verify TCP Port 80

I checked whether Nginx was listening for HTTP connections:

```bash
sudo ss -tulpn | grep :80
```

The output showed Nginx listening on TCP port 80:

```text
0.0.0.0:80
[::]:80
```

This confirmed that Nginx was listening on:

- All available IPv4 interfaces
- All available IPv6 interfaces

The service was therefore not limited to localhost connections.

---

## 6. Test the Default Website Locally

I tested the web server directly from the Ubuntu VM:

```bash
curl http://localhost
```

The command returned the HTML for the default Nginx welcome page.

This confirmed that:

1. Nginx was running.
2. Nginx accepted HTTP requests on port 80.
3. The server could retrieve content from its local web root.
4. The default site configuration was functioning.

This test only verified the local path:

```text
Ubuntu Server
      |
      v
localhost:80
      |
      v
Nginx
      |
      v
Default Website
```

A separate remote-client test was still needed.

---

## 7. Test the Website From the Windows Host

From a browser on the Windows host, I navigated to the Ubuntu server's lab IP address:

```text
http://192.168.50.130
```

The default Nginx welcome page loaded successfully.

This test validated the complete connection path:

```text
Windows Browser
      |
      | HTTP over TCP 80
      v
VMware NAT Network
      |
      v
Ubuntu ens33 Interface
      |
      v
Nginx
      |
      v
Default Website
```

This confirmed that the site was reachable from outside the Ubuntu VM.

---

## 8. Back Up the Default Site

Before replacing the default Nginx page, I created a backup:

```bash
sudo cp \
    /var/www/html/index.nginx-debian.html \
    /var/www/html/index.nginx-debian.html.bak
```

Creating a backup provided a simple rollback option if the custom page did not work as expected.

---

## 9. Deploy a Custom Website

I created a custom page in the Nginx web root:

```bash
sudo nano /var/www/html/index.html
```

The page contained basic information about the lab:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jacob's Linux Server Lab</title>
</head>

<body>

    <h1>Linux Web Server Deployment</h1>

    <h2>Jacob Fingeret</h2>

    <p>
        This website is hosted on an Ubuntu Linux server
        running Nginx inside a VMware virtual machine.
    </p>

    <h3>Technologies</h3>

    <ul>
        <li>Ubuntu Linux</li>
        <li>Nginx</li>
        <li>OpenSSH</li>
        <li>UFW Firewall</li>
        <li>VMware</li>
    </ul>

    <h3>Server Status</h3>

    <p>Web server successfully deployed.</p>

</body>

</html>
```

The custom site was stored at:

```text
/var/www/html/index.html
```

---

## 10. Validate the Custom Page Locally

I tested the site again from the Ubuntu VM:

```bash
curl http://localhost
```

The response contained the new custom HTML, confirming that Nginx was serving `index.html`.

---

## 11. Validate the Custom Page From Windows

I opened the server address again from the Windows browser:

```text
http://192.168.50.130
```

The original browser session initially displayed the cached Nginx welcome page.

To separate a server-side problem from a browser-side caching problem, I opened the address in an incognito browser window.

The custom page loaded successfully.

### Finding

The server was serving the correct content. The original browser tab was displaying a cached copy of the previous page.

### Resolution

A fresh browser session was used to request the current version of the site.

This showed why testing from more than one client context can be useful when troubleshooting web content changes.

---

## Validation Summary

The Nginx deployment passed the following tests:

| Test | Result |
|---|---|
| Package available | Passed |
| Nginx service running | Passed |
| Nginx enabled at boot | Passed |
| Configuration syntax valid | Passed |
| TCP port 80 listening | Passed |
| Local HTTP request | Passed |
| Windows-to-Ubuntu HTTP request | Passed |
| Custom page served locally | Passed |
| Custom page served remotely | Passed |

---

## Key Commands

```bash
sudo apt update
sudo apt install nginx -y

systemctl status nginx --no-pager
systemctl is-enabled nginx
systemctl is-active nginx

sudo nginx -t
sudo ss -tulpn | grep :80

curl http://localhost

sudo cp \
    /var/www/html/index.nginx-debian.html \
    /var/www/html/index.nginx-debian.html.bak

sudo nano /var/www/html/index.html
```

---

## Troubleshooting Notes

### Browser Continued Displaying the Welcome Page

After deploying `index.html`, the Ubuntu `curl` test returned the custom site, but the original browser tab on Windows still displayed the Nginx welcome page.

Because the local test already returned the updated content, this suggested that Nginx was working and that the browser might be displaying cached content.

Opening the site in an incognito window displayed the custom page successfully.

This troubleshooting process separated the system into two areas:

```text
Server-side validation
        |
        +-- Nginx active
        +-- Port 80 listening
        +-- curl returned custom HTML

Client-side validation
        |
        +-- Original browser showed old content
        +-- Incognito browser showed current content
        +-- Cause identified as cached browser content
```

---

## What I Learned

This phase demonstrated that installing a package is only one part of deploying a web service.

A complete validation process should confirm:

1. The package is installed.
2. The systemd service is running.
3. The service is enabled at boot.
4. The configuration is valid.
5. The expected network port is listening.
6. The application responds locally.
7. A remote client can reach the application.
8. The intended content is being served.

I also learned that browser caching can make a successful website update appear unsuccessful. Comparing the output of `curl` with a fresh browser session helped determine that the issue was client-side rather than an Nginx configuration problem.

## Next Step

Continue to:

**03 - Firewall Configuration**

The next phase configures UFW with a default-deny incoming policy while explicitly allowing OpenSSH on TCP 22 and Nginx HTTP traffic on TCP 80.
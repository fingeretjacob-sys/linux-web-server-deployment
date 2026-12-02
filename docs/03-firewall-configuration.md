# 03 - Firewall Configuration

## Objective

The goal of this phase was to secure the Ubuntu web server using UFW (Uncomplicated Firewall) while maintaining access to the services required by the lab.

The server required two inbound services:

- SSH for remote administration on TCP port 22
- HTTP for the Nginx web server on TCP port 80

Rather than opening unnecessary ports, the firewall was configured using a default-deny approach for incoming traffic.

---

## Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Firewall | UFW |
| Remote Administration | OpenSSH |
| Web Server | Nginx |
| SSH Port | TCP 22 |
| HTTP Port | TCP 80 |
| HTTPS Port | Not enabled |
| Incoming Default Policy | Deny |
| Outgoing Default Policy | Allow |

---

## 1. Check the Initial Firewall State

Before making changes, I checked the current UFW configuration:

```bash
sudo ufw status verbose
```

The firewall reported:

```text
Status: inactive
```

At this point, I did not immediately enable UFW.

Because SSH was being used for server administration, enabling a firewall before defining an SSH rule could potentially prevent remote access to the server.

---

## 2. Allow OpenSSH

I first created a firewall rule allowing OpenSSH:

```bash
sudo ufw allow OpenSSH
```

UFW reported:

```text
Rules updated
Rules updated (v6)
```

This created rules for SSH traffic over IPv4 and IPv6.

The SSH rule corresponds to:

```text
TCP 22
```

This ensured that remote administration could continue after the firewall was enabled.

---

## 3. Review Available UFW Application Profiles

Ubuntu applications can provide predefined UFW profiles.

I reviewed the available profiles with:

```bash
sudo ufw app list
```

The system returned:

```text
Available applications:

CUPS
Nginx Full
Nginx HTTP
Nginx HTTPS
OpenSSH
```

Nginx provided three relevant profiles:

| Profile | Purpose |
|---|---|
| Nginx HTTP | Allows TCP 80 |
| Nginx HTTPS | Allows TCP 443 |
| Nginx Full | Allows TCP 80 and TCP 443 |

Because HTTPS had not yet been configured for this lab, I chose the more restrictive:

```text
Nginx HTTP
```

rather than opening both ports 80 and 443.

---

## 4. Allow HTTP Traffic

I added the Nginx HTTP rule:

```bash
sudo ufw allow 'Nginx HTTP'
```

UFW again reported:

```text
Rules updated
Rules updated (v6)
```

This allowed incoming HTTP connections to Nginx on:

```text
TCP 80
```

---

## 5. Verify Rules Before Enabling the Firewall

Before activating UFW, I reviewed the rules that had been added:

```bash
sudo ufw show added
```

The configuration showed:

```text
ufw allow OpenSSH
ufw allow 'Nginx HTTP'
```

This was an important validation step because it confirmed that both required services had exceptions before the default incoming firewall policy was enforced.

The intended configuration was now:

```text
Incoming Traffic
       |
       +---- TCP 22 ----> ALLOW ----> OpenSSH
       |
       +---- TCP 80 ----> ALLOW ----> Nginx
       |
       +---- Other ------> DENY
```

---

## 6. Enable UFW

After confirming that SSH and HTTP were explicitly allowed, I enabled the firewall:

```bash
sudo ufw enable
```

The system reported:

```text
Firewall is active and enabled on system startup
```

This also configured UFW to remain enabled after the server rebooted.

---

## 7. Validate the Active Firewall Configuration

I reviewed the final configuration:

```bash
sudo ufw status verbose
```

The firewall reported:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```

The allowed inbound services were:

```text
22/tcp (OpenSSH)           ALLOW IN    Anywhere
80/tcp (Nginx HTTP)        ALLOW IN    Anywhere

22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
80/tcp (Nginx HTTP (v6))   ALLOW IN    Anywhere (v6)
```

This confirmed that UFW was enforcing a default-deny incoming policy while allowing the services required by the web server.

---

## 8. Validate Nginx After Enabling the Firewall

After activating UFW, I confirmed that Nginx was still listening on TCP port 80:

```bash
sudo ss -tulpn | grep :80
```

The server showed listeners on:

```text
0.0.0.0:80
[::]:80
```

This indicated that Nginx was listening for HTTP connections over both IPv4 and IPv6.

---

## 9. Validate HTTP Access From Windows

I tested the web server again from the Windows host by accessing the Ubuntu VM's lab IP address over HTTP.

The custom Nginx website loaded successfully.

This verified the path:

```text
Windows Client
       |
       | HTTP / TCP 80
       v
VMware NAT Network
       |
       v
Ubuntu Server
       |
       v
UFW
       |
       | Nginx HTTP rule
       v
TCP 80
       |
       v
Nginx
       |
       v
Website
```

The successful test confirmed that UFW was filtering the server's inbound traffic without preventing legitimate HTTP access.

---

## Firewall Design

The resulting firewall configuration followed a simple least-access approach:

```text
                 Incoming Connections
                         |
                         v
                    UFW Firewall
                         |
              +----------+----------+
              |          |          |
              v          v          v
           TCP 22     TCP 80      Other
              |          |          |
            ALLOW      ALLOW       DENY
              |          |
              v          v
             SSH        Nginx
```

Only services required by the lab were exposed through the host firewall.

---

## Why HTTPS Was Not Opened

UFW provided the following option:

```text
Nginx Full
```

which would permit both:

```text
TCP 80
TCP 443
```

However, HTTPS had not yet been configured for this server.

Instead of opening a port simply because it might be used later, I allowed only:

```text
Nginx HTTP
```

This kept TCP 443 closed until an HTTPS service was actually configured.

---

## Key Commands

```bash
sudo ufw status verbose

sudo ufw allow OpenSSH

sudo ufw app list

sudo ufw allow 'Nginx HTTP'

sudo ufw show added

sudo ufw enable

sudo ufw status verbose

sudo ss -tulpn | grep :80
```

---

## Final Configuration

| Traffic | Port | Action | Purpose |
|---|---:|---|---|
| SSH | TCP 22 | Allow | Remote server administration |
| HTTP | TCP 80 | Allow | Nginx web traffic |
| HTTPS | TCP 443 | Not opened | HTTPS not yet configured |
| Other inbound traffic | Other | Deny | Reduce unnecessary exposure |
| Outbound traffic | Any | Allow | Normal server outbound communication |

---

## What I Learned

This phase demonstrated that firewall configuration should be performed carefully when administering a remote Linux server.

The order of operations mattered:

```text
Check Firewall State
        |
        v
Allow SSH
        |
        v
Allow HTTP
        |
        v
Verify Rules
        |
        v
Enable Firewall
        |
        v
Verify Active Rules
        |
        v
Test Application Access
```

Allowing SSH before enabling UFW reduced the risk of accidentally locking myself out of the server.

I also learned the value of opening only the ports that correspond to services currently being used. Although Nginx supports HTTPS and UFW provides an `Nginx Full` profile, TCP 443 was not required for this stage of the lab and therefore was not opened.

The final configuration provided a simple defense-in-depth layer in front of Nginx while maintaining the connectivity required for administration and web traffic.

## Next Step

Continue to:

**04 - File Permissions**

The next phase examines ownership and permissions within `/var/www/html` and explains how Nginx can read the website files without granting unnecessary write access.
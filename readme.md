# 🌐 Linux Web Server Deployment

A hands-on Linux administration project focused on deploying, securing, monitoring, and troubleshooting an Nginx web server running on Ubuntu Linux.

This lab was built using an Ubuntu 24.04 LTS virtual machine hosted in VMware. The project covers the full deployment lifecycle, including networking, SSH, Nginx, firewall configuration, Linux permissions, logging, and troubleshooting.

---

## 📌 Project Overview

The goal of this project was to deploy a functional Linux web server while practicing the administrative and troubleshooting skills required to operate a real server.

Rather than stopping after installing Nginx, the project includes:

- Linux network configuration and troubleshooting
- Nginx web server deployment
- Remote administration with OpenSSH
- UFW firewall configuration
- Custom website deployment
- Linux file ownership and permissions
- HTTP validation
- Nginx access and error logs
- systemd service management
- Controlled service outage and recovery
- Technical documentation

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu 24.04 LTS | Linux server operating system |
| Nginx | Web server |
| VMware | Virtualization platform |
| OpenSSH | Remote server administration |
| UFW | Host-based firewall |
| systemd | Service management |
| Bash | Linux command-line administration |
| Git | Version control |
| GitHub | Project documentation and source control |

---

## 🏗️ Architecture

```text
               Windows Client
                     |
             HTTP / SSH Traffic
                     |
                     v
              VMware NAT Network
                     |
                     v
          Ubuntu 24.04 LTS Server
                     |
              +------+------+
              |             |
              v             v
         UFW Firewall     OpenSSH
              |
       +------+------+
       |             |
   TCP 22         TCP 80
     SSH           HTTP
                     |
                     v
                   Nginx
                     |
                     v
             /var/www/html
                     |
                     v
               index.html
```

The Windows host communicates with the Ubuntu virtual machine through VMware's NAT network.

UFW restricts inbound connections while allowing the services required by the lab:

```text
TCP 22  → OpenSSH
TCP 80  → Nginx HTTP
```

Other inbound traffic is denied by default.

---

## 🚀 Deployment Process

### 1. Server Preparation

The Ubuntu VM was validated before deploying the web server.

Checks included:

```bash
hostname
cat /etc/os-release
ip addr
systemctl status ssh
```

During this phase, the VM initially had no network connectivity.

The network interface reported:

```text
NO-CARRIER
state DOWN
```

The issue was traced to the VMware NAT Service on the Windows host being stopped.

After restoring the VMware NAT Service, the interface transitioned to:

```text
UP,LOWER_UP
```

and successfully received an IPv4 address through DHCP.

Connectivity was validated with:

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

📖 [Server Setup Documentation](docs/01-server-setup.md)

---

### 2. Nginx Deployment

Nginx was deployed and validated using:

```bash
sudo apt update
sudo apt install nginx -y

systemctl status nginx --no-pager
sudo nginx -t

sudo ss -tulpn | grep :80
```

The server was confirmed to be listening for HTTP connections on TCP port 80.

Local connectivity was tested using:

```bash
curl http://localhost
```

The website was then accessed from the Windows host, verifying communication across the VMware network.

The default Nginx content was replaced with a custom HTML page hosted from:

```text
/var/www/html/index.html
```

📖 [Nginx Deployment Documentation](docs/02-nginx-deployment.md)

---

### 3. Firewall Configuration

UFW was configured using a default-deny approach for incoming connections.

Before enabling the firewall, the required services were explicitly allowed:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx HTTP'
```

The rules were verified before activation:

```bash
sudo ufw show added
```

UFW was then enabled:

```bash
sudo ufw enable
```

The resulting configuration allowed:

```text
TCP 22 → SSH
TCP 80 → HTTP
```

while denying other unsolicited inbound traffic.

HTTPS was not opened because TLS had not been configured for this stage of the lab.

📖 [Firewall Configuration Documentation](docs/03-firewall-configuration.md)

---

### 4. File Permissions

The permissions protecting the Nginx website were inspected using:

```bash
ls -lah /var/www/html/

namei -l /var/www/html/index.html
```

The website file used:

```text
-rw-r--r--
```

or:

```text
644
```

The parent directories used:

```text
755
```

These permissions allowed Nginx to read the website while avoiding unnecessary write permissions.

No `chmod 777` permissions were required.

📖 [File Permissions Documentation](docs/04-file-permissions.md)

---

### 5. Logging and Monitoring

Nginx access logs were reviewed using:

```bash
sudo tail /var/log/nginx/access.log
```

Requests from both localhost and the Windows browser were visible in the logs.

Successful webpage requests returned:

```text
HTTP 200
```

The browser also generated a request for:

```text
/favicon.ico
```

which returned:

```text
HTTP 404
```

because a favicon had not been configured.

Live HTTP activity can also be monitored using:

```bash
sudo tail -f /var/log/nginx/access.log
```

📖 [Logging Documentation](docs/05-logging.md)

---

### 6. Troubleshooting and Recovery

A controlled Nginx outage was created to practice Linux service troubleshooting.

Nginx was intentionally stopped:

```bash
sudo systemctl stop nginx
```

The failure was investigated using:

```bash
systemctl status nginx --no-pager

systemctl is-active nginx

sudo ss -tulpn | grep :80

curl http://localhost
```

The investigation confirmed:

```text
Nginx → Inactive

TCP 80 → No listening process

HTTP → Unavailable
```

The service was restored with:

```bash
sudo systemctl start nginx
```

Recovery was validated with:

```bash
systemctl is-active nginx

sudo ss -tulpn | grep :80

curl -I http://localhost
```

The final HTTP request returned:

```text
HTTP/1.
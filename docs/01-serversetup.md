# 01 - Ubuntu Server Setup

## Objective

The goal of this phase was to prepare an Ubuntu Linux virtual machine for use as a web server. This included validating the operating system, network configuration, SSH service, and internet connectivity before deploying Nginx.

## Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Virtualization | VMware |
| Server Hostname | jacob-VMware-Virtual-Platform |
| Network Interface | ens33 |
| Network Mode | NAT |
| Server IP During Lab | 192.168.50.130 |
| Remote Administration | OpenSSH |

> The IP address was assigned dynamically through DHCP and may change between VM sessions.

---

## 1. Verify the Operating System

I first confirmed the Linux distribution and version:

```bash
cat /etc/os-release
```

The system reported:

```text
Ubuntu 24.04.5 LTS
Version Codename: noble
```

I also verified the server hostname:

```bash
hostname
```

Result:

```text
jacob-VMware-Virtual-Platform
```

---

## 2. Verify the Network Interface

I inspected the system's network interfaces with:

```bash
ip addr
```

The primary virtual network interface was:

```text
ens33
```

Initially, the interface reported:

```text
NO-CARRIER
state DOWN
```

and did not have an IPv4 address.

This indicated that Ubuntu recognized the virtual network adapter, but the adapter did not currently have an active network link.

---

## 3. Troubleshoot VMware Networking

The VMware virtual machine was configured to use NAT networking, and the virtual network adapter was marked as connected.

Because the Ubuntu interface still reported `NO-CARRIER`, I investigated the networking components on the Windows host.

The VMware NAT Service was stopped.

After starting the VMware NAT Service, I checked the interface again:

```bash
ip addr show ens33
```

The interface changed to:

```text
<BROADCAST,MULTICAST,UP,LOWER_UP>
state UP
```

and received an IPv4 address through DHCP:

```text
192.168.50.130/24
```

This confirmed that the virtual network connection had been restored.

---

## 4. Verify Internet Connectivity

I tested basic IP connectivity using:

```bash
ping -c 4 8.8.8.8
```

The test completed successfully with:

```text
4 packets transmitted
4 received
0% packet loss
```

This confirmed that the Ubuntu server could reach an external IP address.

---

## 5. Verify DNS Resolution

Next, I tested connectivity using a hostname:

```bash
ping -c 4 google.com
```

The hostname successfully resolved to an IP address and responded to the ping requests.

This verified both:

- External network connectivity
- DNS name resolution

Using an IP test followed by a hostname test helped separate basic network connectivity from DNS functionality.

---

## 6. Verify SSH

I checked the OpenSSH server using:

```bash
systemctl status ssh --no-pager
```

The service reported:

```text
Active: active (running)
```

It was also configured to start automatically:

```text
Loaded: loaded
enabled
```

This confirmed that SSH was available for remote administration.

---

## Troubleshooting Summary

### Issue

The Ubuntu VM had no IPv4 address and the `ens33` interface displayed:

```text
NO-CARRIER
state DOWN
```

### Investigation

I verified:

1. Ubuntu recognized the `ens33` network interface.
2. The VMware network adapter was configured for NAT.
3. The virtual network adapter was configured as connected.
4. The VMware networking services on the Windows host.

### Root Cause

The VMware NAT Service on the host system was stopped.

### Resolution

The VMware NAT Service was started.

Afterward, `ens33` changed to:

```text
UP,LOWER_UP
```

and received an IPv4 address from DHCP.

### Validation

Connectivity was confirmed using:

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Both tests succeeded.

---

## Key Commands

```bash
hostname
cat /etc/os-release
ip addr
ip addr show ens33
systemctl status ssh --no-pager
ping -c 4 8.8.8.8
ping -c 4 google.com
```

---

## What I Learned

This setup demonstrated the importance of troubleshooting networking layer by layer rather than immediately changing the guest operating system configuration.

The `NO-CARRIER` status was a useful indicator that the problem existed below the IP configuration layer. Because the virtual NIC did not have an active link, changing DNS or DHCP settings inside Ubuntu would not have addressed the root cause.

The troubleshooting process followed this path:

```text
Ubuntu Network Interface
        |
        v
VMware Virtual NIC
        |
        v
VMware NAT Service
        |
        v
DHCP / IPv4 Address
        |
        v
Internet Connectivity
        |
        v
DNS Resolution
```

After restoring the VMware NAT service, the server regained network connectivity and was ready for the Nginx deployment phase.

## Next Step

Continue to:

**02 - Nginx Deployment**

The next phase installs and validates the Nginx web server, confirms that TCP port 80 is listening, and tests access from both the Ubuntu server and the Windows host.
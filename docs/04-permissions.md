# 04 - File Permissions

## Objective

The goal of this phase was to examine the ownership and permissions of the Nginx web root and understand how the web server can access website content without granting unnecessary write permissions.

Rather than changing permissions automatically, I first inspected the existing configuration and determined whether changes were actually necessary.

---

## Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Web Server | Nginx |
| Web Root | `/var/www/html` |
| Website File | `/var/www/html/index.html` |
| File Owner | root |
| File Group | root |

---

## 1. Inspect the Web Root

I examined the contents and permissions of the Nginx web directory:

```bash
ls -lah /var/www/html/
```

The directory contained:

```text
index.html
index.nginx-debian.html
index.nginx-debian.html.bak
```

The custom website had the following permissions:

```text
-rw-r--r-- root root index.html
```

This corresponds to permission mode:

```text
644
```

---

## 2. Understand the File Permissions

The permission string:

```text
-rw-r--r--
```

can be separated into three sections:

```text
rw-  r--  r--
 |    |    |
 |    |    +--- Others
 |    +-------- Group
 +------------- Owner
```

The resulting permissions are:

| Identity | Permissions |
|---|---|
| Owner (`root`) | Read + Write |
| Group (`root`) | Read |
| Others | Read |

The file therefore allows the root user to modify the website while allowing services such as Nginx to read the content.

---

## 3. Inspect the Entire Path

I used `namei` to inspect permissions through the complete directory path:

```bash
namei -l /var/www/html/index.html
```

The output showed:

```text
drwxr-xr-x root root /
drwxr-xr-x root root var
drwxr-xr-x root root www
drwxr-xr-x root root html
-rw-r--r-- root root index.html
```

The directories used:

```text
drwxr-xr-x
```

which corresponds to:

```text
755
```

---

## 4. Directory Permissions

For the directories:

```text
755
```

means:

| Identity | Permissions |
|---|---|
| Owner | Read + Write + Execute |
| Group | Read + Execute |
| Others | Read + Execute |

For directories, the execute permission allows a process to traverse the directory.

Nginx therefore has sufficient permissions to traverse:

```text
/
└── var
    └── www
        └── html
```

and read:

```text
index.html
```

---

## 5. Why I Did Not Use `chmod 777`

A common troubleshooting shortcut is:

```bash
sudo chmod 777 /var/www/html/index.html
```

I intentionally did not use this approach.

`777` would grant:

```text
Owner  → Read + Write + Execute
Group  → Read + Write + Execute
Others → Read + Write + Execute
```

This would provide far more access than a static website requires.

Because Nginx only needs to read the site's static content, the existing permissions were sufficient.

The configuration followed the principle:

> Grant the permissions required for the service to function without granting unnecessary write access.

---

## 6. Validate Website Access

After reviewing the existing permissions, I verified that the website continued to function:

```bash
curl http://localhost
```

The custom HTML page was returned successfully.

The site also remained accessible from the Windows client.

This confirmed that no permission modifications were required.

---

## Permission Model

The resulting access model was:

```text
root
 |
 | Read + Write
 v
index.html
 ^
 |
 | Read
 |
Nginx
```

The website content remained protected from unnecessary modification while still being readable by the web server.

---

## Key Commands

```bash
ls -lah /var/www/html/

namei -l /var/www/html/index.html

curl http://localhost
```

---

## What I Learned

This phase reinforced the importance of inspecting Linux permissions before modifying them.

When troubleshooting a web server, an access problem can involve several levels:

```text
Nginx Process
     |
     v
/var
     |
     v
/var/www
     |
     v
/var/www/html
     |
     v
index.html
```

The process must be able to traverse the required directories and read the website file.

Using `namei -l` provided an efficient way to inspect every component of the path instead of checking each directory individually.

Most importantly, I learned that solving a permission problem should not automatically mean granting broader permissions. The existing `755` directory permissions and `644` file permissions were already sufficient for this static Nginx deployment.

## Next Step

Continue to:

**05 - Logging and Monitoring**

The next phase examines Nginx access logs and demonstrates how HTTP requests from both Ubuntu and the Windows client appear in server logs.
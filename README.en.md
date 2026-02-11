# 🐳 Docker + VS Code Integration Guide

In a Windows environment,  
this is a basic guide to complete the full flow from  
**Docker Desktop install → WSL2 setup → VS Code integration → container run**.

> Purpose:  
> - Learn basic Docker usage  
> - Understand the VS Code + Docker integration flow  

---

## 📌 Table of Contents

- Docker Desktop installation and basic setup
- Understanding the WSL2-based Linux container environment
- VS Code and Docker integration
- Run a simple container (nginx)

---

## 🖥️ Development Environment

| Item | Details |
|---|---|
| OS | Windows 11 |
| CPU | Intel (amd64) |
| Docker | Docker Desktop |
| WSL | WSL2 (Ubuntu) |
| Editor | Visual Studio Code |

---

## 1️⃣ Install Docker Desktop

### 1. Download Docker
- https://www.docker.com/products/docker-desktop  
![Docker website](images/docker1.png)

- Download **Docker Desktop for Windows**
![Docker download](images/docker2.png)

### 2. Installation options
During installation, select the following options.

- ✔ **Use WSL 2 instead of Hyper-V (recommended)**
- ❌ Allow Windows Containers
- ✔ Add shortcut to desktop (optional)

---

### 3. Verify installation
After launching Docker Desktop, check that it is running normally.

- Check that the whale icon appears in the taskbar
- Check that Docker Desktop Dashboard shows the same state as the image

![Docker Desktop dashboard](images/docker4.png)

---

## 2️⃣ Verify WSL2 setup

After installing Docker Desktop, verify that WSL2 works properly.

```bash
wsl --install
wsl --list --verbose
```

![WSL2 screen](images/bash.png)

### 2. Enable WSL Integration
Turn on WSL integration in Docker Desktop.
![WSL usage screen](images/usewsl2.png)

- Settings -> Resources -> WSL Integration
- Enable the Ubuntu checkbox

![WSL Integration settings](images/ubuntu.png)

---

## 3️⃣ VS Code and Docker integration

### 1. Install VS Code extensions
Install the following extensions in VS Code.

- **Docker (Microsoft)**
- **Remote - WSL**

![VS Code extension install](images/dockerextension.png)
![VS Code extension install](images/remotewsl.png)

### 2. Verify Docker extension
If you see the Docker icon in the left sidebar of VS Code, it is working.

![Docker icon 확인](images/dockericon.png)

---

## 4️⃣ Run a simple container (nginx)

### 1. Run nginx image

```bash
docker run -d -p 8080:80 --name webserver nginx
```

![nginx container run](images/nginxdownload.png)

### 2. Check in a browser
Open the following address in your browser.

```
http://localhost:8080
```

If you see the default nginx page, it is successful.

![nginx access page](images/nginxpage.png)

### 3. Check container status

```bash
docker ps
```

![docker ps result](images/dockerps.png)

### 4. Stop and remove container (optional)

```bash
docker stop webserver
docker rm webserver
```
---

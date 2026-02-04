# How to install n8n locally on windows, mac & linux for FREE 
```
https://www.youtube.com/shorts/KDvM9rNAXNQ
```

![Image](1.PNG)
![Image](2.PNG)
![Image](3.PNG)
![Image](4.PNG)
![Image](5.PNG)

Nice choice 😄 n8n is *perfect* if you like automations without burning money.

Below is the **100% FREE way** to install **n8n locally** on **Windows, macOS, and Linux**. No cloud, no license, no credit card.

---

# 🧩 What is n8n (quick)?

* Open-source workflow automation
* Self-hosted = **free forever**
* Drag-and-drop flows (like Zapier, but no limits)

---

## 🟢 OPTION 1 (Recommended): Install using **Docker** (All OS)

This is the **easiest & safest** method.

### ✅ Step 1: Install Docker

Download & install:

* Windows / macOS → [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)
* Linux → `sudo apt install docker docker-compose -y`

Verify:

```bash
docker --version
```

---

### ✅ Step 2: Run n8n

```bash
docker run -it --rm \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Now open 👉 **[http://localhost:5678](http://localhost:5678)**

🎉 **DONE!**

> Your workflows are saved in `~/.n8n`

---

### 🔒 Optional (but recommended): Basic Auth

```bash
docker run -it --rm \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=secret123 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

---

## 🟡 OPTION 2: Install using **npm** (No Docker)

### Requirements

* Node.js **18+**
* npm

Check:

```bash
node -v
npm -v
```

---

### Windows / macOS / Linux

```bash
npm install n8n -g
```

Run:

```bash
n8n
```

Open 👉 **[http://localhost:5678](http://localhost:5678)**

---

## 🔵 OPTION 3: Windows ONLY (PowerShell + npm)

```powershell
npm install n8n -g
n8n
```

If PowerShell blocks execution:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## 🟣 OPTION 4: Linux (System Service – Advanced)

```bash
npm install n8n -g
export N8N_PORT=5678
export N8N_HOST=localhost
n8n
```

---

## 💾 Where Data Is Stored (Local & Free)

| Method | Location |
| ------ | -------- |
| Docker | `~/.n8n` |
| npm    | `~/.n8n` |

---

## 💰 Is it REALLY free?

✅ Yes, if:

* You run it locally
* Self-host
* Don’t use n8n cloud

❌ Paid only if:

* Using **n8n.cloud**
* Want managed hosting

---

## 🔥 Next cool things you can do

* WhatsApp automation
* Google Sheets → API sync
* Laravel / Django webhooks
* Flutter app → backend automation
* POS / billing / CRM workflows 😎

---

If you want:

* 🔗 **n8n + Laravel**
* 🔗 **n8n + Flutter**
* 🔗 **n8n + WhatsApp API**
* 🔗 **n8n + MySQL / PostgreSQL**

Just tell me what you want to automate 😉


-----


Ah, this is a **classic Docker + n8n permissions issue** 👍
Good news: it’s **not an n8n bug** and it’s easy to fix.

---

## ❌ What’s happening (simple explanation)

* n8n runs **inside Docker** as user `node`
* It tries to write the encryption key to
  `/home/node/.n8n/config`
* Your mounted folder **doesn’t have write permission**
* Result → `EACCES: permission denied`

---

## ✅ FIX 1 (BEST & CLEAN): Fix folder permissions on host

### 🔹 Step 1: Stop the container

Press **Ctrl + C** or stop it from Docker Desktop.

---

### 🔹 Step 2: Fix permissions (Linux / macOS / WSL)

Run this on your host machine:

```bash
mkdir -p ~/.n8n
chmod -R 777 ~/.n8n
```

(or safer, ownership-based fix)

```bash
sudo chown -R 1000:1000 ~/.n8n
```

> `1000` = `node` user inside the n8n container

---

### 🔹 Step 3: Run n8n again

```bash
docker run -it --rm \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

```bash
docker run -it --rm -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n
```

✅ **This will work.**

---

## ✅ FIX 2 (Windows Docker Desktop – VERY COMMON)

If you’re on **Windows** (Docker Desktop):

### 🔹 Option A: Use absolute path

```powershell
docker run -it --rm `
  -p 5678:5678 `
  -v C:\n8n:/home/node/.n8n `
  n8nio/n8n
```

```powershell
docker run -it --rm -p 5678:5678 -v C:\n8n:/home/node/.n8n n8nio/n8n
```

Then create folder manually:

```powershell
mkdir C:\n8n
```

---

### 🔹 Option B: Enable drive sharing

Docker Desktop →
**Settings → Resources → File Sharing**
✅ Enable your drive (`C:`)

Restart Docker Desktop.

---

## ✅ FIX 3 (Quick & Dirty – Not Recommended for Prod)

Run container as root:

```bash
docker run -it --rm \
  -u root \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

⚠️ Works instantly, but **less secure**.

---

## ✅ FIX 4 (PRO way): Docker Compose (Recommended Long-Term)

Create `docker-compose.yml`:

```yaml
version: "3"

services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    volumes:
      - ./n8n_data:/home/node/.n8n
    restart: always
```

Then:

```bash
mkdir n8n_data
chmod -R 777 n8n_data
docker compose up -d
```

---

## ✅ How to confirm it’s fixed

You should see:

```
n8n ready on http://localhost:5678
```

And **NO permission errors** 🚀

---

## 🧠 Why this error appears only first time

* n8n generates **encryption key once**
* Needs write access only at startup
* After key exists → smooth sailing

---

If you want, next I can help you with:

* 🔐 Persistent encryption key setup
* 🌍 Expose n8n via domain + HTTPS
* 🧩 n8n + Laravel / Flutter / WhatsApp
* 🏃 Run n8n as Windows service

Just say the word 😄

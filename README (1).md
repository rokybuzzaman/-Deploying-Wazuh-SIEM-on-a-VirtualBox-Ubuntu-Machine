<div align="center">

# 🛡️ Deploying Wazuh SIEM on a VirtualBox Ubuntu Machine

**Notes from setting up a single-node Wazuh stack — the errors I actually hit, and how I got past them.**

![Wazuh](https://img.shields.io/badge/Wazuh-4.7.x-1e6f60?style=flat-square&logo=wazuh)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?style=flat-square&logo=ubuntu)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-183A61?style=flat-square&logo=virtualbox)
![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

</div>

---

This is a walkthrough of getting the full **Wazuh SIEM stack** — 🧠 Manager, 🗂️ Indexer, and 📊 Dashboard — running on one Ubuntu virtual machine inside VirtualBox. Instead of a clean, idealized tutorial, this documents what actually broke along the way and the exact steps taken to resolve each issue.

> 💡 Stuck on something mid-install? Skip ahead to [🐛 Issues Encountered & Resolutions](#-issues-encountered--resolutions) — there's a good chance it's covered below.

---

## 📋 Setup Details

| 🔧 Item | 💻 Details |
|---|---|
| Virtualization tool | VirtualBox |
| Guest OS | Ubuntu |
| Disk allocated | 60 GB |
| Wazuh release | 4.7.x |
| Stack components | Manager, Indexer, Dashboard (single-node) |

---

## 📑 Contents

- [🚀 Setup Walkthrough](#-setup-walkthrough)
- [🐛 Issues Encountered & Resolutions](#-issues-encountered--resolutions)
- [🌐 Reaching the Dashboard](#-reaching-the-dashboard)
- [🔑 Signing In](#-signing-in)
- [💡 Key Takeaways](#-key-takeaways)
- [📂 Suggested Repo Layout](#-suggested-repo-layout)
- [🤝 Contributing](#-contributing)

---

## 🚀 Setup Walkthrough

### 1️⃣ Update the System First

```bash
sudo apt update && sudo apt upgrade -y
```

### 2️⃣ Grab the Prerequisite Packages

```bash
sudo apt install curl unzip apt-transport-https gnupg -y
```

### 3️⃣ Set Up a Swap File ⚠️ Don't Skip This

The Indexer component is heavy on memory, so creating swap space beforehand keeps the installer from crashing partway through.

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### 4️⃣ Run the Wazuh Installer

```bash
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
chmod +x wazuh-install.sh
sudo bash wazuh-install.sh -a
```

This one script sets up:

- ✅ Wazuh Manager
- ✅ Wazuh Indexer
- ✅ Wazuh Dashboard

⏱️ Expect it to run for **15–20 minutes**.

### 5️⃣ Hold On to Your Credentials

Once the installer finishes, it displays the dashboard login details on screen. Copy them somewhere safe right away — they're also saved inside `wazuh-install-files.tar` in the folder where you ran the script, in case you need to look them up again.

```
User: admin
Password: <generated password>
```

> 🚫 **Never push your actual password to GitHub.** Add `wazuh-install-files.tar` and any credential-bearing files to `.gitignore` before committing.

---

## 🐛 Issues Encountered & Resolutions

### 🔴 Issue 1: The Indexer Won't Start

**Error message:**
```
Failed to start wazuh-indexer. Start operation timed out
```

**🔍 What caused it:** The default JVM heap configuration demanded more RAM than the VM actually had available.

**✅ How it was resolved** — lower the JVM memory limits:

```bash
sudo nano /etc/wazuh-indexer/jvm.options
```

| Original | Changed to |
|---|---|
| `-Xms256m` | `-Xms1g` |
| `-Xmx2456m` | `-Xmx1g` |

Then restart and confirm it's running:

```bash
sudo systemctl restart wazuh-indexer
sudo systemctl status wazuh-indexer
```

✅ **You should see:** `active (running)`

---

### 🔴 Issue 2: Dashboard Won't Load in the Browser

**Error message:**
```
localhost refused to connect
ERR_CONNECTION_ABORTED
```

**🔍 What caused it:** The dashboard process was up, but it wasn't listening on an interface reachable from outside the VM.

**✅ How it was resolved:**

```bash
sudo nano /etc/wazuh-dashboard/opensearch_dashboards.yml
```

Update or add these lines:

```yaml
server.host: "0.0.0.0"
server.port: 5601
```

The SSL setting also needed changing (it was rejecting plain HTTP requests):

| Original | Changed to |
|---|---|
| `server.ssl.enabled: true` | `server.ssl.enabled: false` |

Restart the service and check it's listening:

```bash
sudo systemctl restart wazuh-dashboard
sudo ss -tulnp | grep 5601
```

✅ **You should see:** `0.0.0.0:5601`

> ⚠️ Turning off SSL is acceptable for a local lab environment, but make sure to **turn it back on before going to production**.

---

### 🔴 Issue 3: Host Machine Can't See the VM's Dashboard

**What happened:** Visiting `localhost` from the host machine didn't reach the dashboard running inside the VM.

**✅ How it was resolved:** Configure port forwarding through VirtualBox's network settings.

```
VirtualBox → Settings → Network → NAT → Port Forwarding

Host Port:  5601
Guest Port: 5601
```

---

## 🌐 Reaching the Dashboard

**🥇 Option 1 — through localhost** (once port forwarding is set up):

```
http://localhost:5601
```

**🥈 Option 2 — through the VM's own IP address:**

```bash
ip a
```

```
http://10.0.2.15:5601
```

---

## 🔑 Signing In

```
Username: admin
Password: <your generated password>
```

---

## 💡 Key Takeaways

- 🧠 **Set up swap before running the Wazuh installer.** On low-memory VMs, the Indexer will otherwise fail without much of an obvious warning.
- ⚙️ **Adjust the JVM heap size** in `jvm.options` to match what your machine can actually provide — the defaults assume more RAM than most lab VMs have.
- 🌐 In a virtualized setup, **binding the dashboard to the right interface** (`server.host`) and **forwarding the port in VirtualBox** are two separate steps — skip either one and the browser simply won't connect.

---

## 📂 Suggested Repo Layout

```
wazuh-siem-virtualbox-setup/
├── README.md
├── scripts/
│   └── wazuh-install.sh
├── configs/
│   ├── jvm.options.example
│   └── opensearch_dashboards.yml.example
└── screenshots/
    └── dashboard.png
```

---

## 🤝 Contributing

Ran into a different error while trying this on your own setup? Open an issue or send a PR — this guide works best when it keeps picking up real edge cases from real installs.

---

<div align="center">

Built with ☕ and a fair amount of trial and error.

</div>

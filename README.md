<div align="center">

# 🎮 Minecraft Java Edition - High-Performance LAN Server

![Minecraft](https://img.shields.io/badge/Minecraft-Java%20Edition-52b788?style=for-the-badge&logo=minecraft&logoColor=white)
![Java](https://img.shields.io/badge/Java-17%2B-ed2224?style=for-the-badge&logo=openjdk&logoColor=white)
![RAM](https://img.shields.io/badge/Allocated_RAM-6GB-3b82f6?style=for-the-badge&logo=ram&logoColor=white)
![Status](https://img.shields.io/badge/Status-Ready_to_Play-06b6d4?style=for-the-badge)

<p align="center">
  <b>A pre-configured, high-performance local multiplayer server for Minecraft Java Edition.</b><br>
  Includes pre-tuned memory allocation, whitelist security, and seamless LAN connection support.
</p>

---

</div>

## 🚀 Features

- ⚡ **Optimized Memory Allocation**: Pre-configured `start.bat` allocated with **6GB RAM (`-Xmx6G -Xms2G`)** for smooth, lag-free gameplay.
- 🛡️ **Built-in Whitelist Security**: Pre-configured whitelist protection to ensure only authorized players join.
- 🌐 **LAN & Non-Online Mode Ready**: Configured for seamless local multiplayer across home Wi-Fi/Ethernet routers.
- 💾 **Pre-generated World Data**: Instant start without long initial generation delays.

---

## 📁 Repository Structure

```tree
📦 MinecraftServer
 ├── 📜 README.md            # Modern documentation
 ├── ⚡ start.bat             # Server launcher script (6GB RAM allocation)
 ├── ⚙️ server.properties     # Core server configuration
 ├── ☕ server.jar            # Minecraft Java Server binary (1.20+)
 ├── 📜 eula.txt             # Mojang EULA agreement (Accepted)
 ├── 🔒 whitelist.json        # Allowed player list
 ├── 🚫 banned-ips.json       # Banned IP records
 ├── 🚫 banned-players.json   # Banned player records
 └── 🗺️ world/               # World save folder
```

---

## ⚡ Quick Start Guide

### 1️⃣ Launch the Server
Double-click `start.bat` in the project root directory.

```cmd
@echo off
title Minecraft Server
java -Xmx6G -Xms2G -jar server.jar nogui
```
> Wait until you see `Done (X.XXXs)! For help, type "help"` in the console window.

---

### 2️⃣ Find Your Local IPv4 Address
Open **Command Prompt** (`cmd`) and type:
```bash
ipconfig
```
Look for **IPv4 Address** under your active Wi-Fi or Ethernet adapter (e.g., `192.168.1.15`).

---

### 3️⃣ Connect Friends (Same Router / Wi-Fi)
Tell your friends to open **Minecraft Java Edition**:
1. Go to **Multiplayer** $\rightarrow$ **Direct Connection** (or **Add Server**).
2. Enter Server Address:
   ```text
   192.168.1.15:25565
   ```
   *(Replace `192.168.1.15` with YOUR actual IPv4 address)*.

---

## 🔐 Whitelist & Admin Controls

Since `online-mode=false` is enabled for local connectivity, use the **whitelist** to restrict access to trusted players:

| Console Command | Description | Example |
| :--- | :--- | :--- |
| `whitelist add <username>` | Add a player to the whitelist | `whitelist add Steve123` |
| `whitelist remove <username>` | Remove a player from the whitelist | `whitelist remove Alex456` |
| `whitelist reload` | Reload whitelist config immediately | `whitelist reload` |
| `op <username>` | Grant operator / admin permissions | `op Steve123` |
| `deop <username>` | Revoke operator permissions | `deop Steve123` |
| `stop` | Safely save world and stop server | `stop` |

> ⚠️ **IMPORTANT**: Always type `stop` in the console window to gracefully save world data before closing!

---

## ⚙️ Core Configuration (`server.properties`)

Key parameters pre-tuned in `server.properties`:

| Property | Value | Purpose |
| :--- | :--- | :--- |
| `server-port` | `25565` | Default Minecraft Server Port |
| `online-mode` | `false` | Enables local LAN connections |
| `white-list` | `true` | Restricts access to whitelist users |
| `max-players` | `20` | Max simultaneous connections |
| `difficulty` | `easy` | Default world difficulty |

---

## 🛠️ Troubleshooting & Firewall

<details>
<summary><b>🔥 Windows Defender Firewall Prompt</b></summary>

When launching `start.bat` for the first time, Windows Defender Firewall will ask for network permissions:
- ✅ Check **Private Networks (Home/Work)**
- ✅ Check **Public Networks**
- Click **Allow Access**.
</details>

<details>
<summary><b>⚡ Changing Memory (RAM) Allocation</b></summary>

If your PC has less than 16GB total system RAM, edit `start.bat` with Notepad and change `-Xmx6G` to `-Xmx4G`:
```cmd
java -Xmx4G -Xms2G -jar server.jar nogui
```
</details>

---

<div align="center">

<br>

Developed with ❤️ for seamless Minecraft LAN gaming.

</div>

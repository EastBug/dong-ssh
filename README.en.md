🌐 [English Version](README.en.md) | [中文版](README.md)

# 🐧 dong - SSH Host Manager Script for macOS Terminal

This is a Bash script designed specifically **for Mac users** to manage and quickly connect multiple SSH hosts.  
It requires **only the built-in macOS Terminal + ~/.ssh/config**, with no third-party software needed.  
Lightweight, stable, and reliable.  

Author: Liu Xuedong  
Email: 997177663@qq.com  

---

## ✨ Key Features
- **Native Terminal Experience**  
  No extra software required, works directly with macOS Terminal.  
- **Centralized Host Management**  
  Automatically parses the `~/.ssh/config` file, displaying remarks, expiration, monthly fee, and remaining days in a table.  
- **Expiration Reminder**  
  Yellow warning within 7 days before expiration, red if expired; supports “∞ Unlimited”.  
- **Keep-Alive Mechanism**  
  Built-in `ServerAliveInterval` settings keep SSH sessions alive on macOS.  
- **Quick Connect**  
  Enter the host ID or Host name to instantly SSH login, with “Connected successfully” message.  
- **Renew Tool**  
  Extend the expiration date by one month with a single command.  
- **Colorful Display**  
  Includes logo, table, and color highlighting for clarity.  
- **Multiple Aliases**  
  Rename the script file (e.g., `dong` / `zhangsan` / `lisi`), and the command prefix changes accordingly.  

---

## 📸 Demo

![Demo Screenshot](images/demo.png)

---

## 🔧 Installation

### 1. Place the Script
Put the script file (`dong`) in one of the following directories:  
- `/usr/local/bin/`  
- `~/bin/`  

Ensure the directory is included in your `$PATH`:  
```bash
chmod +x dong
mv dong /usr/local/bin/
```

Now you can use `dong` directly in the macOS Terminal.  

---

### 2. Configure SSH Hosts
The script relies on `~/.ssh/config`, the default macOS SSH config file.  

If it doesn’t exist, create it manually:  
```bash
mkdir -p ~/.ssh
touch ~/.ssh/config
chmod 600 ~/.ssh/config
```

---

## 📂 Config Template (with Keep-Alive)

```ssh-config
# NAS Server
Host nas
    HostName 192.168.3.11
    User root
    IdentityFile /Users/YouMac/ssh/rsa

# DongC10
Host dong-centos
    HostName 192.168.3.12
    User root
    IdentityFile /Users/YouMac/ssh/rsa

# Monthly Fee: 3000
# 20250601-20251030
# AliCloudHK
Host dong-hk
    HostName 1.2.3.4
    User root
    IdentityFile ~/.ssh/id_rsa

# Global keep-alive settings (prevent SSH timeout on macOS)
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 5
    TCPKeepAlive yes
```

Notes:  
- `# Monthly Fee: 3000` → Monthly cost  
- `# 20250601-20251030` → Start-Expire date (YYYYMMDD); can also use `∞ Unlimited`  
- `IdentityFile` → Supports private key authentication; can be omitted for password login  
- `Host *` → Global keep-alive so SSH sessions won’t drop  

---

## 🖥️ Usage

```bash
dong             # Show host summary
dong i           # Show detailed list
dong r 1         # Connect to host by ID
dong r dong-hk   # Connect to host by name
dong renew 1     # Extend expiration for host #1 by one month
dong ii          # Open ~/.ssh/config for editing
dong pwd         # Show script path
dong info        # Show help info
```

Examples:  
```bash
dong r 2       # Login to 192.168.3.12
lisi i         # If renamed to lisi, use lisi i instead
```

---

## 💻 macOS Support
- **macOS 10.15 Catalina ~ macOS 15 Sequoia**  
- Works with Terminal / iTerm2  
- No third-party SSH managers required  

---

## 🚀 Highlights
✅ Purely based on macOS native terminal  
✅ Keep-alive mechanism prevents disconnections  
✅ Supports remarks / rent / expiration / unlimited  
✅ Flexible aliases  
✅ One-command SSH / renew / list  

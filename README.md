# 🖥️ RustDesk Client Deployment & Auto-Configuration Script (Windows)

## What is RustDesk?

[RustDesk](https://rustdesk.com/) is a free and open-source remote desktop software written in Rust.  
It provides a secure, self-hosted alternative to TeamViewer or AnyDesk, allowing you to run your own relay and rendezvous servers for full control over your remote connections.

---

## About This Script

This PowerShell script automates the **deployment, installation, and configuration** of the RustDesk **Windows client**.  
It is intended for **system administrators**, **IT service providers**, or **enterprise environments** where many Windows machines need to be quickly enrolled into a self-hosted RustDesk server.

---

## ✨ Features

- 🔍 **Version check:** Detects an existing RustDesk installation and compares it to the required version.  
- ⬇️ **Automatic download & silent install:** Fetches and installs RustDesk unattended.  
- ⚙️ **Server configuration:** Automatically generates the correct `RustDesk2.toml` configuration files for both user and service contexts.  
- 🔑 **Access password setup:** Defines a local access password for unattended access.  
- 🧱 **Service handling:** Stops, installs, and restarts the RustDesk service as needed.  
- 🧾 **Logging:** Writes detailed logs to `C:\Temp\rustdesk_script.log` for troubleshooting.  
- 🧩 **Lightweight and portable:** Runs on any Windows system with PowerShell — no dependencies required.

---

## 🚀 What Problem Does It Solve?

Manual setup of RustDesk on multiple Windows devices can be repetitive and error-prone:

- Entering server IPs and keys by hand  
- Manually setting passwords  
- Running GUI installers on every machine  

This script eliminates those steps by performing a **fully automated client deployment** that connects each device to your RustDesk server instantly.

---

## ⚙️ How It Works (Overview)

1. Checks if RustDesk is already installed and compares the version.  
2. Downloads the specified RustDesk release from GitHub (default: `1.4.3`).  
3. Installs RustDesk silently using command-line parameters.  
4. Stops the RustDesk service to apply configuration changes.  
5. Creates new `RustDesk2.toml` files with your server details and key.  
6. Restarts the service and sets an access password.  
7. Validates setup via the latest RustDesk log entries.

---

## 🔧 Configuration

Before running the script, edit these placeholder values:

```powershell
$Server = 'YOUR_SERVER_IP_OR_DOMAIN_HERE'
$Key    = 'YOUR_SERVER_KEY_HERE'
$rustdeskKey = 'BASE64_KEY_HERE' #optional
$rustdeskPasswordPlain  = 'YourStrongPassword123!' #optional
```

---

📄 Logging

All operations are logged to:

C:\Temp\rustdesk_script.log


This file contains detailed information about installation and configuration status.

--- 

🖥️ Usage

Run PowerShell as Administrator.

Execute the script:
```powershell
powershell.exe -ExecutionPolicy Bypass -File .\rustdesk_deploy.ps1
```
Wait until completion — the RustDesk client will be installed, configured, and connected to your server.

---

🧱 Requirements

Windows 10 / 11 or Windows Server 2016+

Administrator privileges

Internet access to github.com (for downloading RustDesk)

--- 

🤝 Contributions

Contributions and improvements are welcome!
If you encounter issues or have ideas for enhancement, please open a GitHub Issue or Pull Request.

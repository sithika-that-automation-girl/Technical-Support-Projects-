# Network Troubleshooting & Reporting Script

A comprehensive **PowerShell script** designed to **diagnose, fix common network issues, and generate detailed network reports**. Ideal for IT support engineers, system administrators, or anyone who wants a quick way to troubleshoot network problems on Windows.

---

## Features

- Collects **network adapter information** and **IP configuration**
- Flushes **DNS cache**
- Resets **TCP/IP stack**
- Releases and renews **IP addresses**
- Performs **Ping and Tracert tests** to verify connectivity
- Collects **network statistics** (`netstat`)
- Checks **adapter status** and optionally restarts network adapters
- Generates a **timestamped report** on the desktop for review

---

## Requirement
- Windows OS (Windows 10 / 11 / Server)
- PowerShell (v5 or higher recommended)
- Administrator privileges (for network reset, adapter restart, and IP operations)

---

## Usage

1. **Download** or **clone** this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
Open PowerShell as Administrator.

Run the script:

powershell
Copy code
.\NetworkTroubleshoot.ps1
The script will generate a report on your desktop named:

Copy code
Network_Report_YYYYMMDD_HHMMSS.txt

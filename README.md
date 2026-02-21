# 🎥 RTSPBrute - Ultimate Hybrid CCTV Pentesting Framework

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/Platform-Termux%20%7C%20Linux-lightgrey.svg" alt="Platform">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

**RTSPBrute** is a blazing-fast, hybrid RTSP (Real-Time Streaming Protocol) pentesting framework. It combines the extreme port-scanning speed of `masscan` with a highly threaded Python bruteforcing engine. Designed specifically for security researchers, it automatically detects open streams, identifies camera models, bypasses authentication, and captures screenshots of vulnerable targets.

---

## ✨ Key Features

- **🚀 Hybrid Engine:** Uses `masscan` (C-based) for lightning-fast port 554 filtering, and Python for precision bruteforcing.
- **🤖 Network Auto-Discovery:** Automatically detects your active network interface (`wlan0`, etc.) and Router MAC address.
- **👁️ OS & Device Detection:** Sends raw `OPTIONS` requests to extract camera models and server realms (e.g., *Hikvision, Dahua, Realm: Login*).
- **🔓 Open Stream Detection:** Identifies cameras that are improperly configured and streaming without any password (Anonymous Access).
- **📸 Auto-Screenshot & HTML Gallery:** Automatically captures snapshots from vulnerable cameras and generates a beautiful, responsive HTML gallery.
- **💻 Pro Hacker UI:** Features an infinite scrolling dynamic table, live status updates, and real-time ETA using the `rich` library.
- **📱 Termux & Mobile Data Optimized:** Fully functional on Android via Termux with automatic fallbacks for cellular data scanning.

---

## 🛠️ Prerequisites

Before installing RTSPBrute, ensure your system meets the following requirements:
1. **Root Access:** Required for `masscan` to send raw SYN packets.
2. **Python 3.x:** Installed on your system.
3. **Masscan:** Must be installed and accessible.

---

## 📥 Installation (Termux / Kali Linux)

**Step 1:** Clone the repository to your local machine (Always clone in your `Home` directory in Termux to avoid permission issues).
```bash
cd ~
git clone [https://github.com/yourusername/RTSPBrute.git](https://github.com/yourusername/RTSPBrute.git)
cd RTSPBrute

Step 2: Ensure masscan is available in the bin folder
mkdir -p bin
# Copy masscan binary to this bin folder
cp /path/to/your/masscan bin/
chmod +x bin/masscan


Step 3: Install the tool and its dependencies using pip.
pip install .

🚀 Usage Guide
​RTSPBrute is highly customizable. You can run it against a single IP file or a massive IP range.

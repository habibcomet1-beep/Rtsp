# 🎥 RTSPBrute - Ultimate Hybrid CCTV Pentesting Framework

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue.svg" alt="Python Version">
  <img src="https://img.shields.io/badge/Platform-Termux%20%7C%20Linux-lightgrey.svg" alt="Platform">
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License">
</p>

**RTSPBrute** is a blazing-fast, hybrid RTSP (Real-Time Streaming Protocol) pentesting framework. It combines the extreme port-scanning speed of `masscan` with a highly threaded Python bruteforcing engine. Designed specifically for security researchers, it automatically detects open streams, identifies camera models, bypasses authentication, and captures screenshots of vulnerable targets.

---

## ✨ Key Features

* **🚀 Hybrid Engine:** Uses `masscan` (C-based) for lightning-fast port 554 filtering, and Python for precision bruteforcing.
* **🤖 Network Auto-Discovery:** Automatically detects your active network interface (`wlan0`, etc.) and Router MAC address.
* **👁️ OS & Device Detection:** Sends raw `OPTIONS` requests to extract camera models and server realms (e.g., *Hikvision, Dahua, Realm: Login*).
* **🔓 Open Stream Detection:** Identifies cameras that are improperly configured and streaming without any password (Anonymous Access).
* **📸 Auto-Screenshot & HTML Gallery:** Automatically captures snapshots from vulnerable cameras and generates a beautiful, responsive HTML gallery.
* **💻 Pro Hacker UI:** Features an infinite scrolling dynamic table, live status updates, and real-time ETA using the `rich` library.
* **📱 Termux & Mobile Data Optimized:** Fully functional on Android via Termux with automatic fallbacks for cellular data scanning.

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
```

**Step 2:** Ensure `masscan` is available in the `bin` folder.

```bash
mkdir -p bin
cp /path/to/your/masscan bin/
chmod +x bin/masscan
```

**Step 3:** Install the tool and its dependencies using `pip`.

```bash
pip install .
```

---

## 🚀 Usage Guide

RTSPBrute is highly customizable. You can run it against a single IP file or a massive IP range.

### Basic Syntax:

```bash
rtspbrute -t <target_file> [options]
```

### 🎯 Target Selection
* `-t, --targets`: Path to the text file containing a list of Target IPs.
* `--range`: Scan a specific IP range (e.g., `110.10.0.0/16`).

### ⚡ Scanning Options
* `-p, --ports`: Ports to scan (Default: `554`).
* `--rate`: Packet rate for Masscan (Default: `500`). Increase for faster scans if your network allows it.
* `--interface`: Force a specific network interface (e.g., `wlan0`, `eth0`).
* `--mac`: Force a specific Router MAC address (Format: `00:11:22:33:44:55`).

### ⚙️ Bruteforce & Threading Options
* `-bt, --brute-threads`: Number of concurrent threads for bruteforcing (Default: `50`).
* `-st, --screenshot-threads`: Number of threads for taking screenshots (Default: `5`).
* `-T, --timeout`: Socket connection timeout in seconds (Default: `3`).
* `-c, --credentials`: Path to a custom `credentials.txt` file.
* `-r, --routes`: Path to a custom `routes.txt` file.

---

## 📖 Practical Examples

**1. Standard Scan (Auto-detects Network):**
Scans IPs from `targets.txt`, filters port 554 at 500 kpps, and bruteforces active targets.

```bash
rtspbrute -t targets.txt
```

**2. Fast Scan with Custom Interface & MAC:**
Forces the tool to use a specific interface and router MAC (Recommended for Termux).

```bash
rtspbrute -t targets.txt --interface wlan0 --mac 94:46:96:f1:a8:92 --rate 1000 -bt 100
```

**3. Mobile Data / Cellular Scan (Masscan Bypass):**
If you are using Mobile Data (which blocks raw sockets), remove the interface and MAC tags. The tool will bypass Masscan and directly bruteforce the IPs using standard sockets.

```bash
rtspbrute -t targets.txt -bt 300 -st 1
```

---

## 📊 Output & Reports

Once the scan is complete, RTSPBrute automatically creates a timestamped folder inside the `reports/` directory.

Inside the report folder, you will find:
1. **`result.txt`**: A clean, detailed text log of all successful hits (IP, Model, RTSP Link, Credentials).
2. **`index.html`**: A visually stunning Dark-Themed Web Gallery containing screenshots of all vulnerable cameras along with clickable RTSP links.
3. **`pics/`**: A folder containing raw `.jpg` snapshot files.

---

## ⚠️ Disclaimer

**Educational Purposes Only!**
This tool was created for security researchers, penetration testers, and system administrators to audit their own networks. Do not use this tool on networks or devices you do not own or have explicit permission to test. The author is not responsible for any illegal use or damage caused by this framework.

---
<p align="center">
  <i>Developed with ❤️ by <a href="#">Habib</a> (Nabarup Photography & Event Management)</i>
</p>

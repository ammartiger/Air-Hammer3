# Air-Hammer3

### Introduction
**Air-Hammer3** is an online brute-force attack tool designed for WPA Enterprise networks. This version is based on the original [Air-Hammer by Wh1t3Rh1n0](https://github.com/Wh1t3Rh1n0/air-hammer), updated for compatibility with modern Python environments and libraries.

While WPA Enterprise is often considered more secure than WPA-PSK, it presents a much larger attack surface due to multiple user credentials and human-chosen passwords. 

**Key Advantages:**
* **Client-less attacks:** No need for active users to be connected.
* **Larger attack surface:** Targets individual user accounts and common passwords.
* **Minimal hardware:** Runs on standard wireless interfaces.

---

## Installation & Setup

To avoid breaking system-level tools on Kali Linux, it is highly recommended to use a Python Virtual Environment.

### Step 1: Create the Virtual Environment
```bash
python3 -m venv venv
```

### Step 2: Activate the Environment
```bash
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```
---

## Usage
```bash
usage: Air-Hammer3.py -i interface -e SSID -u USERFILE [-P PASSWORD] [-p PASSFILE] [-s line] [-w OUTFILE] [-1] [-t seconds]

Perform an online, horizontal dictionary attack against a WPA Enterprise network.

options:
  -i interface  Wireless interface (default: None)
  -e SSID       SSID of the target network (default: None)
  -u USERFILE   Username wordlist (default: None)
  -P PASSWORD   Password to try on each username (default: None)
  -p PASSFILE   List of passwords to try for each username (default: None)
  -s line       Optional start line to resume attack. May not be used with a password list. (default: 0)
  -w OUTFILE    Save valid credentials to a CSV file (default: None)
  -1            Stop after the first set of valid credentials are found (default: False)
  -t seconds    Seconds to sleep between each connection attempt (default: 0.5)

```

**Disclaimer:** This tool is for educational and authorized security testing only. Unauthorized access to networks is illegal.

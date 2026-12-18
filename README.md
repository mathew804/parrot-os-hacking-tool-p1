<p align="center">
  <img src="banner.svg" alt="Kali & Parrot Tools Guide" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Parrot%20OS-15E0ED?style=for-the-badge&logo=linux&logoColor=black" alt="Parrot OS">
  <img src="https://img.shields.io/badge/Ethical%20Hacking-2ee59d?style=for-the-badge&logoColor=black" alt="Ethical Hacking">
  <img src="https://img.shields.io/badge/Education%20Only-orange?style=for-the-badge" alt="Education only">
</p>

<p align="center">
  A simple website listing popular security tools used in Kali Linux and Parrot OS, with install commands, basic examples and links to official guides.
</p>

<p align="center">
  <b>🌐 Website:</b> <a href="https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/">https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/</a>
</p>

<p align="center"><img src="divider.svg" alt="" width="100%" height="4"></p>

> ⚠️ **For education and authorized testing only.** Only test systems you own or have written permission to test.

## 🐉 1. Get Kali Linux or Parrot OS

| OS | Download | Docs |
|----|----------|------|
| Kali Linux | https://www.kali.org/get-kali/ | https://www.kali.org/docs/ |
| Parrot OS | https://parrotsec.org/download/ | https://parrotsec.org/docs/ |

Easiest way for beginners: install it in a virtual machine (VirtualBox or VMware) so your main system stays safe.

## 🔄 2. Update your system

```bash
sudo apt update && sudo apt upgrade -y
```

## 🛠️ 3. Install a tool

Most tools come pre-installed. If one is missing:

```bash
sudo apt install TOOL-NAME
```

Example:

```bash
sudo apt install nmap
```

## 📦 4. Install tool groups

```bash
# Kali
sudo apt install kali-tools-top10
sudo apt install kali-linux-default

# Parrot
sudo apt install parrot-tools-full
```

## 📚 5. Learn how to use each tool

Open the website above. Each tool has its install command, an example, and a "How to use" link to the official guide.

<details>
<summary><b>Click to see all tools covered</b></summary>

<br>

| Category | Tools |
|----------|-------|
| Information Gathering | nmap, theHarvester, recon-ng, enum4linux |
| Sniffing & Analysis | Wireshark, tcpdump, Bettercap |
| Web Application | Nikto, SQLmap, Burp Suite, Gobuster, ffuf, WPScan |
| Exploitation | Metasploit, SET |
| Wireless | Aircrack-ng |
| Passwords | John the Ripper, Hashcat, Hydra |
| Forensics | Autopsy |

</details>

## 🎯 6. Practice legally

- TryHackMe: https://tryhackme.com
- Hack The Box: https://www.hackthebox.com
- DVWA (practice site you run yourself): https://github.com/digininja/DVWA

## ➕ Add a new tool to the website

Open `index.html`, find the `TOOLS` array and copy one line, then change: `n` name, `c` category, `d` description, `i` install command, `e` example, `k` Kali page name, `u` how-to link.

<p align="center"><img src="divider.svg" alt="" width="100%" height="4"></p>

<p align="center"><sub>Learn ethical hacking · Practice in safe labs · Stay legal</sub></p>

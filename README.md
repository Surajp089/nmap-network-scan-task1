
# Task 1 – Nmap Network Scan

## Objective
Identify devices and open ports in the local network using Nmap and understand basic network exposure.

## Tools Used
- Nmap (TCP SYN Scan)
- Wireshark (Packet Analysis)
- Command Prompt

## Steps Performed
1. Installed Nmap and Wireshark
2. Found local IP range using `ipconfig` in Command Prompt
3. Ran TCP SYN scan: nmap -sS 10.110.225.191/24
4. Identified open ports and services
5. Used Wireshark to analyze SYN packets

## 📎 Files Included
- `scan_results.txt` — Nmap scan output
- `wireshark_scan.png` — Screenshot of SYN packet filter
- `nmap_capture.pcapng` — Optional packet capture file
- Task 1 Suraj.txt
- Other Screenshots

## 💡 Learnings
- TCP SYN scanning technique
- Understanding open ports and risks
- Basic use of Wireshark for packet inspection


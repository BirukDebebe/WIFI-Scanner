# WIFI-Scanner

Simple LAN ARP scanner using Scapy to discover hosts on a local subnet.

## What it does
- Prompts for an IPv4 address range in CIDR form (e.g. `192.168.1.0/24`).
- Validates the input with a simple regex.
- Sends ARP requests to the broadcast address for the supplied range and returns responsive hosts.

## Requirements
- Python 3.6+
- scapy

## Installation
1. Create & activate a virtual environment (recommended)
   - Windows:
     ```powershell
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - macOS / Linux:
     ```bash
     python -m venv .venv
     source .venv/bin/activate
     ```
2. Install dependency:
   ```bash
   pip install scapy
   ```

## Usage
1. Run the script:
   ```bash
   python lan-scan.py
   ```
2. When prompted, enter a CIDR range (example):
   ```
   192.168.1.0/24
   ```

The script will print ARP results returned by Scapy (IP and MAC of responsive hosts).

## Notes & warnings
- ARP scanning typically requires administrative/root privileges. Run the script with elevated permissions if needed.
- Use only on networks you own or have explicit permission to scan. Unauthorized scanning can be illegal and disruptive.
- This tool is intended for educational and legitimate network inventory/testing purposes.

## License
Use and modify freely for educational purposes. 


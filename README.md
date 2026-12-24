# Web Traffic Filtering with Suricata IDS/IPS

Academic laboratory project focused on configuring Suricata in inline IPS mode alongside Linux `iptables` (`NFQUEUE`) to detect and filter basic network reconnaissance and Layer 7 web traffic.

## Project Overview
* **Tools & Technologies:** Suricata IDS/IPS, Linux (Ubuntu Server, Kali Linux), `iptables` / `NFQUEUE`, Nmap, `curl`, Apache Benchmark (`ab`)
* **Objective:** Configure custom detection and blocking rules and observe how live network traffic is filtered in an isolated virtual lab environment.

## Simulated Attack Vectors (Kali Linux)
To validate the custom ruleset (`custom.rules`), the following scenarios were executed from a Kali Linux testing machine against the target web server:
* **ICMP Echo Request (Ping Probing):** Basic host-discovery sweep — *Blocked (`Drop`)*
* **TCP SYN Stealth Scan (`nmap -sS`):** Half-open port reconnaissance — *Detected (`Alert`)*
* **SQL Injection (`OR 1=1` via `curl`):** Layer 7 URI payload inspection — *Blocked (`Drop`)*
* **Local File Inclusion (`/etc/passwd` via `curl`):** Layer 7 directory traversal attempt — *Blocked (`Drop`)*
* **HTTP GET Flood (`ab`):** High-concurrency request spike to test rate-based thresholding and CPU load — *Detected (`Alert`)*

## Documentation
Full setup guide, test scenarios, and observations are available in the project report *(translated from the original Polish documentation)*:
* [View Project Documentation (PDF)](./Suricata_IDS_IPS_Technical_Documentation.pdf)
* [(PL) View Project Documentation (PDF)](./Dokumentacja_techniczna_projektu.pdf)

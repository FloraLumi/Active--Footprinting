# Active Footprinting

Active footprinting is a critical phase in the penetration testing process, where ethical hackers or cybersecurity professionals gather detailed information about a target system or network by directly interacting with it. Unlike passive footprinting, which relies on publicly available data, active footprinting involves making direct contact with the target’s systems, services, and infrastructure. This allows penetration testers to gain more specific insights into the target’s vulnerabilities, but it also carries a higher risk of detection.

## Attacker IP : `192.168.100.78`
## Victim IP : `192.168.100.89`

### 1. Active Host Discovery

Host Discovery is the process of identifying which systems on a network are alive before further scanning. Attackers use it to narrow targets efficiently, so defenders look for ping sweeps, TCP and UDP probes, and other broad reconnaissance from a single source or across many addresses.

   ```bash
   nmap -sn 192.168.100.89
   ```
   <img width="544" height="351" alt="image" src="https://github.com/user-attachments/assets/c0c9df74-089e-4b4c-ae1e-1ea00fdef436" />

   `192.168.100.89` from `Oracle VirtualBox Virtual NIC`
   - Purpose & Mechanism: nmap -sn sends host-discovery probes (such as ARP requests on a local LAN/host-only network) across the 192.168.100.0/24 subnet to identify live machines without scanning ports.
  - Target Identified: 192.168.100.89 (08:00:27:5E:10:C4, Oracle VirtualBox virtual NIC) responded as up with 0.00050s latency, confirming the target VM's IP address on the network.
   - Other Active Hosts Observed: Out of 256 IP addresses scanned in 3.33 seconds, 6 hosts were up—including 192.168.100.1 (dev.opt, Huawei Technologies), 192.168.100.78 (local scanning host), and 192.168.100.4, 192.168.100.38, and 192.168.100.50 on the same subnet.
  - Findings: Pinpointing 192.168.100.89 establishes the target host for follow-up active footprinting steps.

### 2. Port Scanning

Port scanning is one of the most fundamental techniques in active footprinting. It involves sending packets to a target system to identify which ports are open and accepting connections. These open ports reveal which services and applications are running on the target system.

   ```bash
   nmap -sS 192.168.100.89
   ```
   <img width="534" height="221" alt="Screenshot 2026-12-05 221600" src="https://github.com/user-attachments/assets/2a826a4f-2abb-4161-b797-92cbc5bb4759" />

- **Purpose & Mechanism:** `nmap -sS` performs a TCP SYN scan against `192.168.100.89` by sending SYN packets to target ports and analyzing the responses (`SYN/ACK` for open, `RST` for closed) without completing the full TCP three-way handshake.
- **Open Ports Identified:**
  - `21/tcp` (`ftp`): File Transfer Protocol service listening for connections.
  - `22/tcp` (`ssh`): Secure Shell remote administration service listening for connections.
  - `80/tcp` (`http`): Web server listening for HTTP traffic.
- **Closed Ports:** The remaining 997 scanned ports returned `reset` (`closed`), confirming no other standard top-1000 TCP services are exposed.
- **Findings:** Discovering ports `21`, `22`, and `80` maps the active network attack surface on `192.168.100.89` and directs subsequent banner grabbing and vulnerability checks toward these three services.

### 3. Banner Grabbing

Banner grabbing is the process of connecting to open ports and services on a target system to retrieve the identifying information or “banner” that the service provides. This banner often contains valuable details about the software or service running on that port

```bash
curl -I http://192.168.100.89/
```
<img width="367" height="192" alt="Screenshot 2026-12-05 212156" src="https://github.com/user-attachments/assets/d85f2272-3977-4eb1-9f4e-6bcb719377b8" />

-   Purpose & Mechanism: `curl -I` sends an HTTP `HEAD` request to port `80` on `192.168.100.89` to inspect HTTP response headers without downloading the full page body.

-   Key Headers Observed:

    - `HTTP/1.1 200 OK`: Confirms the web service is reachable and responding normally.

    - `Server: Apache/2.4.18 (Ubuntu)`: Identifies the web server software, version (2.4.18), and underlying Linux distribution (Ubuntu).

    - `Last-Modified: Thu, 16 Nov 2017 16:53:57 GMT`: Indicates when the served content was last modified.

    - `Content-Length: 177` and `Content-Type: text/html`: Shows a small HTML response payload (177 bytes).

-   Finding : Exposing `Apache/2.4.18 (Ubuntu)` confirms the web stack and OS family on 192.168.100.89, guiding follow-up enumeration and vulnerability scanning.

### 4. Service Detection

The Service Detection system in Nmap identifies what application-level protocols and services are running on open ports discovered during the port scanning phase. This capability allows Nmap to determine whether a port is running HTTP, FTP, SSH, or numerous other services, as well as detailed information about specific versions, product names, and other service characteristics.

```bash
nmap -sV 192.168.100.89
```
<img width="762" height="256" alt="Screenshot 2026-12-05 211406" src="https://github.com/user-attachments/assets/d77cbc14-c599-462e-8f2d-904197277e2c" />

- Purpose & Mechanism: `nmap -sV` probes open TCP ports on `192.168.100.89` to identify the active service and extract software version banners.

- Services & Versions Identified:

   -  `21/tcp` (`ftp`): `ProFTPD 1.3.3c`

   -  `22/tcp` (`ssh`): `OpenSSH 7.2p2 Ubuntu 4ubuntu2.2` (Ubuntu Linux; protocol 2.0)

   -  `80/tcp` (`http`): `Apache httpd 2.4.18 ((Ubuntu))`

- Host & OS Clues: Confirms `192.168.100.89` is up (`0.00033s` latency) with MAC `08:00:27:5E:10:C4` (`Oracle VirtualBox virtual NIC`) and `Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel`.

- Findings: Identifying `ProFTPD 1.3.3c`, `OpenSSH 7.2p2`, and `Apache httpd 2.4.18` on Ubuntu provides concrete version details to check for known vulnerabilities and misconfigurations in follow-up enumeration and Nessus scanning

### 5. OS Fingerprinting

OS fingerprinting is the technique used to determine the operating system running on a target machine. By examining how the target system responds to various probes, penetration testers can accurately infer the operating system in use. OS fingerprinting is a critical technique because it helps testers tailor their attacks based on the specific vulnerabilities of the target OS.

```bash
sudo nmap -O 192.168.100.89
```
<img width="747" height="319" alt="Screenshot 2026-12-05 213407" src="https://github.com/user-attachments/assets/5a5d1cb5-6bc5-4e45-920b-f34ec6775eda" />

   - Purpose & Mechanism: sudo nmap -O sends TCP/IP stack probes to 192.168.100.89 and analyzes responses (such as TCP ISN predictability, window size, and IP options) to infer the operating system and kernel family.
     
   - Operating System Identified:
     
      -  Device Type: `general purpose`
        
      -  Running: `Linux 3.X|4.X`
        
      -  OS CPE: `cpe:/o:linux:linux_kernel:3` and `cpe:/o:linux:linux_kernel:4`
      
      -  OS Details: `Linux 3.2 - 4.14`, `Linux 3.8 - 3.16`
        
   - Network & Port Context: Confirms the host is up (0.0010s latency), 1 hop away (Network Distance: 1 hop), with MAC 08:00:27:5E:10:C4 (Oracle VirtualBox virtual NIC) and open ports 21/tcp (ftp), 22/tcp (ssh), and 80/tcp (http).
   
   - Finding: Confirming a Linux 3.x/4.x kernel directly on the local network segment guides targeted Linux service enumeration and Nessus vulnerability scanning.

### 6. Traceroute

Traceroute is a diagnostic tool used to track the path that data packets take from the tester’s machine to the target system. Traceroute works by sending packets with incrementally higher Time-to-Live (TTL) values, which are reduced by each router the packet passes through. Each router along the path responds to the packet, revealing its identity and location.

```bash
traceroute 192.168.100.89
```
<img width="621" height="86" alt="image" src="https://github.com/user-attachments/assets/4e8e61b1-775e-4f63-8e01-014c48c2a3aa" />

   - Purpose & Mechanism: Diagnostic tool used to track the path packets take from the tester's machine to `192.168.100.89` by sending `60 byte packets` (`30 hops max`) with incrementally higher Time-to-Live (`TTL`) values that decrease at each router along the path.

   - Output Observed:

      -  Hop `1` reaches `192.168.100.89` directly with round-trip times of `0.943 ms`, `0.660 ms`, and `0.656 ms`.

      -  No intermediate routers appear between the tester and the target, showing direct 1-hop connectivity.

   - Finding: Confirms direct 1-hop reachability to `192.168.100.89` with sub-millisecond latency before proceeding to SNMP enumeration and Nessus scanning

### 7. Vulnerability Scanning - Nessus

Vulnerability scanning tools can be used in the active footprinting phase to scan for known security flaws in the target’s systems. These tools compare the target’s services and software versions against a database of known vulnerabilities to identify weaknesses

1. Start the nessus service
   
```bash
sudo systemctl start nessusd
```
   <img width="271" height="42" alt="image" src="https://github.com/user-attachments/assets/14735acc-ba52-40fd-9ea8-70424c2c37dc" />

2. Go to Nessus website via
```bash
https://localhost:8834/
```
<img width="1280" height="910" alt="image" src="https://github.com/user-attachments/assets/c627ace9-5609-46db-adbf-f6cc5c286e87" />

3. Create new scan then make the target = `192.168.100.89` after that launch the scan
   <img width="1688" height="802" alt="image" src="https://github.com/user-attachments/assets/e385259c-5bf3-4b00-80e2-f2f3e1d31741" />


<img width="1706" height="800" alt="image" src="https://github.com/user-attachments/assets/7e475d58-5b61-45e7-aa3d-aca8e8c1404f" />

- **Purpose & Mechanism:** Runs a Nessus `Basic Network Scan` via `Local Scanner` (`CVSS v3.0`) against the target host (`Hosts 1`), reporting `22 Vulnerabilities`.
- **Key Findings Observed:**
  - **CRITICAL (`CVSS 10.0`):** `Canonical Ubuntu Linux SEoL (16.04.x)` (`General`, count `1`), aligning with the earlier Linux 3.x/4.x OS fingerprint.
  - **HIGH (`CVSS 8.8`):** `ProFTPD Compromised Source Packages Trojaned Distribution` (`FTP`, count `1`) on port `21/tcp`.
  - **MEDIUM (`CVSS 4.0`):** `ICMP Timestamp Request Remote Date Disclosure` (`General`, count `1`).
  - **MIXED / INFO:** Includes `Openbsd Openssh (Multiple Issues)` (`Misc.`, count `2`), `HTTP (Multiple Issues)` (`Web Servers`, count `3`), `Apache HTTP Server (Multiple Issues)` (`Web Servers`, count `2`), `SSH (Multiple Issues)` (`Misc.` and `Service detection`, count `2` each), `Nessus SYN scanner`, `Service Detection`, `Device Type`, and `Ethernet Card Manufacturer Detection`.
- **Finding :** Identifies critical and high-severity findings on the Ubuntu 16.04.x / FTP / SSH / HTTP target (`192.168.100.89`) for remediation.

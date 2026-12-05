# Active--Footprinting
## Attacker IP : `192.168.100.78`
## Victim IP : `192.168.100.89`

### 1. Active Host Discovery
   ```bash
   nmap -sn <target ip>
   ```
   <img width="544" height="351" alt="image" src="https://github.com/user-attachments/assets/c0c9df74-089e-4b4c-ae1e-1ea00fdef436" />

   `192.168.100.89` from `Oracle VirtualBox Virtual NIC`
   - Purpose & Mechanism: nmap -sn sends host-discovery probes (such as ARP requests on a local LAN/host-only network) across the 192.168.100.0/24 subnet to identify live machines without scanning ports.
  - Target Identified: 192.168.100.89 (08:00:27:5E:10:C4, Oracle VirtualBox virtual NIC) responded as up with 0.00050s latency, confirming the target VM's IP address on the network.
   - Other Active Hosts Observed: Out of 256 IP addresses scanned in 3.33 seconds, 6 hosts were up—including 192.168.100.1 (dev.opt, Huawei Technologies), 192.168.100.78 (local scanning host), and 192.168.100.4, 192.168.100.38, and 192.168.100.50 on the same subnet.
  - Finding & Next Step: Pinpointing 192.168.100.89 establishes the target host for follow-up active footprinting steps.

### 2.  

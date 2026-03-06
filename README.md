# WannaCry Ransomware: Dynamic & Behavioral Analysis Lab

## 📌 Objective
The goal of this project was to conduct a dynamic analysis of the WannaCry ransomware within a controlled, isolated sandbox environment. The focus was on observing network indicators, persistence mechanisms, and the malware's behavior under severe resource constraints.

## 🔬 Lab Environment & Tools
* **Hypervisor:** VirtualBox (Host-Only/NAT Network Configuration)
* **OS:** Windows 10 (FlareVM Installed)
* **Analysis Tools:** Wireshark, FakeNet-NG, Process Explorer, Task Manager, Command Prompt.

## 🚨 Key Findings & Behavioral Observations

### 1. Network Activity & The Kill-Switch
Upon execution, the malware immediately attempted to resolve specific, hardcoded, unregistered domain names.
* **Tool Used:** FakeNet-NG intercepted the DNS requests. 
* **Observation:** The malware checks these domains to see if it is in a sandbox environment. If a reply is received, the malware terminates its encryption process.

<img width="955" height="498" alt="fake-net_dns" src="https://github.com/user-attachments/assets/c3e32810-b85f-4d7c-ae57-af9999fc823d" />


### 2. Lateral Movement & SMB Scanning
WannaCry operates as a worm, attempting to spread to vulnerable machines on the same network.
* **Tool Used:** Wireshark
* **Observation:** Captured intense ARP request storms and continuous TCP SYN packets targeting **Port 445 (SMB)** across the local subnet `192.168.1.x`. This is the signature behavior of the EternalBlue exploit scanning phase.

<img width="889" height="547" alt="wireshark_arp" src="https://github.com/user-attachments/assets/b00e339e-682e-40d1-a49b-7dc7bacf076d" />
<img width="925" height="518" alt="wireshark_dns" src="https://github.com/user-attachments/assets/a8c0090d-2269-443e-8611-0a0fb2e0fd95" />



### 3. Process Injection & Resource Exhaustion
The malware attempts to drop its payload and install itself as a service to maintain persistence.
* **Observation:** The malicious service `mssecsvc.exe` caused CPU usage to spike to 100%. 
* **Troubleshooting Note:** The virtual machine was intentionally limited in disk space (~2.5 GB free). Because WannaCry creates encrypted copies of files before deleting the originals, the disk space was rapidly exhausted. This caused the main encryption module (`tasksche.exe`) to fail during the drop phase, resulting in `Side-by-Side configuration` errors and preventing the display of the ransom note UI.

<img width="653" height="470" alt="mss_100" src="https://github.com/user-attachments/assets/f67ca333-29e4-4e9d-91dd-28598caf3c24" />
<img width="652" height="466" alt="sysapp_100" src="https://github.com/user-attachments/assets/7c6391cb-e62d-47ac-8760-75e63b4d3619" />


## 💡 Conclusion
This lab demonstrated that malware analysis is not always about seeing the final payload execute. Observing the malware struggle against system constraints (like `No space left on device` errors) provided a deep understanding of its internal mechanics, file I/O operations, and network-spreading behavior. Catching these early indicators (DNS queries and SMB scanning) is crucial for Blue Team and SOC operations before the encryption phase begins.

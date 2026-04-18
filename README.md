# 🛡️ Snort-Based Intrusion Detection System (IDS)

##  Overview

This project implements and evaluates a **Snort-based Intrusion Detection System (IDS)** in a virtualized network environment.

The system detects multiple types of network attacks using **custom Snort rules** and real-time traffic analysis.

---

##  Objectives

* Configure Snort IDS in a virtual lab
* Develop custom rules for attack detection
* Simulate attacks using Kali Linux
* Evaluate detection performance

---

##  System Architecture

* **Attacker:** Kali Linux
* **Target/IDS:** Ubuntu with Snort
* **Network:** Internal (192.168.100.0/24)

---

##  Tools & Technologies

* Snort IDS
* Kali Linux
* Nmap
* hping3
* VirtualBox

---

##  Detected Attacks

| Attack Type | Tool Used  | Status     |
| ----------- | ---------- | ---------- |
| SYN Scan    | Nmap (-sS) | ✅ Detected |
| NULL Scan   | Nmap (-sN) | ✅ Detected |
| FIN Scan    | Nmap (-sF) | ✅ Detected |
| XMAS Scan   | Nmap (-sX) | ✅ Detected |
| ACK Scan    | Nmap (-sA) | ✅ Detected |
| ICMP Flood  | hping3     | ✅ Detected |
| Ping Sweep  | Nmap       | ✅ Detected |

---

##  Key Features

* Custom Snort rules for scan detection
* Threshold-based ICMP flood detection
* Real-time alert logging
* Experimental attack simulation

---

##  Results

* 100% detection of tested attack scenarios
* Effective identification of reconnaissance and DoS attacks
* Threshold tuning reduced alert noise

---

##  Screenshots
<img width="1280" height="800" alt="flood alert" src="https://github.com/user-attachments/assets/34119bf2-e2ad-43d3-8513-b206551d76f3" />
<img width="1920" height="831" alt="kali s_f s_x s_A" src="https://github.com/user-attachments/assets/1b25fa8b-a97c-4d67-9e01-d7503e8b7820" />


---

##  How to Run

1. Install Snort:

```bash
sudo apt install snort
```

2. Add custom rules:

```bash
sudo nano /etc/snort/rules/custom.rules
```

3. Run Snort:

```bash
sudo snort -A fast -i enp0s3 -c /etc/snort/snort.conf
```

4. Simulate attacks from Kali:

```bash
sudo nmap -sS <target>
sudo hping3 --icmp --flood <target>
```

---

##  Limitations

* Signature-based detection (cannot detect unknown attacks)
* Requires tuning to reduce false positives

---

##  Future Improvements

* Machine learning-based IDS
* Integration with SIEM systems
* Real-world deployment testing

---

## 👨‍💻 Author

Chibuzo Madumere
# snort-ids-intrusion-detection-system
Design and implementation of a Snort-based IDS with custom rule detection for network attacks in a virtualized environment.

<h1 align="center">PENETRATION TESTING REPORT</h1>

<div align="center">
  
**![Skill](https://img.shields.io/badge/Cybersecurity-red?logo=hackthebox&logocolor=white)**
**![Virtualbox](https://img.shields.io/badge/-Virtualbox_v7.2-blue?logo=virtualbox&logocolor=white)**
**![Kali](https://img.shields.io/badge/Kali_Linux_v2026.1-7C3AED?logo=kalilinux&logoColor=white)**
**![Network](https://img.shields.io/badge/Network-10.0.0.0%2F24-14b8a6)**
**![Pentest](https://img.shields.io/badge/Penetration_Testing-red?logo=kalilinux&logoColor=black)**
**![Skill](https://img.shields.io/badge/Virtualization-blue?logo=virtualbox&logocolor=white)**
**![Tool](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)**
**![NetworkWalks](https://img.shields.io/badge/NetworkWalks-b22222)**
**![Hacking](https://img.shields.io/badge/Ethical_Hacking-green?logo=kalilinux&logoColor=black)**
**![Skill](https://img.shields.io/badge/Skill-Footprinting_&_Network_Scanning-red?logo=linux&logoColor=blue)**
**![Chosen Mfonabasi](https://img.shields.io/badge/Chosen_Mfonabasi-red?logo=github&logocolor=white)**

</div>


---


<p align="center"><strong>Footprinting & Network Scanning Phases</strong></p>
<p align="center"><strong>W2-PM-FINAL | CYBERSECURITY | NETWORKWALKS</strong></p>

| | |
|---|---|
| **Pentester Name (Cybersecurity Professional)** | Chosen Mfonabasi |
| **Program/Batch** | B082-Networkwalks |
| **Date** | 17 August 2026 |
| **Modules completed** | • W2-PM1 (Multiple Kali Tools)<br>• W2-PM3 (Maltego Visual OSINT)<br>• W2-PM4 (theHarvester Passive Discovery)<br>• W2-PM5 (Zenmap Scanning) |
| **Client/Target** | 1. Networkwalks (secured written permission already) 2. My own local LAN Network |
| **Permission secured from client?** | Yes |
| **Phases covered** | Phase 1: Reconnaissance & Footprinting<br> Phase 2: Scanning & Network Discovery<br> Phase 3-5: In Progress |

---

## 1. Liability Disclaimer

I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purposes only.

## 2. Introduction

This report covers footprinting the networkwalks.com domain using six Kali Linux tools (W2-PM1), performing Google Dorking with GHDB (W2-PM2), visual OSINT mapping with Maltego (W2-PM3), passive harvesting with theHarvester (W2-PM4), and scanning my own local network with Zenmap (W2-PM5).

All commands were running in Kali Linux 2026.2. Every step below includes the exact command used, the result I observed, a screenshot as evidence, and a short note on why the finding matters from an attacker's point of view.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Operating systems used for reconnaissance and scanning activities. |
| WHOIS | Find domain registration details (owner, dates, name servers). |
| whatweb | Fingerprint web technologies (server, CMS, plugins, IP). |
| nslookup | Resolve the domain name to its IP address using DNS. |
| curl -I | Read the HTTP response headers of the website. |
| wafw00f | Detect whether a Web Application Firewall protects the site. |
| dnsrecon | Enumerate all DNS records (NS, MX, SPF, TXT, SRV). |
| Maltego | Visual OSINT and relationship mapping. |
| theHarvester | Passive Reconnaissance and OSINT collection. |
| Zenmap (Nmap GUI) | Scan the local subnet to find live hosts, IPs and MAC addresses. |
| Kali Linux CMD | Local IP and MAC address identification. |

## 4. Activities Performed

### 4.1 Footprinting & Reconnaissance

I performed reconnaissance against the networkwalks.com domain using six Kali Linux tools: WHOIS, WhatWeb, Nslookup, Curl, Wafw00f and DNSRecon. Each tool was used to collect a different type of information.

First, I used WHOIS to obtain publicly available domain registration information and identify the domain's name servers. The results provided information about the domain registration and hosting infrastructure.

I then used WhatWeb to identify technologies used by the website. The results identified WordPress 7.0.4 and WP Download Manager 3.3.58, along with other information exposed by the website.

Using Nslookup, I resolved the domain name to its IP address. The provided result identified 192.232.216.135.

I used Curl with the -I option to inspect the HTTP response headers. This provided additional information about the web application and exposed the WordPress REST API endpoint /wp-json/.

Next, I used Wafw00f to determine whether a Web Application Firewall was protecting the website. The result identified ModSecurity (SpiderLabs).

Finally, I used DNSRecon to enumerate DNS records. The results provided information relating to name servers, mail servers, SPF/TXT records, service records and DNS software information.

### 4.2 Maltego Visual OSINT
Using Maltego Graph 4.12.1, I performed visual entity mapping and relationship analysis:

Configured Maltego Data Hub transforms.
Ran email transforms against networkwalks.com to confirm domain contacts (info@networkwalks.com).

### 4.3 theHarvester Footprinting
Using theHarvester 4.10.1, I conducted passive subdomain and email discovery. Ran theHarvester -d networkwalks.com -l 1000 -b all. Discovering:

3 ASNs identified (AS13335 / Cloudflare, AS31898, AS46606)
2 public IPs: 172.67.xxx.xxx, 192.232.xxx.xxx (masked — Cloudflare / hosting provider range, full addresses in report)
1 public contact email: info@networkwalks.com
23 subdomain/host records (cpanel, webmail, autodiscover, mail, ftp, etc.)

### 4.4 Network Scanning with Zenmap

For the second activity, I used Zenmap to perform network discovery on my local network. The practical required me to identify my local IP address and subnet, discover live hosts, identify their IP and MAC addresses, and map the network topology.

I first used the Windows ipconfig command to identify my local IP address and LAN subnet. I then entered the subnet into Zenmap and selected Ping Scan to identify active hosts.

The example results provided in the practical identified four live hosts:
- 10.0.0.1
- 10.0.0.2
- 10.0.0.3
- 10.0.0.4

The results also included four MAC addresses.

After completing the scan, I opened the Topology section in Zenmap, enabled the legend and saved the network topology in PDF format as required by the practical task.

## 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

Risk level key: ● Critical ● Medium ● Low

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|---|
| 1 | Web technology information exposed | WhatWeb identified WordPress and WP Download Manager | Attackers may use exposed technology/version information to identify software requiring further security review | ● Medium |
| 2 | Server IP address identifiable | Nslookup resolved the domain to 192.232.216.135 | Provides information about the network location of the web service | ● Low |
| 3 | HTTP technical information exposed | Curl returned HTTP response headers and exposed /wp-json/ | May assist technology fingerprinting and further enumeration | ● Low |
| 4 | WAF technology identifiable | Wafw00f identified ModSecurity (SpiderLabs) | Reveals information about the web application's security architecture | ● Low |
| 5 | DNS infrastructure information exposed | DNSRecon identified DNS, mail and service-related records | DNS information can help build a broader infrastructure profile | ● Medium |
| 6 | Multiple live hosts visible on local network | Zenmap identified four live hosts in the example network | Unknown or unauthorized devices may potentially be present on a network | ● Medium |

The risks above are observations from the footprinting and scanning exercises, not confirmed vulnerabilities.

The practical exercises primarily involved information gathering and host discovery. No exploitation or vulnerability validation was performed as part of these two modules.

Therefore, the presence of information such as a software version, IP address or DNS record does not by itself mean that the system is vulnerable. Further authorized security testing would be required to confirm exploitability.

## 6. Recommendations

Based on the observations from these activities, I recommend the following security improvements:

- **Review publicly exposed technology information** — Organizations should regularly review what information about their web technologies, CMS and plugins is publicly visible.
- **Keep software updated** — CMS platforms, plugins and other web technologies should be regularly updated and reviewed against current security advisories.
- **Review HTTP headers** — HTTP response headers should be reviewed to determine whether unnecessary technical information is being exposed.
- **Review DNS records regularly** — DNS records should be checked periodically to ensure that only required information and services are publicly exposed.
- **Properly configure and monitor the WAF** — Keep the WAF (ModSecurity) enabled and tuned, since it already blocks naive attacks.
- **Perform regular internal network discovery** — Organizations should periodically scan their own networks to identify active devices.
- **Investigate unknown devices** — Any unexpected device discovered during network scanning should be investigated and verified.
- **Maintain network documentation** — Network topology and device information should be documented and updated regularly.
- **Perform security testing with authorization** — Reconnaissance and scanning should only be performed against systems and networks where appropriate authorization has been provided.

## 7. Conclusion

During Week 2 of my Cybersecurity & Ethical Hacking internship, I completed practical activities covering footprinting, reconnaissance and network scanning.

In the footprinting activity, I used six Kali Linux tools to collect information about the target domain. I learned how WHOIS can provide domain information, WhatWeb can identify web technologies, Nslookup can resolve domain names, Curl can inspect HTTP headers, Wafw00f can identify a WAF, and DNSRecon can enumerate DNS records.

In the network scanning activity, I used Zenmap to identify my local network configuration and discover active hosts. I also collected IP and MAC address information and created a network topology.

The exercises showed me that information gathering is an important part of cybersecurity. Even before attempting to exploit a system, a security professional can learn a significant amount about an environment by carefully analyzing publicly available information and network responses.

I also learned that technical findings should be documented clearly. A good cybersecurity report should explain what was performed, what was discovered, what the observation means, what risk it may create, and what can be done to reduce that risk.

Finally, I learned that reconnaissance and scanning must always be performed within an authorized scope. These activities were completed as part of the assigned educational cybersecurity lab.

## 8. Evidences Collected

whois networkwalks.com
<img width="1920" height="1080" alt="Screenshot_1-whois" src="https://github.com/user-attachments/assets/d7993bef-8a1c-40b9-9d67-2ea96b9a8373" />

---
whatweb networkwalks.com
<img width="1920" height="1080" alt="Screenshot_2-whatweb" src="https://github.com/user-attachments/assets/db229836-430c-4837-8eb8-b7675400df20" />

---
nslookup networkwalks.com
<img width="1920" height="1080" alt="Screenshot_3-nslookup" src="https://github.com/user-attachments/assets/328ba7f1-ee7e-45f3-8e5d-ab58ee201f10" />

---
curl -I https://networkwalks.com
<img width="1920" height="1080" alt="Screenshot_4-curl" src="https://github.com/user-attachments/assets/6b3244c7-4784-430a-b4d1-e1d0ef5455f6" />

---
wafw00f networkwalks.com
<img width="1920" height="922" alt="wafw00f" src="https://github.com/user-attachments/assets/7a1efbc0-ec41-49a9-ad81-36fa5b367fa5" />

---
dnsrecon -d networkwalks.com
<img width="1920" height="1080" alt="Screenshot_5-dnsrecon" src="https://github.com/user-attachments/assets/97df6a7f-9f9d-4480-93ce-5abe6226d736" />

---

<img width="1920" height="1080" alt="Screenshot_6-zenmap-scan" src="https://github.com/user-attachments/assets/a306ac75-8e67-4f0e-9abb-a464721b8b52" />

---

<img width="1920" height="1080" alt="Screenshot_7-zenmap" src="https://github.com/user-attachments/assets/15f11969-02b1-4edd-a013-f44f9ce05821" />

### Maltego Data Hub & Transform Hub Setup
Maltego Graph 4.12.1 setup with OSINT transforms and partner integrations.

<img width="1364" height="742" alt="Screenshot_9-maltego-data-hub" src="https://github.com/user-attachments/assets/48ff4f9e-dad2-4e90-84e8-851de95e1583" />

---

### Maltego Domain-to-Contact Linkage on networkwalks.com
Graph mapping associating networkwalks.com domain node with info@networkwalks.com contact.

<img width="1366" height="768" alt="Screenshot_10-maltego_networkwalks" src="https://github.com/user-attachments/assets/90c57000-e2b1-4648-8975-0a7b9478834f" />

---

### theHarvester Passive OSINT Evidence 
Subdomain Enumeration via Baidu Search Engine
Passive harvest of subdomains without generating direct traffic on the target.

<img width="1366" height="768" alt="Screenshot_11-theharvester-baidu-scan" src="https://github.com/user-attachments/assets/c2a595b0-9cc0-4923-8491-45f61c54f7ca" />

---

### Multi-Source Engine Passive Scan (-b all)
theHarvester query across all search engines discovering 21 hosts, 2 IPs, 1 email and 3 ASNs.

<img width="1366" height="768" alt="Screenshot_12-theharvester-all-sources" src="https://github.com/user-attachments/assets/fa23e0fc-c38d-47df-a4e0-8d227bdf1b07" />








---


### 👤 Author
**Chosen Mfonabasi**
(Cybersecurity Intern B082)


LinkedIn: www.linkedin.com/in/chosen-mfonabasi-5a297a3b7


### 📌 Project Information
**Program Name:** Cybersecurity program at Networkwalks | **Week:** 02 | **Repository:** GitHub

<p align="center">
  <img src="logo.png" alt="Security Writeups logo" width="320">
</p>

# Security Writeups

Writeups by **Stanislav Zholob** for machines and challenges on **Hack The Box**, **Malware Traffic Analysis**, and **Blue Team Labs Online**. These writeups cover enumeration, exploitation, privilege escalation, and network forensics. Some writeups document partial progress, as noted below.

> This collection covers retired machines and past challenges.

## Browse by platform

- [Hack The Box](htb/)
  - [Machines](htb/machines/) — writeups for retired Hack The Box machines.
  - [Sherlocks](htb/sherlocks/) — investigation PDFs.
- [Malware Traffic Analysis](mta/)
- [Blue Team Labs Online](btlo/) — coming soon.

## Hack The Box

### Sherlocks

| Investigation | Key skills | Writeup |
| --- | --- | --- |
| Email Analysis (Medium) | Phishing email analysis in Thunderbird · Received header analysis and sending IP identification · IP geolocation · Executable attachment identification · SHA-256 hashing in PowerShell and reputation lookup in VirusTotal | [Read PDF](htb/sherlocks/Email%20Analysis%20-%20Write-UP.pdf) |
| Interceptor | WebDAV download tracing in Wireshark · MSI extraction and SHA-256 verification in VirusTotal · HTTP C2 session reconstruction · Base64 decoding and RC4 decryption in CyberChef | [Read PDF](htb/sherlocks/Interceptor%20-%20Write-up.pdf) |
| Litter | DNS tunneling detection in Wireshark · Hex decoding in CyberChef · Command session reconstruction with Python · Identification and counting of exfiltrated PII records | [Read PDF](htb/sherlocks/Litter%20-%20Write-up.pdf) |
| Takedown | DNS and SMB traffic correlation · HTTP object extraction in Wireshark · PowerShell downloader analysis · DarkGate identification in VirusTotal · C2 traffic tracing | [Read PDF](htb/sherlocks/Takedown%20-%20Write-Up.pdf) |
| Cuidado | HTTP artifact extraction · Bash script analysis · UPX unpacking · Entropy analysis · VirusTotal hash lookup | [Read PDF](htb/sherlocks/Cuidado%20-%20Write-up.pdf) |
| Meerkat | Credential stuffing detection · Bonita API authorization bypass analysis · HTTP object inspection in Wireshark · SSH key persistence identification | [Read PDF](htb/sherlocks/Meerkat%20-%20Write-up.pdf) |
| Compromised | Disguised DLL identification · SHA-256 hash lookup in VirusTotal · TLS certificate inspection · DNS tunneling detection in TXT queries | [Read PDF](htb/sherlocks/Compromised%20-%20Write-up.pdf) |

### Machines

| Machine | Key skills | Writeup |
| --- | --- | --- |
| Cap | Nmap · IDOR · PCAP analysis · FTP credentials · SSH · Linux capabilities | [Read PDF](htb/machines/cap/CAP_Write_Up.pdf) |
| TwoMillion (user flag only) | Nmap · Web enumeration · Invitation API · API privilege escalation · Command injection · SSH | [Read PDF](htb/machines/twomillion/twomillion-writeup.pdf) |
| Jerry | Service enumeration · Apache Tomcat · Windows service permissions | [Read PDF](htb/machines/jerry/Jerry_HTB_Walkthrough.pdf) |
| Bashed | Web enumeration · Exposed development files · Linux permissions · Scheduled tasks | [Read PDF](htb/machines/bashed/Bashed%20-%20Write%20Up.pdf) |

## Malware Traffic Analysis

| Challenge | Key skills | Writeup |
| --- | --- | --- |
| October 2021 ISC Forensic Challenge | PCAP analysis · Malicious email analysis · Network forensics | [Read PDF](mta/ISC%20October%202021%20Forensic%20Challenge%20-%20Report.pdf) |
| Double Trouble | PCAP analysis · Malicious email analysis · Email and network traffic correlation | [Read PDF](mta/Double%20Trouble%20-%20Writeup.pdf) |

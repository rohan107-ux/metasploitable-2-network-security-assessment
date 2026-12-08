
## Project Overview
A practical network security assessment conducted
in an isolated VirtualBox lab.

## Lab Environment
- Attacker: Kali Linux
- Target: Metasploitable 2
- Network: VirtualBox Host-only

- Target IP: 192.168.56.101
V
## Tools Used
- Nmap
- cURL
- SMBClient
- FTP client
- VirtualBox

## Assessment Areas
1. Network discovery and service enumeration
2. FTP anonymous access assessment
3. SMB share enumeration and access testing
4. HTTP server and application inspection
5. WebDAV configuration assessment

## Key Findings
- Anonymous FTP login allowed
- Anonymous SMB access and upload to tmp verified
- Outdated Apache and PHP versions disclosed
- Default credentials displayed on homepage
- Unauthenticated WebDAV metadata access observed

## Evidence
See the evidence/ directory for saved scan outputs.

## Disclaimer
This assessment was performed in an isolated
educational lab using Metasploitable 2.

No production systems were tested.
## Assessment Limitations

- Service versions were identified through banners.
- No CVE exploitability was confirmed.
- WebDAV write and delete permissions were not tested.
- HTTP methods were identified through server responses.
- Findings are limited to the isolated lab environment.

## Learning Outcomes

- Network reconnaissance
- Service enumeration
- FTP and SMB security assessment
- HTTP and WebDAV inspection
- Evidence collection
- Risk identification and documentation


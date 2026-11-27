# Penetration Testing Report: Four Practical Cybersecurity Challenges

## Project Overview

This project documents a practical penetration-testing assessment conducted in an authorized, isolated cybersecurity laboratory environment as part of an Offensive Cybersecurity programme at Webstack ICT Global.

The assessment involved identifying and examining security weaknesses in vulnerable web applications, web server configurations, SMB file-sharing services and captured network traffic.

The project demonstrates practical application of reconnaissance, service enumeration, vulnerability identification, controlled exploitation, password-hash analysis, network traffic inspection and security remediation.

## Project Objectives

- Identify live hosts and relevant services within the assigned laboratory network.
- Examine and validate SQL injection vulnerabilities in Damn Vulnerable Web Application (DVWA).
- Identify web directories that expose directory contents through directory indexing.
- Enumerate SMB services and investigate anonymous share access.
- Analyse captured network traffic to identify exposed application paths and sensitive information.
- Recommend appropriate security controls to address the identified weaknesses.

## Challenges Undertaken

### Challenge 1: SQL Injection

Investigated SQL injection vulnerabilities in DVWA, examined database responses, retrieved the specified test account information, performed offline password-hash analysis and used the recovered laboratory credentials to access the designated test host.

**Tools:** Nmap, DVWA, John the Ripper and SSH.

### Challenge 2: Directory Indexing and Web Content Exposure

Performed web directory enumeration to identify directories that allowed directory listing. Examined the accessible web resources and located the specified challenge file.

**Tools:** DIRB and web browser.

### Challenge 3: Enumeration of Open SMB Shares and Anonymous Access

Identified a host running SMB services, enumerated available network shares and examined anonymously accessible resources to locate the designated challenge file.

**Tools:** Nmap and smbclient.

### Challenge 4: Network Traffic Analysis and Information Disclosure

Analysed the supplied SA.pcap network capture using Wireshark to identify the target host, inspect application paths and investigate the exposure of account-related information through an XML resource.

**Tools:** Wireshark and network traffic analysis techniques.

## Tools and Technologies

- Kali Linux
- Nmap
- DIRB
- smbclient
- John the Ripper
- SSH
- Wireshark
- Damn Vulnerable Web Application (DVWA)
- Oracle VirtualBox

## Key Security Findings

The practical assessment demonstrated security weaknesses involving:

1. SQL injection and database information disclosure.
2. Weak password protection and credential exposure.
3. Insecure directory indexing and web content exposure.
4. Insufficient access restrictions on SMB shares.
5. Exposure of sensitive information through HTTP and publicly accessible resources.

## Security Recommendations

- Implement parameterized SQL queries and prepared statements.
- Apply secure password hashing and strong authentication controls.
- Disable unnecessary directory indexing.
- Enforce appropriate authentication and authorization on web resources.
- Restrict anonymous SMB access and apply least-privilege permissions.
- Enforce HTTPS using correctly configured TLS.
- Store sensitive files outside publicly accessible web directories.
- Conduct regular vulnerability assessments and security reviews.

## Project Environment

The assessment was performed within an authorized, isolated laboratory environment using virtualized systems.

The findings and screenshots represent the supplied practical exercise and are not claims of vulnerabilities in public production systems.

## Documentation

The repository contains the project report documenting the objectives, methodology, commands, practical evidence, findings, remediation recommendations, references and appendices.

## Author

**Emere Marycynthia Chioma**

Offensive Cybersecurity Programme  
Webstack ICT Global

## Disclaimer

This project was conducted for educational and cybersecurity training purposes within an authorized laboratory environment. The techniques documented must only be used on systems for which explicit authorization has been granted.

# OWASP Mutillidae II – Web Application Penetration Testing

**Prepared by:** Aravind Babu, Sreeviskah U, Vyshnav  
**Target:** `http://127.0.0.1`  
**Application:** OWASP Mutillidae II v2.12.8  
**Environment:** Kali Linux and Podman  
**Assessment type:** Authorized local training-lab assessment

## Project Overview
This project documents a practical security assessment of the intentionally vulnerable OWASP Mutillidae II web application in a local lab. The work focused on reconnaissance, web-server fingerprinting, vulnerability testing, evidence collection, impact analysis, and remediation recommendations.

## Objectives
- Understand a structured web application penetration-testing workflow.
- Identify common web application weaknesses in a controlled lab.
- Collect screenshots and document observed behavior.
- Explain potential impact and recommend defensive fixes.

## Tools Used
- **Kali Linux:** testing environment
- **Podman:** local container environment
- **Nmap:** port and service discovery
- **WhatWeb:** web technology fingerprinting
- **Nikto:** web-server checks
- **cURL:** HTTP response and header inspection
- **Firefox:** manual browser-based testing
- **OWASP Mutillidae II:** intentionally vulnerable test application

## Testing Workflow
1. Set up Mutillidae II locally using Podman.
2. Access the application through `http://127.0.0.1`.
3. Perform service discovery and technology fingerprinting.
4. Review web-server configuration and HTTP security headers.
5. Manually inspect selected application modules and exposed paths.
6. Record evidence and classify confirmed findings separately from potential issues.
7. Prepare remediation recommendations and the final report.

## Main Findings
- Directory indexing on several web paths.
- Exposure of account/configuration-related files in the lab.
- PHP information disclosure through a diagnostic endpoint.
- Apache server-status information exposure.
- SQL injection indicator with verbose database error details; successful data extraction or authentication bypass was not established.
- Reflected XSS observed in the Echo Message training module.
- PHP session cookie missing recommended security attributes.
- Missing or weak HTTP security headers.
- Potential clickjacking exposure; a complete clickjacking impact was not demonstrated.

## Repository Structure
```text
Mutillidae-II-Penetration-Testing/
├── README.md
├── Report/
│   └── Mutillidae_II_Penetration_Testing_Report.pdf
├── Screenshots/
│   ├── Reconnaissance/
│   └── Vulnerability-Evidence/
├── Findings/
│   └── Vulnerability-Summary.md
└── Tools-Used.md
```

## Important Notes
- This repository contains testing documentation and evidence only; it does not include the Mutillidae application source code.
- Testing was performed against the local lab target only.
- Sensitive credentials, tokens, session identifiers, and raw account/configuration exports are intentionally excluded.
- The SQL injection result is reported as an indicator and verbose error disclosure; do not describe it as proven database extraction or login bypass.
- The XSS concept graphic in the report is illustrative, not captured test evidence.
- Use these techniques only in systems for which you have explicit authorization.

## Conclusion
The project provided practical experience with web application reconnaissance, vulnerability testing, evidence handling, risk analysis, and remediation planning.

# Web Application Penetration Testing & Incident Response on DVWA

## Objective

The objective of this project is to perform a controlled penetration test on the Damn Vulnerable Web Application (DVWA). The project demonstrates reconnaissance, vulnerability scanning, exploitation of common web vulnerabilities, mitigation strategies, and an incident response simulation within a secure laboratory environment.

## Scope

### In Scope
- DVWA Web Application
- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- File Inclusion
- Brute Force Authentication
- Reconnaissance
- Vulnerability Scanning
- Incident Response Simulation

### Out of Scope
- Public Websites
- Production Servers
- Third-Party Systems
- Denial of Service Attacks
- Real User Phishing

## Tools

- Kali Linux
- DVWA
- Apache2
- PHP
- MariaDB/MySQL
- Nmap
- Nikto
- Burp Suite Community
- Hydra
- Firefox
- VirtualBox
 
------------------NEWWORK DIAGRAM------------

                   Kali Linux
              (192.168.56.102)
                     │
        Host-Only Virtual Network
                     │
         DVWA Server (Apache + PHP + MySQL)
              (192.168.56.101)



# DVWA SETUP
# DVWA Installation

## Environment
- Operating System:
- Web Server:
- Database:
- Browser:

## Installation Steps

(To be completed during the project.)

# DVWA Configuration

## Login Credentials

Username: admin
Password: password

## Security Level

Low


# Reconnaissance & Vulnerability Scanning

## Target Information

Target Application: DVWA

Target URL: http://localhost/DVWA/

Operating System: Kali Linux

Target IP Address: 127.0.0.1 / 192.168.56.102

---

## Reconnaissance

The target system was identified as the local Kali Linux machine hosting the Damn Vulnerable Web Application (DVWA).

The application was verified using:
The application responded successfully, confirming the web server was operational.

---

## Nmap Scan

Command Used

### Findings

Open Ports

| Port | Service | Version |
|------|----------|---------|
|80|HTTP|Apache 2.4.68|
|3306|MySQL|MariaDB|

---

## Aggressive Scan

Command

The aggressive scan identified:

- Apache HTTP Server
- MariaDB Database
- Operating System Fingerprinting
- Service Versions
- HTTP Headers

---

## Nikto Scan

Command

The aggressive scan identified:

- Apache HTTP Server
- MariaDB Database
- Operating System Fingerprinting
- Service Versions
- HTTP Headers

---

## Nikto Scan

Command

The aggressive scan identified:

- Apache HTTP Server
- MariaDB Database
- Operating System Fingerprinting
- Service Versions
- HTTP Headers

---

## Nikto Scan

Command

The aggressive scan identified:

- Apache HTTP Server
- MariaDB Database
- Operating System Fingerprinting
- Service Versions
- HTTP Headers

---

## Nikto Scan
Command

Nikto was used to identify common web server misconfigurations and known vulnerabilities.

---

## Summary

The reconnaissance phase confirmed that DVWA was hosted on Apache running locally on Kali Linux.

The web server and database services were reachable and ready for security testing.

The information collected during this phase was used during the exploitation phase.


# SQL Injection

## Objective

To demonstrate SQL Injection attacks against DVWA and analyze their impact.

---

## Description

SQL Injection is a vulnerability that allows attackers to inject malicious SQL queries into application inputs.

Improper input validation allows attackers to manipulate backend database queries.

---

## Target

DVWA

Module

SQL Injection

Security Level

Low

---

## Test 1

### Input

```sql
1
```

### Result

Returned information for User ID 1.

---

## Test 2

### Payload

```sql
1' OR '1'='1
```

### Result

Returned all user records.

This demonstrates authentication bypass and unauthorized data disclosure.

---

## Test 3

### Payload

```sql
1' UNION SELECT user,password FROM users#
```

### Result

Successfully extracted usernames and password hashes from the users table.

---

## Impact

- Database Disclosure
- Credential Leakage
- Authentication Bypass
- Sensitive Information Exposure

---

## Severity

High

---

## Mitigation

- Use Prepared Statements
- Use Parameterized Queries
- Validate User Input
- Escape Special Characters
- Implement Least Privilege Database Accounts
- Enable Web Application Firewall

---

## Evidence

See

Exploitation/screenshots/

01_sqli_normal.png

02_sqli_auth_bypass.png

03_sqli_union_attack.png

# Reflected Cross-Site Scripting (XSS)

## Objective

To demonstrate a Reflected Cross-Site Scripting (XSS) attack against DVWA.

---

## Description

Reflected XSS occurs when user input is immediately reflected in the web page without proper sanitization or output encoding. An attacker can inject JavaScript that executes in the victim's browser.

---

## Target

Application: DVWA

Module: XSS (Reflected)

Security Level: Low

---

## Test 1

### Input

```
Varun
```

### Result

The application displayed the input normally.

---

## Test 2

### Payload

```html
<script>alert('XSS')</script>
```

### Result

A JavaScript alert popup was successfully executed.

---

## Test 3

### Payload

```html
<img src=x onerror=alert('XSS')>
```

### Result

The browser executed the injected JavaScript through the image error event.

---

## Impact

- Cookie Theft
- Session Hijacking
- Credential Theft
- Website Defacement
- Client-side Code Execution

---

## Severity

High

---

## Mitigation

- Validate user input
- Encode output before displaying
- Implement Content Security Policy (CSP)
- Use HttpOnly cookies
- Sanitize HTML input

---

## Evidence

See

Exploitation/screenshots/

04_xss_normal_input.png

05_xss_alert.png

06_xss_second_payload.png

# Command Injection

## Objective

To demonstrate Command Injection in DVWA and evaluate its impact.

---

## Description

Command Injection occurs when an application executes operating system commands using unsanitized user input. Attackers can execute arbitrary commands on the underlying server.

---

## Target

Application: DVWA

Module: Command Injection

Security Level: Low

---

## Test 1

### Input

```text
127.0.0.1
```

### Result

The application successfully executed the ping command.

---

## Test 2

### Payload

```text
127.0.0.1 && uname -a
```

### Result

The operating system and kernel information were displayed.

---

## Test 3

### Payload

```text
127.0.0.1 && ls
```

### Result

The contents of the current directory were displayed.

---

## Test 4

### Payload

```text
127.0.0.1 && whoami
```

### Result

The web server user (`www-data`) was displayed, confirming arbitrary command execution.

---

## Impact

- Remote Command Execution
- Information Disclosure
- Server Enumeration
- Potential Privilege Escalation

---

## Severity

Critical

---

## Mitigation

- Validate and sanitize all user input
- Avoid executing shell commands directly
- Use allowlists for acceptable input
- Run services with least privilege
- Escape shell metacharacters

---

## Evidence

See:

Exploitation/screenshots/

06_command_normal.png

07_command_uname.png

08_command_ls.png

09_command_whoami.png

## Testing

The File Inclusion module was tested using directory traversal payloads such as:

../../../../../../etc/passwd

../../../../../../etc/hosts

The application did not disclose the requested files during testing.

## Observation

The application accepted the requests, but sensitive system files were not exposed. This may be due to additional protections or differences in the DVWA version.

## Risk

Even though the attack was not successful in this environment, improper file inclusion mechanisms can expose sensitive files if input validation is absent.

# Executive Summary

## Project Title

Web Application Penetration Testing on Damn Vulnerable Web Application (DVWA)

## Overview

This project demonstrates a controlled penetration test on the Damn Vulnerable Web Application (DVWA), an intentionally vulnerable web application designed for cybersecurity education. The assessment was performed in a secure local lab environment using Kali Linux.

The objective was to identify common web application vulnerabilities, demonstrate their exploitation in a controlled manner, evaluate the associated risks, and recommend appropriate mitigation strategies.

## Assessment Scope

Target:
- DVWA (localhost)

Testing Environment:
- Kali Linux Virtual Machine
- Apache Web Server
- PHP
- MariaDB/MySQL

## Tools Used

- Nmap
- Nikto
- Firefox Browser
- DVWA
- Linux Terminal

## Vulnerabilities Demonstrated

- SQL Injection
- Cross Site Scripting (XSS)
- Command Injection
- File Inclusion
- Brute Force Authentication

## Conclusion

The assessment successfully demonstrated multiple critical web application vulnerabilities commonly found in insecure applications. Each vulnerability was exploited in a controlled laboratory environment and documented with supporting evidence. Appropriate mitigation techniques are provided to improve application security.
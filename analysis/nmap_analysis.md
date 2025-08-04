# Nmap Scan Analysis

## Scan Summary
The Nmap scan was conducted using a TCP SYN scan (`-sS`) across the `192.168.106.0/24` subnet. The scan was completed in **8.47 seconds**, and 4 hosts were found to be up with various open ports.

---

## Open Ports Found

### Host: 192.168.106.1
- **Ports Open:**
  - 135 (msrpc)
  - 139 (netbios-ssn)
  - 445 (microsoft-ds)
  - 8080 (http-proxy)
  - 8443 (https-alt)

### Host: 192.168.106.2
- **Port Open:**
  - 53 (domain)

### Host: 192.168.106.128
- **No open ports** found (all scanned ports closed).

### Host: 192.168.106.254
- **All ports filtered** (no response).

---

## Common Services on Open Ports

- **Port 135 (MSRPC)**: Microsoft Remote Procedure Call service, used for DCOM and remote management tasks.
- **Port 139 (NetBIOS-SSN)**: Legacy Windows file and printer sharing using NetBIOS.
- **Port 445 (Microsoft-DS/SMB)**: Modern file and printer sharing service used by Windows for SMB protocol.
- **Port 8080 (HTTP Proxy)**: Commonly used for HTTP traffic on alternate ports or proxy services.
- **Port 8443 (HTTPS-alt)**: Secure HTTPS services, often used for web admin panels or secure APIs.
- **Port 53 (DNS)**: Domain Name System service, used for translating domain names to IP addresses.

---

## Potential Security Risks

| Port | Service   | Risks                                                             | Mitigation                             |
|------|-----------|------------------------------------------------------------------|----------------------------------------|
| 135  | MSRPC     | Vulnerable to RCE, unauthorized remote management.              | Restrict access with firewalls.        |
| 139  | NetBIOS   | Exposes legacy services, susceptible to null session exploitation. | Disable if not in use, restrict access.|
| 445  | SMB       | Common target for attacks like **EternalBlue** (WannaCry), credential theft, or lateral movement. | Disable SMBv1, patch systems, restrict. |
| 8080 | HTTP Proxy| Possible proxy service vulnerabilities, weak HTTP traffic.      | Use HTTPS, harden the proxy, access controls.|
| 8443 | HTTPS-alt | Misconfigurations, weak SSL/TLS, admin panel exposure.          | Use proper SSL certificates, enforce strong authentication.|
| 53   | DNS       | DNS spoofing, amplification attacks, unauthorized queries.      | Restrict DNS zone transfers, disable recursion for public. |

---

## Recommendations

1. **Firewall Configuration**: Only allow necessary ports (like DNS and HTTPS) to be accessible from trusted networks.
2. **Service Hardening**: For SMB and HTTP services, disable unused ports or use encryption (SMBv3, HTTPS).
3. **Patch Systems**: Ensure the latest security patches are applied to all devices running services, particularly SMB and MSRPC.
4. **Access Control**: Use strong authentication, especially for services exposed on non-standard ports (e.g., 8080 and 8443).

---

## Conclusion
This scan reveals several services running on the network that could be potential targets for attackers if not properly secured. Immediate action is recommended to secure services like SMB, MSRPC, and HTTP. Regular scans and continuous monitoring will help identify new vulnerabilities and mitigate potential risks.

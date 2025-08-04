# Potential Security Risks from Open Ports

| Port | Service   | Risks                                                             | Mitigation                             |
|-------|----------|------------------------------------------------------------------|--------------------------------------|
| 135   | MSRPC    | Remote code execution, service enumeration, worm propagation    | Restrict access, patch, firewall rules |
| 139   | NetBIOS  | Null sessions, SMB enumeration, legacy vulnerabilities          | Disable if unused, strong auth, firewall |
| 445   | SMB      | RCE exploits (EternalBlue), credential theft, lateral movement  | Disable SMBv1, patch, restrict access |
| 8080  | HTTP     | Unencrypted traffic, vulnerable web apps, default creds         | Use HTTPS, authentication, regular scans |
| 8443  | HTTPS-alt| Weak TLS config, exposed admin panels, API vulnerabilities      | Valid certs, strong access control    |
| 53    | DNS      | Zone transfers, DNS amplification attacks, tunneling            | Restrict zone transfers, disable recursion for external |

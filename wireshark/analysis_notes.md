# Wireshark Packet Capture Analysis Notes

- Capture interface: eth0
- Filtered for TCP SYN packets: `tcp.flags.syn == 1 && tcp.flags.ack == 0`
- Observed initial SYN packets to open ports detected by Nmap scan.
- Noted DNS queries on port 53 matching scan results.
- No unusual packet loss or errors observed.
- Recommended further analysis with follow-up filters:
  - `dns` for DNS-specific traffic
  - `smb` for SMB traffic inspection
  - Inspect TLS handshakes on port 8443

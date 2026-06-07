NETWORK TRAFFIC ANALYSIS USING WIRESHARK

Objective:
To capture and analyze live network packets using Wireshark.

Procedure:

1. Installed Wireshark on Ubuntu.
2. Selected the active Wi-Fi interface.
3. Started packet capture.
4. Generated traffic by browsing websites and pinging Google.
5. Stopped capture after one minute.
6. Applied protocol filters to analyze traffic.
7. Exported the capture as a PCAP file.

Protocols Identified:

1. DNS (Domain Name System)

   * Used for resolving domain names into IP addresses.
   * Observed DNS queries for visited websites.

2. TCP (Transmission Control Protocol)

   * Used for reliable communication between devices.
   * Observed SYN, ACK, and FIN packets.

3. ICMP (Internet Control Message Protocol)

   * Used by the ping command.
   * Observed Echo Request and Echo Reply packets.

4. TLS/HTTPS

   * Used for encrypted web communication.
   * Observed secure traffic over port 443.

Findings:
The packet capture contained DNS requests, TCP connections, ICMP ping packets, and encrypted HTTPS traffic. Wireshark successfully identified multiple protocols and provided detailed packet-level information useful for network analysis and troubleshooting.

Conclusion:
Wireshark is an effective tool for monitoring and analyzing network traffic. The exercise provided practical experience in packet capture, protocol identification, and network troubleshooting.

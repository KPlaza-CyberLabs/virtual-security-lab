# DNS Query Home Lab (Wireshark)
This home lab demonstrates how DNS queries work at the packet level using Wireshark. 
I generated DNS traffic with the nslookup command and analyzed the request and response 
packets to better understand DNS resolution.

## Tools Used
- Wireshark
- Ubuntu VM
- Local network environment

## Steps Performed 
1. Opened a terminal/command prompt on my Ubuntu VM system.
2. Started a packet capture in Wireshark on the active network interface.
3. Ran the nslookup google.com command in the terminal to generate DNS traffic.
5. Applied a display filter to focus on DNS traffic in Wireshark.
6. Observed the DNS query packet sent from my machine to the DNS server in Wireshark.
7. Analyzed the DNS response packet
8. Stopped the capture and reviewed the packet details to understand the DNS resolution process.

## Screenshots
<img width="1120" height="708" alt="DNS query using wireshark" src="https://github.com/user-attachments/assets/6bfcfda6-2d80-4116-b166-3030007668a1" />


## What I learned
- How DNS resolution works at the packet level.
- How to filter and anlyze traffic in Wireshark. 

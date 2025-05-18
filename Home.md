Welcome to the LLM-Assisted-Network-Packet-Analyzer-for-Anomaly-Detection-in-Telecom-Traffic wiki!
This Python script analyzes a .pcap file (packet capture) using Scapy and logs basic details of each IP packet into a text file. 

Here's what it does, briefly:
Reads the packet capture file (capture.pcap).
Filters out non-IP packets.
For each IP packet, it extracts:
Source IP address
Destination IP address
Protocol number
Timestamp (converted to human-readable time)
Packet length
TCP flags (if it's a TCP packet)
Logs this info into packet_log.txt, one line per packet.
Prints how many packets were processed.

This script is useful for getting a simple summary of traffic in a .pcap file.
LLM-Assisted Network Packet Analyzer (Rule-Based Version)

What I Built
A complete tool that:
- Captures `.pcap` network traffic using **Scapy**
- Parses logs to extract useful metadata (IP, protocol, flags, length, timestamps)
- Analyzes each packet using a **custom rule-based engine** — no cloud or LLM dependency
- Presents results via a clean and interactive **Streamlit** dashboard

Tech Stack
- Python 
- Scapy
- Streamlit

Key Features
- Works **offline** — no need for OpenAI API or internet
- Can explain typical network behaviors: TCP SYN, UDP, ICMP, DNS traffic, etc.
- Easily extendable for live traffic capture or real-time analysis
- Great for telecom students, researchers, and anyone working with network traffic

Why It Matters
This tool demonstrates how basic AI reasoning and telecom protocol knowledge can be combined to improve network visibility and diagnostic efficiency. It’s a stepping stone toward AI-driven **6G network intelligence**.

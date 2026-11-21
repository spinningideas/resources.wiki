## AI Powered Coding and Software Development Tools

https://github.com/spinningideas/resources/wiki/AI-Assisted-Coding-Tools

## Networking

- [Snitch](https://github.com/aixisstudio/Snitch) - open-source real-time network monitor and outbound firewall (a Little Snitch alternative); see and block every connection, Rust fleet agent, SIEM exports, local-first
- [gibson](https://github.com/HackingLZ/gibson) - network monitoring tool that maps process-to-network connections, identifies cloud providers, and detects beaconing; zero-flag agent binary, aggregation server, offline ASN lookup
- [OpenSnitch](https://github.com/evilsocket/opensnitch) - the original open-source Little Snitch alternative for Linux; interactive per-app outbound filtering, multi-node management from one GUI, SIEM integration
- [Portmaster](https://github.com/safing/portmaster) - privacy application firewall for Windows and Linux; monitor all network activity, block trackers and malware system-wide, secure DNS, per-app settings
- [PortWatch](https://github.com/serome111/PortWatch) - local web panel that monitors outbound connections in real time with risk scoring; detects beaconing, C2, mining, and DNS tunneling

### AI-powered traffic analysis

- [PCAP Hunter](https://github.com/ninedter/pcap-hunter) - AI-assisted threat-hunting workbench for SOC and DFIR analysts; Zeek + tshark pipeline, C2/beacon detection, JA3 fingerprinting, MITRE ATT&CK mapping, and reports from local (LM Studio) or cloud LLMs
- [TracePcap](https://github.com/NotYuSheng/TracePcap) - self-hosted PCAP analysis workbench for black-box network analysis; maps topology, reconstructs sessions, detects threats via nDPI deep packet inspection, and generates AI incident narratives; runs fully offline with Ollama or LM Studio
- [neuroshark](https://github.com/Mister-iks/neuroshark) - open-source "Wireshark for the AI era"; real-time packet capture with multi-LLM analysis (Claude, GPT-4o, Gemini), plain-English packet explanations, natural-language filter generation, and AI-narrated PDF reports
- [Sniff-Recon](https://github.com/mfscpayload-690/Sniff-Recon) - packet analyzer combining traditional inspection with AI queries ("show me all SYN floods"); supports Groq, OpenAI, Anthropic, Gemini, xAI, and fully offline mode via Ollama
- [CynsesAi](https://github.com/wahabkhanwk/CynsesAi) - PCAP analyzer built on Suricata and Zeek with threat-intel enrichment, ML traffic classification, LangGraph-orchestrated analysis, and Plotly attack-path visualizations

### AI-powered topology and visualization

- [Network Sketcher](https://github.com/cisco-open/network-sketcher) - Cisco's AI-native network design tool; generates L1/L2/L3 topology diagrams and device tables from natural language, with a local MCP edition so Claude Code or Cursor can design networks through tool calls
- [NetMap](https://github.com/den-indance/network-diagram-mcp) - open-source successor to netViz; a topology editor with 44 MCP tools so AI agents can build and edit diagrams, import nmap scans and CSV inventories, and run auto-layouts
- [twNetMap](https://github.com/twsnmp/twNetMap) - AI-powered network discovery that generates maps from scan data; LLMs (Ollama, OpenAI, Gemini) classify device types and infer links, with interactive vis-network rendering
- [Gephi AI](https://github.com/mattartzanthro/gephi-ai) - drive the Gephi network-visualization platform from an AI assistant via MCP; 121 tools to build, analyze, style, and export network maps conversationally


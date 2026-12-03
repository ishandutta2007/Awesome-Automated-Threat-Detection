<p align="center">
  <img src="assets/banner.svg" alt="Awesome Automated Threat Detection Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Threat-Detection/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Automated-Threat-Detection?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Automated-Threat-Detection/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Automated Threat Detection

> A curated list of the best **open-source automated threat detection**, **XDR**, **SIEM**, **eBPF runtime security**, **NDR**, **SOAR**, and **detection-as-code** platforms—plus leading commercial **SaaS threat detection** solutions for modern Security Operations Centers (SOC).

🌟 **Star this repository if you find it useful!** 🌟

Whether you are building a self-hosted **SIEM / XDR** stack, deploying **eBPF kernel and container security** (Falco, Tetragon, Tracee), automating **incident response (SOAR)**, or writing portable **Sigma and YARA detection rules**, this directory helps security engineers, SOC analysts, and DevSecOps teams find the right tools quickly.

---

## 📑 Contents

- [🛠️ Open-Source Software](#️-open-source-software)
  - [🔍 Unified XDR, SIEM & Threat Hunting Platforms](#-unified-xdr-siem--threat-hunting-platforms)
  - [🐝 eBPF Runtime Security, Container & Kernel Threat Detection](#-ebpf-runtime-security-container--kernel-threat-detection)
  - [📡 Network Detection & Response (NDR), IDS/IPS & Packet Analysis](#-network-detection--response-ndr-idsips--packet-analysis)
  - [⚡ SOAR, Automated Incident Response & Endpoint Forensics](#-soar-automated-incident-response--endpoint-forensics)
  - [📜 Detection-as-Code, Threat Rules & Malware Scanning Engines](#-detection-as-code-threat-rules--malware-scanning-engines)
  - [🧠 Threat Intelligence Platforms (TIP) & Behavioral Anomaly Engines](#-threat-intelligence-platforms-tip--behavioral-anomaly-engines)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🛠️ Open-Source Software

> Repositories in each category are sorted by GitHub Stars_Count (descending).

### 🔍 Unified XDR, SIEM & Threat Hunting Platforms

* **[osquery](https://osquery.io)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers) — Open-source SQL-powered operating system instrumentation and threat hunting framework for querying live processes, sockets, and persistence mechanisms across fleets.
* **[Wazuh](https://wazuh.com)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) — Unified open-source XDR and SIEM platform providing automated threat detection, log analysis, file integrity monitoring (FIM), vulnerability detection, and active response across endpoints and cloud workloads.
* **[Graylog Open](https://graylog.org)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers) — Centralized open-source log management and SIEM foundation engineered for high-volume security telemetry ingestion, correlation rules, and automated threat alerting.
* **[Security Onion](https://securityonionsolutions.com)** [![GitHub_Stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers) — Free and open-source Linux distribution for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Wazuh, and Elasticsearch.
* **[OpenSearch Security Analytics](https://opensearch.org)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/security-analytics?style=social&color=white)](https://github.com/opensearch-project/security-analytics/stargazers) — Community-driven open-source SIEM and threat detection engine featuring built-in Sigma rule support, threat intelligence feeds, and real-time alerting.

### 🐝 eBPF Runtime Security, Container & Kernel Threat Detection

* **[Falco (CNCF)](https://falco.org)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) — CNCF graduated cloud-native runtime security project utilizing eBPF and Linux kernel instrumentation to detect anomalous container, host, and Kubernetes behavior in real time.
* **[Tetragon (Cilium)](https://tetragon.io)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers) — eBPF-based security observability and runtime enforcement engine providing real-time process execution, file access, and network socket monitoring with inline kernel-level blocking.
* **[Tracee (Aqua Security)](https://aquasecurity.github.io/tracee/)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers) — Open-source runtime security and forensics tool built on eBPF for tracing Linux system calls, detecting behavioral attack patterns, and capturing artifacts.
* **[KubeArmor](https://kubearmor.io)** [![GitHub_Stars](https://img.shields.io/github/stars/kubearmor/KubeArmor?style=social&color=white)](https://github.com/kubearmor/KubeArmor/stargazers) — CNCF open-source cloud-native runtime security enforcement system restricting unwanted process, file, and network behavior inside Kubernetes pods and VMs.

### 📡 Network Detection & Response (NDR), IDS/IPS & Packet Analysis

* **[CrowdSec](https://crowdsec.net)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) — Collaborative, open-source behavioral IPS and WAF engine that analyzes logs in real time to detect and block active attacks using crowdsourced threat intelligence.
* **[Zeek (formerly Bro)](https://zeek.org)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers) — Powerful open-source network security monitoring framework generating rich, structured transaction logs and behavioral anomaly scripts across network traffic.
* **[Arkime (formerly Moloch)](https://arkime.com)** [![GitHub_Stars](https://img.shields.io/github/stars/arkime/arkime?style=social&color=white)](https://github.com/arkime/arkime/stargazers) — Large-scale, open-source indexed packet capture (PCAP) and search system enabling rapid network forensic investigation.
* **[Suricata](https://suricata.io)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers) — High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine with TLS/HTTP protocol inspection and Lua scripting.
* **[Malcolm (INL)](https://malcolm.fyi)** [![GitHub_Stars](https://img.shields.io/github/stars/idaholab/Malcolm?style=social&color=white)](https://github.com/idaholab/Malcolm/stargazers) — Comprehensive open-source network traffic analysis and NDR suite combining Zeek, Suricata, Arkime, and OpenSearch for automated threat detection.

### ⚡ SOAR, Automated Incident Response & Endpoint Forensics

* **[MITRE Caldera](https://caldera.mitre.org)** [![GitHub_Stars](https://img.shields.io/github/stars/mitre/caldera?style=social&color=white)](https://github.com/mitre/caldera/stargazers) — Automated adversary emulation and continuous security validation platform built on MITRE ATT&CK to test and tune threat detection pipelines.
* **[Velociraptor](https://velociraptor.app)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers) — Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform for automated threat hunting and containment across thousands of hosts.
* **[TheHive](https://thehive-project.org)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers) — Scalable, open-source Security Incident Response Platform (SIRP) designed for SOC teams to collaborate, triage alerts, and automate response workflows.
* **[Tracecat](https://tracecat.com)** [![GitHub_Stars](https://img.shields.io/github/stars/TracecatHQ/tracecat?style=social&color=white)](https://github.com/TracecatHQ/tracecat/stargazers) — Open-source, AI-native security alert triage and SOAR automation platform built for modern security engineering teams.
* **[Shuffle](https://shuffler.io)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers) — Open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEM alerts, threat intel, EDR actions, and LLM triage workflows.

### 📜 Detection-as-Code, Threat Rules & Malware Scanning Engines

* **[Sigma](https://sigmahq.io)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers) — Generic, open-source signature format for SIEM systems enabling security teams to write portable detection-as-code rules once and convert them to Splunk, Sentinel, Elastic, and OpenSearch queries.
* **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers) — Rapid open-source forensic hunting tool for Windows Event Logs (EVTX) and MFT artifacts using built-in Sigma detection rules.
* **[Matano](https://matano.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/matanolabs/matano?style=social&color=white)](https://github.com/matanolabs/matano/stargazers) — Open-source serverless security lake platform for AWS ingesting high-volume cloud logs into Apache Iceberg and running real-time Python detection-as-code rules.
* **[YARA-X (VirusTotal)](https://virustotal.github.io/yara-x/)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara-x?style=social&color=white)](https://github.com/VirusTotal/yara-x/stargazers) — Next-generation open-source pattern-matching Swiss Army knife rewritten in Rust for identifying and classifying malware samples and memory artifacts.

### 🧠 Threat Intelligence Platforms (TIP) & Behavioral Anomaly Engines

* **[OpenCTI](https://opencti.io)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers) — Modern open-source Cyber Threat Intelligence platform structuring MITRE ATT&CK TTPs, indicators of compromise (IoCs), and automated connector feeds.
* **[MISP](https://misp-project.org)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers) — Leading open-source threat intelligence sharing platform for automatically correlating and distributing IoCs across SIEM and IDS sensors.

---

## 📊 Sector Overview & Market Dynamics

The global automated threat detection, **XDR**, and **SIEM** ecosystem represents a **$20+ billion combined market in 2026** (with XDR projected at ~$10.5B–$12.0B and SIEM at ~$8.4B–$8.8B), driven by AI-native SOC automation and agentic triage workflows. The sector exhibits a **moderately concentrated (oligopolistic) core**—where platform giants such as Microsoft, Palo Alto Networks, CrowdStrike, Cisco/Splunk, and Google Cloud command over 65% of enterprise XDR share—surrounded by a **partially fragmented periphery** of specialized NDR, UEBA, and detection-as-code challengers.

---

## ☁️ SaaS / Hosted Platforms

> Sorted by Company Size (Market Cap / Valuation / Revenue, descending).

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Automated Threat Detection (Foundry & AIP)](https://palantir.com)** | Enterprise intelligence and security operations platform fusing multi-source telemetry, ontology graphs, and AI agents for automated threat detection and response. | Starts at **~$1/user/month** (G-Cloud scoping) or custom enterprise capacity tiers (Medium / Large / XL) | **Free Developer / Builder tier** via `build.palantir.com` + **1–5 day AIP Bootcamps** for live PoC workflows | **~$405B–$440B** market cap (~$4.5B+ annual revenue) |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | AI-native Endpoint Detection & Response (EDR), XDR, and cloud threat detection platform powered by lightweight sensors, Threat Graph, and Charlotte AI. | Starts at **$59.99/device/year** (Falcon Go, up to 100 devices) or **$7.99/device/month** | **15-day free trial** for Falcon endpoint bundles (no credit card required) | **~$235B–$245B** market cap (~$4.81B–$5.75B revenue) |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous AI-powered cybersecurity platform delivering real-time endpoint, cloud, and identity threat prevention, detection, and Purple AI investigation. | Starts at **$69.99/endpoint/year** (Singularity Core) | **14-day free trial** (or **14–60 day** partner-led PoC evaluation) | **~$8.8B–$8.9B** market cap (~$1.10B TTM revenue) |
| **[Darktrace](https://darktrace.com)** | Self-learning Cyber AI platform modeling normal organizational behavior across network, cloud, email, and endpoints to detect and autonomously contain zero-day threats. | Starts at **~$30,000+/year** (custom annual enterprise subscription by device/module count) | **30-day free trial** via custom Proof of Concept (PoC) virtual/physical appliance | **$5.3B** acquisition valuation (~$690M revenue / ~$782M ARR) |
| **[Vectra AI](https://vectra.ai)** | AI-driven Network Detection and Response (NDR) and hybrid attack-signal intelligence platform uncovering stealthy lateral movement and credential abuse. | Starts at **custom enterprise quote** (scoped by protected IPs, cloud workloads, and SaaS apps) | **14–30 day** managed Proof of Concept (PoC) / security posture assessment | **$1.2B** valuation (~$120M–$180M est. revenue) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Automated-Threat-Detection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Automated-Threat-Detection&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Automated Threat Detection**! 🙏

If this curated list helped you discover a new XDR, SIEM, eBPF, NDR, or SOAR tool, please consider:
- ⭐ **Starring** this repository to help others find it
- 🍴 **Forking** and contributing your favorite threat detection tools
- 📢 **Sharing** it with your security team, SOC, or community
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 Contributing

Contributions are welcome! If you know of an open-source or commercial automated threat detection tool, SIEM, XDR, NDR, SOAR, or detection-as-code project that belongs on this list, please open a pull request or submit an issue.

## 📄 License

This repository is licensed under the [MIT License](LICENSE) (or check the repository's license file for details).

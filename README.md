# Awesome Automated Threat Detection [![Awesome](https://awesome.re)](https://awesome.re)

> A curated list of the best **open-source automated threat detection**, **XDR**, **SIEM**, **eBPF runtime security**, **NDR**, **SOAR**, and **detection-as-code** platforms—plus leading commercial **SaaS threat detection** solutions for modern Security Operations Centers (SOC).

🌟 **Star this repository if you find it useful!** 🌟

Whether you are building a self-hosted **SIEM / XDR** stack, deploying **eBPF kernel and container security** (Falco, Tetragon, Tracee), automating **incident response (SOAR)**, or writing portable **Sigma and YARA detection rules**, this directory helps security engineers, SOC analysts, and DevSecOps teams find the right tools quickly.



## Contents



- [Open-Source Software](#open-source-software)

  - [Unified XDR, SIEM & Threat Hunting Platforms (Sentinel / Splunk ES / CrowdStrike Alternatives)](#unified-xdr-siem--threat-hunting-platforms-sentinel--splunk-es--crowdstrike-alternatives)

  - [eBPF Runtime Security, Container & Kernel Threat Detection (Falco / Tetragon / Tracee)](#ebpf-runtime-security-container--kernel-threat-detection-falco--tetragon--tracee)

  - [Network Detection & Response (NDR), IDS/IPS & Packet Analysis (Darktrace / Vectra Alternatives)](#network-detection--response-ndr-idsips--packet-analysis-darktrace--vectra-alternatives)

  - [SOAR, Automated Incident Response & Endpoint Forensics (Cortex XSIAM Alternatives)](#soar-automated-incident-response--endpoint-forensics-cortex-xsiam-alternatives)

  - [Detection-as-Code, Threat Rules & Malware Scanning Engines (Sigma / YARA)](#detection-as-code-threat-rules--malware-scanning-engines-sigma--yara)

  - [Threat Intelligence Platforms (TIP) & Behavioral Anomaly Engines](#threat-intelligence-platforms-tip--behavioral-anomaly-engines)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### Unified XDR, SIEM & Threat Hunting Platforms (Sentinel / Splunk ES / CrowdStrike Alternatives)



* [Wazuh](https://wazuh.com) - Unified open-source XDR and SIEM platform providing automated threat detection, log analysis, file integrity monitoring (FIM), vulnerability detection, and active response across endpoints and cloud workloads. ([Source Code](https://github.com))

* [Security Onion](https://securityonionsolutions.com) - Free and open-source Linux distribution for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Wazuh, and Elasticsearch. ([Source Code](https://github.com))

* [OpenSearch Security Analytics](https://opensearch.org) - Community-driven open-source SIEM and threat detection engine featuring built-in Sigma rule support, threat intelligence feeds, and real-time alerting. ([Source Code](https://github.com))

* [Graylog Open](https://graylog.org) - Centralized open-source log management and SIEM foundation engineered for high-volume security telemetry ingestion, correlation rules, and automated threat alerting. ([Source Code](https://github.com))

* [osquery (Linux Foundation)](https://osquery.io) - Open-source SQL-powered operating system instrumentation and threat hunting framework for querying live processes, sockets, and persistence mechanisms across fleets. ([Source Code](https://github.com))



### eBPF Runtime Security, Container & Kernel Threat Detection (Falco / Tetragon / Tracee)



* [Falco (CNCF)](https://falco.org) - CNCF graduated cloud-native runtime security project utilizing eBPF and Linux kernel instrumentation to detect anomalous container, host, and Kubernetes behavior in real time. ([Source Code](https://github.com))

* [Tetragon (Cilium / Isovalent)](https://tetragon.io) - eBPF-based security observability and runtime enforcement engine providing real-time process execution, file access, and network socket monitoring with inline kernel-level blocking. ([Source Code](https://github.com))

* [Tracee (Aqua Security)](https://github.io) - Open-source runtime security and forensics tool built on eBPF for tracing Linux system calls, detecting behavioral attack patterns, and capturing artifacts. ([Source Code](https://github.com))

* [KubeArmor](https://kubearmor.io) - CNCF open-source cloud-native runtime security enforcement system restricting unwanted process, file, and network behavior inside Kubernetes pods and VMs. ([Source Code](https://github.com))



### Network Detection & Response (NDR), IDS/IPS & Packet Analysis (Darktrace / Vectra Alternatives)



* [Suricata](https://suricata.io) - High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine with TLS/HTTP protocol inspection and Lua scripting. ([Source Code](https://github.com))

* [Zeek (formerly Bro)](https://zeek.org) - Powerful open-source network security monitoring framework generating rich, structured transaction logs and behavioral anomaly scripts across network traffic. ([Source Code](https://github.com))

* [Malcolm (Idaho National Laboratory)](https://malcolm.fyi) - Comprehensive open-source network traffic analysis and NDR suite combining Zeek, Suricata, Arkime, and OpenSearch for automated threat detection. ([Source Code](https://github.com))

* [Arkime (formerly Moloch)](https://arkime.com) - Large-scale, open-source indexed packet capture (PCAP) and search system enabling rapid network forensic investigation. ([Source Code](https://github.com))

* [CrowdSec](https://crowdsec.net) - Collaborative, open-source behavioral IPS and WAF engine that analyzes logs in real time to detect and block active attacks using crowdsourced threat intelligence. ([Source Code](https://github.com))



### SOAR, Automated Incident Response & Endpoint Forensics (Cortex XSIAM Alternatives)



* [Shuffle](https://shuffler.io) - Open-source Security Orchestration, Automation, and Response (SOAR) platform connecting SIEM alerts, threat intel, EDR actions, and LLM triage workflows. ([Source Code](https://github.com))

* [Velociraptor](https://velociraptor.app) - Advanced open-source endpoint visibility, digital forensics, and incident response (DFIR) platform for automated threat hunting and containment across thousands of hosts. ([Source Code](https://github.com))

* [TheHive (Community / Open Core) & Cortex](https://github.com) - Open-source observable analysis and active response engine designed to automate threat enrichment and containment across security tools.

* [Tracecat](https://tracecat.com) - Open-source, AI-native security alert triage and SOAR automation platform built for modern security engineering teams. ([Source Code](https://github.com))



### Detection-as-Code, Threat Rules & Malware Scanning Engines (Sigma / YARA)



* [Sigma](https://sigmahq.io) - Generic, open-source signature format for SIEM systems enabling security teams to write portable detection-as-code rules once and convert them to Splunk, Sentinel, Elastic, and OpenSearch queries. ([Source Code](https://github.com))

* [YARA-X (VirusTotal)](https://github.io) - Next-generation open-source pattern-matching Swiss Army knife rewritten in Rust for identifying and classifying malware samples and memory artifacts. ([Source Code](https://github.com))

* [Chainsaw](https://github.com) - Rapid open-source forensic hunting tool for Windows Event Logs (EVTX) and MFT artifacts using built-in Sigma detection rules.

* [Matano](https://matano.dev) - Open-source serverless security lake platform for AWS ingesting high-volume cloud logs into Apache Iceberg and running real-time Python detection-as-code rules. ([Source Code](https://github.com))



### Threat Intelligence Platforms (TIP) & Behavioral Anomaly Engines



* [OpenCTI](https://opencti.io) - Modern open-source Cyber Threat Intelligence platform structuring MITRE ATT&CK TTPs, indicators of compromise (IoCs), and automated connector feeds. ([Source Code](https://github.com))

* [MISP (Malware Information Sharing Platform)](https://misp-project.org) - Leading open-source threat intelligence sharing platform for automatically correlating and distributing IoCs across SIEM and IDS sensors. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms



* [Palantir Automated Threat Detection (Foundry & AIP)](https://palantir.com) - Enterprise intelligence and security operations platform fusing multi-source telemetry, ontology graphs, and AI agents for automated threat detection and response.

* [CrowdStrike Falcon](https://crowdstrike.com) - AI-native Endpoint Detection & Response (EDR), XDR, and cloud threat detection platform powered by lightweight sensors, Threat Graph, and Charlotte AI.

* [SentinelOne Singularity](https://sentinelone.com) - Autonomous AI-powered cybersecurity platform delivering real-time endpoint, cloud, and identity threat prevention, detection, and Purple AI investigation.

* [Vectra AI](https://vectra.ai) - AI-driven Network Detection and Response (NDR) and hybrid attack-signal intelligence platform uncovering stealthy lateral movement and credential abuse.

* [Darktrace](https://darktrace.com) - Self-learning Cyber AI platform modeling normal organizational behavior across network, cloud, email, and endpoints to detect and autonomously contain zero-day threats.

---

## Contributing

Contributions are welcome! If you know of an open-source or commercial automated threat detection tool, SIEM, XDR, NDR, SOAR, or detection-as-code project that belongs on this list, please open a pull request or submit an issue.

## License

This repository is licensed under the [MIT License](LICENSE) (or check the repository's license file for details).

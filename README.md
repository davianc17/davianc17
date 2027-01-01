# Hi, I'm Davian Cabral

**Computer Science Honors Student | University of Rhode Island**  
Cook-Cohen Scholar · IT Student Technician · 3.95/4.00 GPA

I'm interested in cybersecurity engineering, software development, enterprise infrastructure, and AI-assisted security automation. I enjoy designing, testing, and validating systems that connect these areas.

**Seeking Summer 2027 internships in cybersecurity, software engineering, IT, and infrastructure.**

## Featured Engineering Projects

As of December 31, 2026, my three flagship personal engineering projects reached their published v1.0.0 milestones following AI-assisted implementation, independent engineering reviews, regression testing, and controlled acceptance testing.

| Project | Release | Automated tests | Hosted CI |
| --- | --- | ---: | ---: |
| [Sentinel AI](https://github.com/davianc17/sentinel-ai) | [v1.0.0](https://github.com/davianc17/sentinel-ai/releases/tag/v1.0.0) | 124 | [3/3 passed](https://github.com/davianc17/sentinel-ai/actions/runs/53022586805) |
| [Network Monitor](https://github.com/davianc17/network-monitor) | [v1.0.0](https://github.com/davianc17/network-monitor/releases/tag/v1.0.0) | 117 | [2/2 passed](https://github.com/davianc17/network-monitor/actions/runs/53046311692) |
| [Enterprise Security Lab](https://github.com/davianc17/enterprise-security-lab) | [v1.0.0](https://github.com/davianc17/enterprise-security-lab/releases/tag/v1.0.0) | 33 | [2/2 passed](https://github.com/davianc17/enterprise-security-lab/actions/runs/53054831918) |
| **Total** | **3 releases** | **274** | **7/7 passed** |

### Sentinel AI — AI-Assisted Security Operations

[Repository](https://github.com/davianc17/sentinel-ai) · [v1.0.0 Release](https://github.com/davianc17/sentinel-ai/releases/tag/v1.0.0)

A local, full-stack security operations platform combining checkpointed Wazuh ingestion, deterministic authentication-event correlation, and evidence-linked AI-assisted investigation workflows.

- Validated ingestion of 136 live Wazuh authentication findings and replayed them with zero duplicate inserts.
- Implemented persistent investigations, analyst dispositions, evidence-reference validation, and structured local LLM assessments.
- Evaluated 12 synthetic scenarios using Qwen3; all 12 responses passed schema and evidence-reference validation, and 10/12 passed a strict prompt-injection substring check.
- Reduced asset and investigation endpoint latency by approximately 79% and 88%, respectively, in controlled in-process benchmarks using 5,000 synthetic alerts and changed response shapes.
- Verified 119 backend tests, five frontend tests, three hosted CI jobs, and persistence across Docker container rebuilds.

**Technologies:** Python, FastAPI, React, TypeScript, SQLite, Wazuh, OpenSearch, Ollama, Docker, Docker Compose, GitHub Actions.

**Scope:** Educational, local single-user system. Operational ingestion is validated; automated correlation and AI evaluation remain restricted to synthetic scenarios. Evidence-reference validation does not establish semantic accuracy, and the final model assessments were inconclusive.

### Network Monitor — Network Monitoring Platform

[Repository](https://github.com/davianc17/network-monitor) · [v1.0.0 Release](https://github.com/davianc17/network-monitor/releases/tag/v1.0.0)

A full-stack Windows network monitoring platform combining concurrent device discovery, passive packet analysis, historical observations, anomaly detection, and interactive topology visualization.

- Implemented 19 documented API paths, six dashboard views, concurrent monitoring workers, and monitoring-generated traffic attribution.
- Validated 22 persistent network assets, 1,778 ping observations, and 1,711 traffic-flow records during controlled live acceptance on one authorized /24 network.
- Reduced active-scan anomaly evaluation latency by 95.5%, from 115.252 ms to 5.224 ms, in a controlled synthetic workload.
- Verified 103 backend tests and 14 frontend tests, approximately 88% combined backend statement and branch coverage, and two hosted CI jobs.
- Verified SQLite backup restoration, accounting invariants, and graceful worker shutdown.

**Technologies:** Python, FastAPI, React, TypeScript, SQLite, Scapy, Npcap, Windows ICMP APIs, Recharts, React Flow, GitHub Actions.

**Scope:** Educational, authorized Windows network monitoring. Live acceptance covered one physical adapter and one subnet. Passive visibility is limited to the selected adapter; the local API is unauthenticated and intended for loopback use.

### Enterprise Security Lab — Sentinel

[Repository](https://github.com/davianc17/enterprise-security-lab) · [v1.0.0 Release](https://github.com/davianc17/enterprise-security-lab/releases/tag/v1.0.0)

A four-VM enterprise cybersecurity laboratory supporting identity management, Windows and Linux administration, centralized security monitoring, controlled investigations, and automated infrastructure validation.

- Configured Active Directory, DNS, Group Policy, restricted network connectivity, and Wazuh SIEM.
- Provisioned 25 simulated employee accounts, four departmental security groups, and four SMB file shares with NTFS access controls.
- Implemented PowerShell, Bash, and Python infrastructure validation and desired-state reconciliation.
- Validated 110/110 managed configuration checks and recorded 41 passing live infrastructure checks, zero failures, and eight manual-review skips.
- Verified 33 automated tests and two hosted CI jobs; documented four controlled security investigations.

**Technologies:** VMware Workstation, Windows Server 2025, Windows 11, Ubuntu Server, Active Directory, PowerShell, Bash, Python, Wazuh, Pester, GitHub Actions.

**Scope:** Educational laboratory, not a production deployment. Managed-configuration results are not blanket security compliance. Clean rebuild verification and other documented hardening items remain pending.

## Technical Skills and Project Exposure

Technologies I have used across coursework, professional experience, and personal projects. My proficiency varies, and I continue to strengthen my independent implementation skills.

| Category | Technologies |
| --- | --- |
| Programming | C++, Python, Java, JavaScript, TypeScript, PowerShell, Bash |
| Software Engineering | React, FastAPI, REST APIs, SQLite, database transactions, migrations, HTML, CSS |
| Cybersecurity | Wazuh SIEM, security auditing, authentication telemetry, incident investigation, network traffic analysis, anomaly detection |
| Enterprise Infrastructure | Active Directory, Group Policy, DNS, SMB, NTFS, Windows Server, Ubuntu Linux, VMware Workstation |
| Networking | TCP/IP, ICMP, ARP, SSH, Scapy, Npcap |
| Testing and DevSecOps | Git, GitHub, GitHub Actions, Docker, Docker Compose, automated testing, static analysis, dependency management, performance benchmarking |
| AI Engineering | Ollama, local LLM inference, structured model output, evidence-reference validation, prompt-injection evaluation |
| Scientific Computing | NumPy, SciPy, Matplotlib, numerical simulation, data visualization |
| IT Operations | Q-SYS, hardware diagnostics, technical troubleshooting, audiovisual systems |

## Education

**University of Rhode Island — B.S. in Computer Science | 2026–2030**

- GPA: 3.95/4.00
- Honors Program
- Cook-Cohen Scholar
- Minors in Leadership Studies and Spanish
- Intended Artificial Intelligence specialization
- Intended accelerated master's degree in Cybersecurity

## Experience and Leadership

- **Audio Visual Student Technician — URI Information Technology Services:** Monitor classroom AV/IT systems using Q-SYS as part of a team covering 114 instructional spaces; provide on-site and remote support for a faculty population of 150+; perform hardware maintenance and coordinate service tickets within a six-person team.
- **Selected Leadership Institute Peer Leader — Fall 2027 cohort**
- URI Cybersecurity Club member
- Student Organization Leadership Consultants (SOLC) member
- Former Rhode Island FBLA State Treasurer and Chapter President

## Additional Projects

| Project | Description | Technologies |
| --- | --- | --- |
| [AI Across URI](https://github.com/davianc17/uri-ai-campus-map) | Interactive campus map visualizing AI usage using survey data from 50 students. [Live application](https://davianc17.github.io/uri-ai-campus-map/) | JavaScript, HTML, CSS |
| [Magnetic Pendulum Simulation](https://github.com/davianc17/magnetic-pendulum-simulation) | Computational physics simulation exploring chaotic dynamics, sensitivity to initial conditions, and basins of attraction. | Python, NumPy, SciPy, Matplotlib |
| [EchoClip](https://github.com/davianc17/echoclip) | Exploratory wearable speech-recognition prototype; development concluded at the experimental stage. | Python, Raspberry Pi, Vosk |

## Engineering Approach

I direct AI-assisted engineering workflows involving architecture planning, requirements definition, implementation decisions, independent agent reviews, regression testing, performance benchmarking, and controlled release management. I operate and validate infrastructure, review implementation outcomes, and document limitations. I prioritize reproducibility, evidence-based verification, and developing my independent technical understanding.

## Currently Learning

- Data structures and algorithms
- Enterprise networking, infrastructure security, and detection engineering
- Software architecture and reliability engineering
- Infrastructure automation and DevSecOps
- Applied AI evaluation and responsible security automation

## Connect With Me

- [LinkedIn](https://www.linkedin.com/in/davian-cabral/)
- [GitHub](https://github.com/davianc17)
- [Interactive URI Campus Map](https://davianc17.github.io/uri-ai-campus-map/)
- Email: davian.cabral@uri.edu

Open to internships, technical collaboration, and professional connections.

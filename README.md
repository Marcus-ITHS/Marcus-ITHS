# Marcus Österlind

**IT Security Specialist Student | DevSecOps, Infrastructure & Incident Response | Gothenburg, Sweden**

Final-year **IT Security Specialist** student at IT-Högskolan in Gothenburg (400 YH credits, **SeQF Level 6**, graduating June 2027). I have been tinkering with computers, networks, and how systems work under the hood for over 25 years, and I learn best by building, hardening, and breaking lab environments myself.

Before switching careers into cybersecurity, I spent ten years working in high-stakes public and regulated environments within the **Swedish Prison & Probation Service (National Transport Unit, NTE)** and **LSS**, bringing practical experience in strict security protocols, confidentiality, risk assessment, and structured work under pressure.

### Availability (2027)
- **LIA 2 (Internship & Degree Project):** Available from **February 15, 2027** (weeks 7–23, 17 weeks) — with full flexibility to extend or continue directly after graduation on **June 11, 2027**.
- **Graduate / Trainee / Junior Roles:** Available from **June–September 2027** (DevSecOps, Platform/Cloud Security, SOC/Blue Team, or Infrastructure).

---

### Recent Practical Experience (LIA 1 — Autumn 2026)
**DevOps / DevSecOps Intern** — *Swedish e-Health SaaS Company (Cloud EHR, NMI) | Platform & Security Team*
- Built and verified **30 automated CI/CD security gates** in Bitbucket Pipelines (`Gitleaks`, `Trivy`, `Syft/SBOM`, `Checkov`, `TFLint`, `OpenVEX`) in an isolated reference repository using 100% synthetic test data, validated with positive and negative (*Fail-Closed*) tests.
- Worked hands-on translating regulatory requirements (**ISO/IEC 27001**, **GDPR**, **Swedish Cybersecurity Act / NIS2 / MCFFS 2026:11**, **Patient Data Act / PDL**, **NMI**, and **EU MDR Class IIa / EU AI Act**) into technical controls and STRIDE threat models (`OWASP Threat Dragon`).
- Designed a log-separation architecture (`Vector` + immutable `S3 WORM`) separating 7-day anonymized troubleshooting logs from 5-year legally mandated access logs.
- Performed passive DNS & email security assessments (`SPF`, `DKIM`, `DMARC`) with ready-to-apply `Terraform` remediation, deployed local `Docker`/`WSL2` test stacks (`PostgreSQL`, `Swagger/OpenAPI`, `JWT`), and followed live vulnerability patching and incident coordination.

---

### Home Lab & Technical Projects
- **4-Pillar DevSecOps & Compliance Lab:** Connected `Terraform` (provisioning/firewall), `Ansible` (hardening), `K3s Kubernetes` (`Argo CD`, `Kyverno`), and `Wazuh SIEM` across workstation and home server with structured `NIST OSCAL` assurance evidence. Public repo: [nordic-ehalsa-security-gates](https://github.com/Marcus-ITHS/nordic-ehalsa-security-gates).
- **BASTION — Agentic AI-SecOps Security Controls:** Deterministic, fail-closed security controls for local AI agents (PlanTERS Early Fence & FIDES IPI gate, 42-instruction cBPF `seccomp` + `bubblewrap` sandboxing, `slirp4netns` + `nftables`, hardware PQ `age`/`sops` `memfd` brokering, linear-time `RE2` DLP & OASIS SARIF v2.1.0 assurance suite). Public repo: [bastion-agentic-security-controls](https://github.com/Marcus-ITHS/bastion-agentic-security-controls).
- **Zero-Trust Remote Access (Mesh-VPN Bastion):** Built a zero-exposed-LAN remote access architecture (`Windows 11 Pro` + `WSL2 Kali`) over encrypted Mesh-VPN using key-only `OpenSSH (Ed25519)`, `ProxyJump`, hardened RDP with custom PKI certificate, and automated `PowerShell`/`Bash` verification scripts.
- **"Grand Lab" Network & DFIR Environment:** Managed switch configured with **Port-Mirroring (SPAN)** feeding `Security Onion` and `Wireshark`, alongside isolated `VMware` analysis VMs (`Kali`, `SIFT`, `REMnux`) and custom `Python` scripts for log and AI security controls.

---

### Core Stack & Coursework
- **Platform & DevSecOps:** `Linux (Ubuntu/Kali)` · `Windows 11/Server` · `Docker` · `Kubernetes (K3s)` · `Terraform` · `Ansible` · `Git` · `GitHub Actions` · `Bitbucket Pipelines` · `Argo CD` · `Kyverno`
- **Security & Monitoring:** `Wazuh SIEM` · `OpenSearch` · `Security Onion` · `Wireshark` · `SIFT/REMnux` · `bubblewrap / seccomp` · `Gitleaks` · `Trivy` · `Syft (SBOM)` · `Checkov` · `OWASP Threat Dragon` · `SPAN` · `SPF/DKIM/DMARC`
- **Code & Data:** `Python` · `Bash` · `PowerShell` · `SQL (PostgreSQL)` · `REST / OpenAPI`
- **Compliance & GRC:** `ISO/IEC 27001` · `NIS2 / MCFFS 2026:11` · `GDPR` · `EU CRA` · `PDL / NMI` · `EU MDR Class IIa` · `EU AI Act` · `NIST OSCAL`
- **Core Coursework (IT-Högskolan):** Operating Systems (Linux & Windows), Networking, Python, Virtualization & Cloud, Cryptography, Malware Analysis, Threat Intelligence, Traceability (SIEM/OpenSearch), Incident Response.

---

### Continuous Learning & 2027 Certification Track
- **HackTheBox Academy:** Completed *Junior Cybersecurity Analyst* & *SOC Analyst* job-role paths (active subscription; preparing for **HTB CDSA**).
- **Cloud & IaC (2027 Targets):** Preparing for **Microsoft SC-500 / SC-200** and **HashiCorp Terraform Associate (004)**.

---

### Contact
- **LinkedIn:** [linkedin.com/in/marcusosterlind](https://www.linkedin.com/in/marcusosterlind) *(best way to reach me for LIA 2, thesis projects, or 2027 roles — direct email & references provided on request)*

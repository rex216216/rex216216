<!--
GitHub profile README — paste into rex216216/rex216216/README.md
Upload the assets from github-assets/ (banner.svg, diagrams, certification badges) to the profile repo under assets/.
Set avatar.png as your GitHub profile picture (Settings → Profile → Profile picture).
Updated: 29 December 2026
-->

<div align="center">
  <img src="./assets/banner.svg" alt="Yeung Nok Yung (Rex) — Security Engineering, AppSec, Cloud" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/rex216216"><img src="https://img.shields.io/badge/GitHub-rex216216-0F172A?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="mailto:rexyeunghk2003@gmail.com"><img src="https://img.shields.io/badge/Email-rexyeunghk2003%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/rex216216/ctf-writeups"><img src="https://img.shields.io/badge/CTF-Write--ups-0F172A?style=flat-square" alt="CTF write-ups"></a>
</p>

<p align="center">
  <b>Security engineering · AppSec · cloud</b> &nbsp;|&nbsp; PQC &nbsp;|&nbsp; AI security &nbsp;|&nbsp; CTF
</p>

---

## Hi, I'm Rex

**BEng in Computer Science with Extended Major in Artificial Intelligence** at **HKUST**, with a **Mathematics minor** — Class of 2028. Exchange at **Aalto University, Finland** (Spring 2027).

I learn by building and breaking systems — post-quantum SSH gateways, CodeQL/Semgrep SAST, and serverless cloud security architecture. Previously at **HKUST ITSO** as a Cybersecurity Intern (PQC research) and SAST Engineer (part-time); **CompTIA Security+** certified (SY0-701, Dec 2026).

**Beyond security:** I enjoy anime, video games (especially FPS and racing games), and learning Japanese as a beginner. I also occasionally work through hands-on security labs, and I serve as the Publication and Promotion Secretary on the 2026–27 Executive Committee of the Computer Science and Engineering Students' Society, HKUSTSU (CSESS).

**Open to:** Summer 2027 security internships · 2028 graduate roles in security engineering, AppSec, or cloud security.

## Featured work

### [CodeQL Security Analysis Portfolio](https://github.com/rex216216/codeql-security-portfolio)

<a href="https://github.com/rex216216/codeql-security-portfolio">
  <img src="https://raw.githubusercontent.com/rex216216/codeql-security-portfolio/main/screenshots/github-security-alerts.png" alt="CodeQL security alerts" width="100%" />
</a>

Custom CodeQL queries (Python/C++), structural and taint-tracking queries, CI/CD integration, and a CodeQL vs Semgrep comparison across five languages (209 raw detections → 74 records / 55 categories).

`CodeQL` `Semgrep` `SAST` `GitHub Actions`

### [PQC SSH Gateway Evaluation](https://github.com/rex216216/Post_Quantum_Cryptography_Research)

<a href="https://github.com/rex216216/Post_Quantum_Cryptography_Research">
  <img src="./assets/pqc-diagram.svg" alt="PQC SSH gateway testbed" width="100%" />
</a>

Enterprise feasibility study of NIST ML-KEM (FIPS 203) and ML-DSA (FIPS 204) for SSH bastions and Web PKI — +2.05% latency, +22.1% wire overhead, +1.95% CPU, ML-DSA chain validation, and a migration runbook.

`PQC` `ML-KEM` `ML-DSA` `OpenSSH` `PKI`

### [Credit Cert Platform — AWS Serverless Trust Authority](https://github.com/rex216216/credit-cert-platform)

<a href="https://github.com/rex216216/credit-cert-platform">
  <img src="./assets/credit-cert-architecture.svg" alt="Credit Cert Platform AWS architecture" width="100%" />
</a>

Serverless AWS trust authority issuing **HMAC-SHA-256 credit-rating certificates** with per-company KMS keys. Re-issuance rotates the key and invalidates old certificates. Enforces separation of duties across **17 IAM roles** (only Issue can `GenerateMac`, only Verify can `VerifyMac`), per-company SME isolation, API-key/IP allowlist, PDF purge, 48-hour result expiry, CloudTrail/CloudWatch audit logging, and **88 offline tests**.

`AWS` `KMS` `Lambda` `API Gateway` `Cognito` `DynamoDB` `S3` `CloudTrail`

### [CTF Write-ups](https://github.com/rex216216/ctf-writeups)

CTF write-ups covering methods, concepts, and flag locations. Currently features HKCERT CTF 2026 with Team T0460 (final rank 24) — 46 documents covering all **51 scoreboard achievements** (+ 2 station-local extras) across Unity/protocol reverse engineering, forensics, web exploitation, cryptography, AI security, and cloud — with more events to come.

`CTF` `Reverse Engineering` `Forensics` `Web Security` `Cryptography` `AI Security` `Cloud`

## Experience

- **Cybersecurity Intern (Post-Quantum Cryptography Research)** — HKUST ITSO · Jun–Aug 2026
- **SAST Engineer (Part-Time)** — HKUST ITSO · Sep–Nov 2026
- **HKCERT CTF 2026** — Team Who Is Json (T0460) · 7th Tertiary Group · 24th overall qualifying round · [write-ups](https://github.com/rex216216/ctf-writeups/blob/main/hkcert-ctf-2026/README.md)

## Certifications

<table>
<tr>
<td width="33%" align="center" valign="top">
  <img src="./assets/certificate-of-cloud-security-knowledge-v-5.png" alt="CCSK v5 badge" width="96" />
  <br><br>
  <b>Certificate of Cloud Security Knowledge (CCSK v5)</b>
  <br>
  <sub>Cloud Security Alliance · Sep 2026</sub>
</td>
<td width="33%" align="center" valign="top">
  <img src="./assets/google-cybersecurity-professional-certificate-v-2.png" alt="Google Cybersecurity Professional Certificate badge" width="104" />
  <br><br>
  <b>Google Cybersecurity Professional Certificate</b>
  <br>
  <sub>Coursera / Google · Jul 2026</sub>
</td>
<td width="33%" align="center" valign="top">
  <img src="./assets/comptia-security-ce-certification.png" alt="CompTIA Security+ Certified badge" width="96" />
  <br><br>
  <b>CompTIA Security+ (SY0-701)</b>
  <br>
  <sub>CompTIA · Dec 2026</sub>
</td>
</tr>
</table>

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-0F172A?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C%2B%2B-0F172A?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/AWS-0F172A?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Linux-0F172A?style=flat-square&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Docker-0F172A?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Git-0F172A?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/CodeQL-0F172A?style=flat-square" alt="CodeQL">
  <img src="https://img.shields.io/badge/Semgrep-0F172A?style=flat-square" alt="Semgrep">
</p>

## Connect

<p>
  <a href="https://github.com/rex216216"><img src="https://img.shields.io/badge/GitHub-rex216216-0F172A?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="mailto:rexyeunghk2003@gmail.com"><img src="https://img.shields.io/badge/Email-rexyeunghk2003%40gmail.com-0F172A?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<sub>Hong Kong · The Hong Kong University of Science and Technology · Aalto University exchange Spring 2027 · Security engineering, AppSec & cloud.</sub>

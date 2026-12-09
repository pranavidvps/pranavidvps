<h1 align="center">Digital Forensics & Incident Response</h1>
<h3 align="center">Memory · Disk · Evidence Handling</h3>

<p align="center">
  <a href="https://github.com/pranavidvps/forensics-portfolio"><img src="https://img.shields.io/badge/Portfolio-forensics--portfolio-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio"></a>
</p>

---

### About

I investigate digital evidence the way a court would expect: hash first, preserve
the raw output, and keep every conclusion traceable to the artifact it came from.
I build small Python tools that make that repeatable, and I measure them honestly,
including their false positives.

- 🔎 Looking for: **SOC / DFIR analyst** roles
- 📚 Currently: running my Volatility triage tool on MemLabs images and working the NIST CFReDS Data Leakage case in Autopsy

---

### Featured work

| Project | What it shows | Status |
|---|---|---|
| [**Memory triage (Volatility 3)**](https://github.com/pranavidvps/forensics-portfolio/tree/main/memory-forensics) | Runs 5 plugins, preserves hashed read-only evidence, refuses tampered input, flags injection, abnormal parents, hidden processes and external connections | Built · 48 tests · MemLabs runs in progress |
| [**LSB steganalysis**](https://github.com/pranavidvps/forensics-portfolio/tree/main/steganography) | Found the classic chi-square test flags **28%** of clean images; designed a calibrated variant with **0%** false positives on held-out data | Done |
| **Disk forensics (Autopsy)** | NIST CFReDS Data Leakage case: USB, registry, browser and email artifacts → timeline → report | In progress |
| **Evidence acquisition (FTK Imager)** | Raw + E01 imaging, MD5/SHA-1/SHA-256 verification, chain of custody | In progress |

---

### Toolkit

**Forensics**
<img src="https://img.shields.io/badge/Volatility_3-555555?style=flat-square" alt="Volatility 3">
<img src="https://img.shields.io/badge/Autopsy-555555?style=flat-square" alt="Autopsy">
<img src="https://img.shields.io/badge/FTK_Imager-555555?style=flat-square" alt="FTK Imager">
<img src="https://img.shields.io/badge/OpenStego-555555?style=flat-square" alt="OpenStego">

**Languages & platforms**
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Windows_internals-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">

**Practices**
Evidence integrity & chain of custody · Timeline analysis · Process-tree anomaly hunting · Writing findings non-specialists can act on

---

<p align="center"><sub>Open to feedback on any write-up: open an issue on the repo.</sub></p>

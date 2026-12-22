<h1 align="center">Digital Forensics · Security · Applied ML</h1>
<h3 align="center">Memory · Disk · Evidence Handling · Python · Computer Vision</h3>

<p align="center">
  <a href="https://github.com/pranavidvps/forensics-portfolio"><img src="https://img.shields.io/badge/Forensics-portfolio-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Forensics portfolio"></a>
  <a href="https://github.com/pranavidvps/projects"><img src="https://img.shields.io/badge/Projects-AI_security_%26_ML-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Projects: AI security and ML"></a>
</p>

---

### About

I build tools that turn messy evidence into conclusions someone can trust. That
means hashing before I touch anything, keeping raw output, and tying every finding
to the artifact it came from. In machine learning it means benchmarking honestly,
reporting what the model *can't* do, and never quoting a number without saying how
it was measured.

Forensics is where I'm going deepest. Everything I've built there uses Python,
testing, data analysis and clear writing, so it carries over to security, data and
engineering roles too.

- 🎯 **Looking for:** entry-level **SOC / DFIR analyst** roles first; also open to
  **security analyst**, **Python developer** and **data / ML engineer** roles
- 📚 **Currently:** running my Volatility triage tool on MemLabs images and working
  the NIST CFReDS Data Leakage case in Autopsy

---

### Featured work

#### 🔎 Digital forensics & incident response

| Project | What it shows | Status |
|---|---|---|
| [**Memory triage (Volatility 3)**](https://github.com/pranavidvps/forensics-portfolio/tree/main/memory-forensics) | Runs 5 plugins, preserves hashed read-only evidence, refuses tampered input, flags injection, abnormal parents, hidden processes and external connections | Built · 48 tests · MemLabs runs in progress |
| [**LSB steganalysis**](https://github.com/pranavidvps/forensics-portfolio/tree/main/steganography) | Found the classic chi-square test flags **28%** of clean images; designed a calibrated variant with **0%** false positives on held-out data | Done |
| **Disk forensics (Autopsy)** | NIST CFReDS Data Leakage case: USB, registry, browser and email artifacts → timeline → report | In progress |
| **Evidence acquisition (FTK Imager)** | Raw + E01 imaging, MD5/SHA-1/SHA-256 verification, chain of custody | In progress |

#### 🛡️ AI security & threat detection

| Project | What it shows | Status |
|---|---|---|
| [**Honeytoken monitoring for AI agents**](https://github.com/pranavidvps/projects/tree/main/honeytoken-monitor) | *Team project.* Catches AI agents leaking secrets: planted HMAC-verifiable canary keys, 35 engineered features over email/HTTP/DB tool calls, five classifiers compared. Random Forest reaches **0.95 F1** on synthetic data and **0.91** on real AgentDojo calls. It also documents the 35% false-positive rate on real traffic and a bypass with tampered tokens, plus the strict rule that closes it. Ships with a Streamlit dashboard and 23 tests | Done |

#### 🤟 Applied machine learning & computer vision

| Project | What it shows | Status |
|---|---|---|
| [**SignBridge AI**](https://github.com/pranavidvps/projects/tree/main/signbridge-ai) | Real-time Indian Sign Language fingerspelling recognition from a webcam. OpenCV + MediaPipe hand landmarks → 127-feature pipeline → classifier, with a learning mode and a continuous transcript mode | Working app |
| ↳ Model benchmarking | Compared Random Forest, SVM, MLP and a PyTorch 1D-CNN; **99.9%** test accuracy on a held-out split. The README spells out that this split is not signer-independent | Done |
| ↳ LLM coaching | Optional Gemini coach that combines a local per-letter knowledge base with live joint-angle measurements to give specific feedback | Built |
| ↳ Conditional GAN experiment | Trained a PyTorch cGAN to generate landmark samples and diagnosed why it fails: generated diversity ≈0.015 vs 0.183 for real data | Analysed |

---

### Toolkit

**Forensics & security**
<img src="https://img.shields.io/badge/Volatility_3-555555?style=flat-square" alt="Volatility 3">
<img src="https://img.shields.io/badge/Autopsy-555555?style=flat-square" alt="Autopsy">
<img src="https://img.shields.io/badge/FTK_Imager-555555?style=flat-square" alt="FTK Imager">
<img src="https://img.shields.io/badge/OpenStego-555555?style=flat-square" alt="OpenStego">

**Languages & platforms**
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Windows_internals-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">

**Machine learning & data**
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white" alt="MediaPipe">
<img src="https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API">
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">

**How I work**
Evidence integrity & chain of custody · Timeline analysis · Process-tree anomaly hunting ·
Detection engineering & false-positive analysis · Leakage-aware model evaluation ·
Automated testing ·
Writing findings non-specialists can act on

---

<p align="center"><sub>Open to feedback on any project: open an issue on the repo.</sub></p>

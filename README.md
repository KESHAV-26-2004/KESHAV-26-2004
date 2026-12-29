<p align="center">
  <img src="https://raw.githubusercontent.com/KESHAV-26-2004/KESHAV-26-2004/main/assets/banner.jpg" alt="Keshav Verma — Full-Stack Architecture & AI Vision Systems" width="100%" />
</p>

<div align="center">

# Keshav Verma

**B.Tech Computer Science & Engineering · Bennett University**  
*Full-Stack Mobile & Web Systems · Applied AI & NLP · Computer Vision Pipelines · Reinforcement Learning*

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://keshav-developer.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/keshav262004)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:keshukumar49@gmail.com)
[![FlatLedger Live](https://img.shields.io/badge/FlatLedger_PWA-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flatledger-keshav.web.app/)
[![VaaniMed Live](https://img.shields.io/badge/VaaniMed_Demo-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://vannimed.vercel.app/)

</div>

---

> *"I build complete, production-oriented software systems from scratch — combining scalable backend architecture, applied deep learning, computer vision pipelines, and responsive mobile/web interfaces."*

---

### 🚀 Flagship Engineering Showcase

#### 1. **FlatLedger** — Shared Villa Expense & Algorithmic Debt Settlement
- **Architecture:** Flutter + Riverpod mobile/web client backed by a TypeScript/Express API on Google Cloud Run, Firebase Auth, and Cloud Firestore.
- **Verified Benchmarks:**
  - `100.0%` payload body saved via weak ETag `304` (`8,194 B → 0 B` on `/expenses`, `0` Firestore reads on `/home`).
  - In-memory LRU cache (`/home`): Cold `p50 = 32.92 ms` (`101.1` avg DB reads) → Warm `p50 = 0.01 ms` (`0` DB reads).
  - Concurrency safety: `20` simultaneous identical `POST`s with same idempotency key → `1` expense, `1` obligation, exact `100 INR` owed (`0` duplicates, `0` balance drift).
  - CI & Testing: `44` Flutter tests (`flutter analyze` clean), `52` backend unit/security tests, multi-stage Docker build.
- **Links:** [GitHub](https://github.com/KESHAV-26-2004/FlatLedger) · [Live PWA](https://flatledger-keshav.web.app/) · [Android APK](https://github.com/KESHAV-26-2004/FlatLedger/releases)

#### 2. **VaaniMed** — Multilingual Voice-First Clinical Intake & Neuro-Symbolic Triage
- **Architecture:** React + TypeScript frontend (Vercel) paired with a FastAPI Python backend (Google Cloud Run) integrating Groq LPU ASR/LLM, Mistral AI, and Microsoft Edge-TTS.
- **Links:** [GitHub](https://github.com/KESHAV-26-2004/VaaniMed) · [Live Demo](https://vannimed.vercel.app/)

---

### 📌 Selected Systems & Research Projects

| Domain | Project | What It Does | Core Stack | Links |
| :--- | :--- | :--- | :--- | :--- |
| **Computer Vision** | **Advanced-ISP-Pipeline** | 6-stage software Image Signal Processor converting RAW Bayer sensor data to calibrated sRGB (linearization, Malvar-He-Cutler demosaicing, $3\times3$ CCM, gamma, denoising) | `Python` `OpenCV` `NumPy` `RawPy` | [Repo](https://github.com/KESHAV-26-2004/Advanced-ISP-Pipeline) |
| **AI Privacy** | **Deep Adaptive Image Anonymizer** | Context-aware PII detection and adaptive redaction/inpainting using an EfficientNet backbone exported to ONNX Runtime | `PyTorch` `EfficientNet` `ONNX` `OpenCV` | [Repo](https://github.com/KESHAV-26-2004/deep-adaptive-image-anonymizer) |
| **AI & NLP** | **AI Insight Pipeline** | Automated CSV profiling, sentiment detection, statistical correlation discovery, and GPT-2 narrative report generation | `PyTorch` `Transformers` `GPT-2` `Pandas` | [Repo](https://github.com/KESHAV-26-2004/ai_insight_pipeline) |
| **Reinforcement Learning** | **GoUp-RL** | 4-stage curriculum-trained Double DQN agent mastering a custom 2D vertical platformer | `PyTorch` `Gymnasium` `Pygame` `NumPy` | [Repo](https://github.com/KESHAV-26-2004/GoUp-RL) |
| **Game & WebAssembly** | **GO UP + GoUp-Deploy** | 2D vertical procedural platformer compiled to browser WebAssembly via Pygbag and Windows `.exe` via PyInstaller | `Python` `Pygame` `Pygbag` `PyInstaller` | [Play Online](https://keshav-26-2004.github.io/GoUp-Deploy/) · [Source](https://github.com/KESHAV-26-2004/GOUP) |
| **Full-Stack Web** | **Clinic Management System** | Full-stack outpatient platform managing patient queues, visits, e-prescriptions, and billing workflows | `React` `Node.js` `Express` `SQLite` | [Repo](https://github.com/KESHAV-26-2004/clinic-management-system) |
| **Mobile Logistics** | **Campus Laundry App** | Dual-portal (Student & Staff) campus laundry order placement and real-time lifecycle tracking | `Flutter` `Firebase Auth` `Cloud Firestore` | [Repo](https://github.com/KESHAV-26-2004/laundry-app) |

---

### 🛠️ Technical Toolchain

| Category | Technologies |
| :--- | :--- |
| **Languages** | `Dart` `TypeScript` `JavaScript` `Python` `Java` `SQL` `C++` |
| **Mobile & Frontend** | `Flutter` `Riverpod` `React` `Next.js` `Tailwind CSS` |
| **Backend & Cloud** | `Node.js` `Express` `FastAPI` `Firebase Auth` `Cloud Firestore` `PostgreSQL` `SQLite` `Cloud Run` |
| **AI / ML & Vision** | `PyTorch` `Hugging Face Transformers` `Groq / Mistral` `OpenCV` `ONNX Runtime` `NumPy` `Pandas` |
| **DevOps & Tooling** | `Docker` `GitHub Actions` `Vercel` `Git` `Linux` |

---

### 🐍 Contribution Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KESHAV-26-2004/KESHAV-26-2004/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/KESHAV-26-2004/KESHAV-26-2004/output/github-contribution-grid-snake.svg">
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/KESHAV-26-2004/KESHAV-26-2004/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</p>

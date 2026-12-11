# Hi, I'm Anthony Reddy 👋

**Junior AI Engineer | Speech AI · Local LLMs · Multimodal Pipelines**

I build practical AI applications with a focus on speech processing, privacy-aware inference, and dependable workflows. I bring hands-on Python experience and more than four years in enterprise database operations at Tata Consultancy Services.

## Featured projects

### Career OS · Private repository
A Python workspace for career review and evidence management. It pairs a resume reviewer with a local MongoDB fact vault and cited search over notes and PDFs. The fact vault gates publication on approved claims and qualifying evidence. Private reference PDFs stay local, and a sandbox supports testing with synthetic data.

### Rapporteur · Private project
A Windows meeting assistant that uses Whisper and Pyannote to transcribe audio and identify who spoke when. A local language model drafts minutes with decisions and action items linked to transcript lines. Reviewers can edit and approve the minutes before sending them. Live Google Meet capture is still under validation.

### [Session Scribe](https://github.com/anthonyred/Session_Scribe)
A Windows desktop app that turns event audio and video into reviewed, speaker-organized transcripts. It combines local Whisper and optional NVIDIA Riva transcription, Pyannote diarization, approval and chronological collation, and resumable processing. Its privacy architecture keeps event media aliases separate from names and stores enrolled voice identities and biometrics in an encrypted local vault.

[Architecture and data flow](https://github.com/anthonyred/Session_Scribe/blob/main/docs/architecture.md)

### [PII Shield](https://github.com/anthonyred/pii-shield)
A local Windows GUI and CLI utility for sanitizing DOCX and PDF documents before they are shared. It masks configured personal identifiers, preserves the source document, and writes sanitized copies and a redaction ledger to a centralized local vault.

### [HirePulse AI](https://github.com/anthonyred/HirePulse-AI)
A resume review and job-matching tool with privacy-aware local or cloud inference.

- Masks phone, email, name, and profile URLs before sending text to a cloud model.
- Switches between local Ollama and Groq inference.
- Scores resume-to-job overlap with sentence-transformer embeddings and cosine similarity.
- Produces a 0–100 hiring-bar assessment, line-by-line rewrite suggestions, and targeted 75-word outreach drafts.

[Planned broader platform roadmap](https://github.com/anthonyred/HirePulse-AI/blob/main/PORTFOLIO.md)

### [ShopLedger](https://github.com/anthonyred/ShopLedger)
Billing, inventory, invoicing, and customer ledger application.

## Technical focus

- **Languages:** Python, Rust, SQL, PowerShell, Bash
- **Speech and ML:** faster-whisper, Whisper, PyTorch, Pyannote, Hugging Face, Sentence-Transformers, CUDA
- **LLM engineering:** Ollama, Groq API, prompt engineering, structured extraction, semantic search, quantization
- **Backend and data:** FastAPI, Streamlit, MongoDB Atlas, SQLite, Docker
- **Systems:** local privacy tooling, SAP database administration, backup and recovery, incident response, SLA operations

## Experience

**Operations & Process Lead — Component Manufacturing, Hyderabad** · Mar 2025–Mar 2026  
Led production scheduling and order coordination; improved shipment turnaround by 20%.

**SAP Database Administrator / Backup Lead — Tata Consultancy Services, Hyderabad** · Nov 2020–Mar 2025  
Handled 80–120 support tickets weekly with 99%+ SLA adherence, coordinated a 10-person shift, and mentored incoming engineers.

## Connect

[LinkedIn](https://www.linkedin.com/in/anthony-reddy/) · [GitHub](https://github.com/anthonyred)

---

*Project-specific setup and implementation details are documented in each repository.*

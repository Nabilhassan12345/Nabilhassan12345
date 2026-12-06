# Nabil Hassan

**Independent AI engineer & founder in Istanbul.** Building **[PromptReel](https://promptreel.online)**, a footage-aware agentic video editor.  
Final-year Management Information Systems student at Istanbul Medipol University (2027).

[PromptReel](https://promptreel.online) · [X (@nabilmomdali)](https://x.com/nabilmomdali) · [LinkedIn](https://www.linkedin.com/in/nabil-hassan-m-003751299) · [Email](mailto:nabilhassanmohamedali@gmail.com)

---

## Currently Building: [PromptReel](https://promptreel.online)

PromptReel is a footage-aware agentic video editor ([live waitlist & interactive browser preview](https://promptreel.online); full monorepo in private active development).

- **Deterministic ops architecture:** Instead of generating brittle editing code, the LLM assistant emits Zod-validated structured operations (`trim_intro`, `remove_silence`, `add_captions`, etc.) onto a deterministic JSON timeline shared with 69+ manual inspector controls (keyframes, color grading, audio ducking, motion graphics).
- **Unified render pipeline:** AI edits and manual timeline edits write to the same operation log and render server-side through 6 BullMQ + Redis worker queues, Remotion 4, and FFmpeg to Cloudflare R2 (resumable tus uploads, NestJS 11 API, PostgreSQL/Prisma, Whisper + multimodal content intelligence).

---

## Open Source & Recognition

- **Merged into [andrewyng/openworker — PR #660](https://github.com/andrewyng/openworker/pull/660):** Fixed Slack `"Add to Slack"` dead-ending on `"not signed in"` for expired cloud sessions by resolving the state divergence between `cloud.status()` and `begin_managed_connect()`, adding auto-resumed OAuth sign-in recovery without introducing blocking `httpx` calls in async poll routes, and adding frontend (Vitest) + backend (pytest) contract tests.
- **[OneUptime/oneuptime — PR #13004](https://github.com/OneUptime/oneuptime/pull/13004) (Open):** Pass bundled probe passive receiver settings from `config.env` in Docker Compose.
- **Microsoft Türkiye AI Innovators Program:** Artificial Intelligence Intern (Apr–Aug 2026).
- **Hackathons:** 1st Place, Agora Voice AI Hackathon Istanbul · 2nd Place, AImpact Hackathon · 3rd Place / Finalist, Wiro AI Hackathon.

---

## Selected Public Repositories

### [Video Editorial Intelligence](https://github.com/Nabilhassan12345/video-editorial-intelligence)
The open-source retention measurement pipeline behind my video editing work. Multi-head DistilBERT + PEFT LoRA model (0.67% trainable parameters) trained on **55,587 real video samples** with measured audience-retention curves (TikTok Creative Center ads, vRetention, TikTok hooks). Evaluated on a leakage-free transitive union-find group split of 7,352 held-out samples with masked drop-off loss ablations to catch source shortcuts, running at **4.4 ms/segment** on a T4 GPU inside an FFmpeg-to-report pipeline with React/Node and Azure ML workflows.

<img src="assets/video-editorial-intelligence.gif" width="720" alt="Video Editorial Intelligence: landing, dashboard, analysis and model insights">

### [BloomDisk](https://github.com/Nabilhassan12345/BloomDisk)
Local-first open-source macOS disk space analyzer with interactive sunburst/treemap drill-down, Xcode/npm/Homebrew cache cleanup, and duplicate detection.

### [Resonate](https://github.com/Nabilhassan12345/resonate) & [FrontDesk AI](https://github.com/Nabilhassan12345/frontdesk-ai)
- **[Resonate](https://github.com/Nabilhassan12345/resonate):** Pre-publish video engagement studio inspired by Meta's TRIBE v2 fMRI cortical response model.
- **[FrontDesk AI](https://github.com/Nabilhassan12345/frontdesk-ai):** Real-time (<500 ms) voice-first AI receptionist built on Agora Conversational AI & RTC for Voice AI Hackathon Istanbul.

**More:** [API-Pulse](https://github.com/Nabilhassan12345/API-Pulse) (real-time WebSocket load-testing dashboard) · [Turkish LLM Platform](https://github.com/Nabilhassan12345/turkish-llm-platform) (Gemma-2B QLoRA + sector RAG) · [FlowSentinel](https://github.com/Nabilhassan12345/flowsentinel) (workflow monitoring agent)

## Stack

Python · PyTorch · Hugging Face Transformers · PEFT (LoRA/QLoRA) · FFmpeg · Remotion · TypeScript · React / Next.js · NestJS · BullMQ / Redis · PostgreSQL / Prisma · Docker · Azure ML

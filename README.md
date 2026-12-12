<h1 align="center">Himanshu Yadav</h1>
<h3 align="center">AI Engineer · Voice AI Agents · Prompt Engineering · LLM Evals</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&lines=Building+LLM+voice+agents+for+Indian+languages;Hinglish+agent+%E2%86%92+2.2s+median+response;Post-call+analytics+%E2%86%92+96.4%25+field+accuracy;Trace+the+failure.+Fix+it.+Measure+the+fix." />
</p>

<p align="center">
  <a href="https://linkedin.com/in/hiimanshuai"><img src="https://img.shields.io/badge/LinkedIn-hiimanshuai-0A66C2?style=flat-square&logo=linkedin" /></a>
  <a href="mailto:yadavhimanshu489@gmail.com"><img src="https://img.shields.io/badge/Email-yadavhimanshu489-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/M.Tech-NIT_Jalandhar-6E40C9?style=flat-square" />
  <img src="https://img.shields.io/badge/Open_to-AI_Engineer_roles-2EA44F?style=flat-square" />
</p>

---

I build **LLM voice agents for Indian languages**: real-time speech pipelines, tool calling, and guardrails written in code that the model can't talk its way around.
My working rule: **trace every failure to the exact turn and component, then measure the fix.**
M.Tech (Data Analytics), NIT Jalandhar · IEEE Q1 paper under revision.

---

### 🎙️ Sahayak: Hinglish Voice Agent for Appointment Booking
**[→ repo](https://github.com/himanshuy08/sahayak)** &nbsp;·&nbsp; Python · Groq · Whisper · Kokoro · Pipecat · SQLite

```mermaid
flowchart LR
    A[🗣️ Caller<br/>Hinglish] --> B[Whisper<br/>ASR]
    B --> C[LLM<br/>4 tool calls]
    C <--> D[(SQLite<br/>appointments)]
    C --> E[Kokoro<br/>TTS]
    E --> F[🔊 Reply<br/>2.2s median]
    G{{Code guardrails}} -.-> C
```

- Books, reschedules and cancels doctor appointments in a spoken Hinglish conversation
- **Guardrails the LLM can't bypass:** no booking without a spoken *yes*; phone numbers and IDs must come from the caller's own words; the agent can't hang up unprompted
- **Latency:** profiled every stage and found that TTS took up **71%** of a 6.0 s reply → GPU inference cut synthesis time by **~90%** → **2.2 s median** response with streaming
- Stress-tested with a simulated caller across **10 edge-case scenarios**, plus fallback to a backup model on rate limits and malformed tool calls

### 📊 Samiksha: Post-Call Analytics for Voice Agents
**[→ repo](https://github.com/himanshuy08/samiksha)** &nbsp;·&nbsp; Python · Groq · Ollama · Pandas · Streamlit

- Turns call transcripts into structured JSON: intent, outcome, failure reason, sentiment, booking details
- Every field is validated against allowed values and regex rules, so **bad model output never corrupts stored data**
- **Eval-driven:** on 25 hand-labelled calls, traced the weakest field (date, 84%) to relative phrases like *"kal shaam"* → **date 96%, overall 94.4% → 96.4%**
- Streamlit dashboard shows success rates, failure breakdowns, and each transcript beside its extracted fields

---

### 🏆 Achievements & Research

| | |
|---|---|
| 🥇 **Amazon ML Challenge 2025** | Top 200 of 7,000+ teams: text + image price prediction on 75K products |
| 📈 **Kaggle** | 82nd of 3,575 teams: EV purchase prediction with tree-based ensembles |
| 🎓 **GATE** | Qualified in DA and CS, three years running (2024–2026) |
| 📄 **IEEE TDSC (Q1), under revision** | Open-set IIoT attack detection with no retraining: F1 0.954, AUROC 0.965 |
| 🎤 **CVR 2026, NIT Goa** | CTGAN + metaheuristic intrusion detection on 2.2M+ records: 40–60% fewer features at 0.936 macro F1 |

---

### 🧰 Toolkit

**LLMs & Agents** &nbsp;
![](https://img.shields.io/badge/Prompt_Engineering-black?style=flat-square)
![](https://img.shields.io/badge/Tool_Calling-black?style=flat-square)
![](https://img.shields.io/badge/Structured_Outputs-black?style=flat-square)
![](https://img.shields.io/badge/Guardrails-black?style=flat-square)
![](https://img.shields.io/badge/LLM_Evals-black?style=flat-square)

**Voice AI** &nbsp;
![](https://img.shields.io/badge/Whisper_ASR-412991?style=flat-square)
![](https://img.shields.io/badge/Kokoro_TTS-412991?style=flat-square)
![](https://img.shields.io/badge/Pipecat-412991?style=flat-square)
![](https://img.shields.io/badge/Latency_Profiling-412991?style=flat-square)

**Data & Tools** &nbsp;
![](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=sqlite&logoColor=white)
![](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<details>
<summary><b>⚡ <code>GET /v1/himanshu</code></b></summary>

```json
{
  "status": "200 OK",
  "role": "ai-engineer",
  "focus": ["voice-agents", "indian-languages", "llm-evals"],
  "debug_policy": "trace to the exact turn, measure every fix",
  "open_to": ["ai-engineer roles", "voice-ai collaborations"]
}
```
</details>

<p align="center"><sub>Building voice AI for India 🇮🇳 · Let's talk → <a href="mailto:yadavhimanshu489@gmail.com">yadavhimanshu489@gmail.com</a></sub></p>

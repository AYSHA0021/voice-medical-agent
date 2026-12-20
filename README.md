<div align="center">

# 🩺 Voice Medical Agent — صوتی طبی مشاورت

**Talk to an AI doctor in Urdu, Sindhi or English — by voice, from any browser.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Server-009688?logo=fastapi&logoColor=white)
![Whisper](https://img.shields.io/badge/STT-Whisper%20·%20Azure%20·%20SenseVoice-412991?logo=openai&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-GPT--4o%20·%20Qwen%20(Ollama)-blueviolet)
![TTS](https://img.shields.io/badge/TTS-Azure%20Neural%20·%20OpenAI%20·%20ElevenLabs-0078D4)
![Languages](https://img.shields.io/badge/Languages-Urdu%20·%20Sindhi%20·%20English-2ea44f)

<img src="assets/voice_agent_demo.gif" width="70%" alt="Voice Medical Agent UI walkthrough">

<sub>UI walkthrough: switch language (اردو · سنڌي · EN) → start call → record → doctor replies. The conversation is a scripted sample for the demo.</sub>

</div>

---

## 📌 At a glance

| 🗣️ Languages | 🔁 Pipeline | 🔌 Swappable providers | 💸 Free mode | 🌐 Runs in |
|:---:|:---:|:---:|:---:|:---:|
| Urdu · Sindhi · English | Voice → Text → Doctor LLM → Voice | 4 STT · 3 LLM · 5 TTS | Local Qwen via Ollama, no LLM API key | Any browser, no app install |

---

## ❗ The problem

Millions of people in Pakistan — especially in rural Sindh — speak **Urdu or Sindhi, not English**, and many can't easily read or type. Most health chatbots are text-only and English-first, so the people who most need quick guidance can't use them.

## ✅ The solution

A **voice-first medical consultation agent**. The patient simply **speaks** their symptoms in their own language, and the agent:

1. 🎤 **Listens** — speech-to-text in Urdu, Sindhi or English.
2. 🧠 **Thinks like a careful doctor** — asks follow-up questions (since when? where? how severe?), suggests possible causes and home care, and **never gives a final diagnosis**.
3. 🔊 **Speaks back** — the doctor's reply in a natural Urdu or Sindhi neural voice.
4. 🚨 **Escalates** — tells the patient to see a real doctor or go to hospital when symptoms sound serious.

---

## 🖥️ Screens

<p align="center">
  <img src="assets/ui_screens.png" width="95%" alt="Voice Medical Agent web interface in Urdu">
  <br><em>Left: start screen with language switch (اردو · سنڌي · EN). Right: a sample Urdu consultation shown in the chat view (sample text, for illustration).</em>
</p>

---

## 🧠 How it works

```mermaid
flowchart LR
    A[🎤 Patient speaks<br>Urdu / Sindhi / English] --> B[Speech-to-Text<br>Whisper · Azure · SenseVoice]
    B --> C[Doctor Agent LLM<br>GPT-4o · Qwen · Ollama]
    C --> D[Text-to-Speech<br>Azure Neural · OpenAI · ElevenLabs]
    D --> E[🔊 Doctor's voice reply]
    C <--> F[(Conversation memory<br>per session)]
```

- **Language-specific system prompts** (written in Urdu and Sindhi script) make the LLM behave like an empathetic doctor: short answers (3–4 sentences, good for voice), simple words, follow-up questions, and a clear "this is preliminary guidance only" reminder.
- **Session memory** keeps the whole conversation, so follow-up answers stay in context.
- **Switch language mid-call** without restarting.
- **Graceful retry** — if speech can't be understood, the agent politely asks the patient to repeat, in their language.
- **Non-blocking I/O** — all model calls run off the event loop, so many patients can talk at once.

### 🔌 Provider options

| Step | Providers | Best for |
|---|---|---|
| Speech-to-Text | OpenAI Whisper · Azure Speech · Google Cloud · Alibaba SenseVoice | Whisper for Urdu, Azure for Sindhi |
| Doctor LLM | OpenAI GPT-4o · Qwen (DashScope) · **Qwen3 local via Ollama (free)** | GPT-4o for quality, Ollama for zero cost |
| Text-to-Speech | **Azure Neural (Uzma · Shazia)** · OpenAI · Google Cloud · ElevenLabs · CosyVoice | Azure for native Urdu + Sindhi voices |

Pick providers with three lines in `.env` — no code changes:

```env
LLM_PROVIDER=ollama     # ollama | openai | dashscope
STT_PROVIDER=openai     # openai | azure | google | dashscope
TTS_PROVIDER=azure      # azure | openai | google | elevenlabs | dashscope
```

---

## 🗂️ Project structure

```
voice-medical-agent/
├── server.py         # FastAPI server + REST API
├── agent.py          # Orchestrator: STT → Doctor LLM → TTS
├── stt.py            # Speech-to-Text providers
├── doctor_agent.py   # Doctor brain: Urdu / Sindhi / English prompts + memory
├── tts.py            # Text-to-Speech providers
├── config.py         # All settings, read from .env
├── static/
│   └── index.html    # Browser voice-call UI (RTL Urdu + Sindhi)
├── setup.ps1         # One-step Windows setup
├── run.bat           # Double-click to start
├── SETUP.md          # Detailed setup guide
└── requirements.txt
```

---

## 🚀 Run it locally

**Needs:** Python 3.10+ and either an OpenAI API key or [Ollama](https://ollama.com) for a free local LLM.

```bash
git clone https://github.com/AYSHA0021/voice-medical-agent.git
cd voice-medical-agent
pip install -r requirements.txt

cp .env.example .env        # Windows: copy .env.example .env
# put your keys in .env  (never commit this file)

# Optional free local LLM
ollama pull qwen3:8b

python server.py
```

Open **http://localhost:8000** → choose a language → press 📞 → press 🎤 and describe your symptoms.

On Windows you can simply run `setup.ps1` once, then double-click `run.bat`. Full guide: [SETUP.md](SETUP.md).

---

## 📡 API

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/session/start` | Start a consultation (`language=ur`, `sd` or `en`) → greeting text + audio |
| `POST` | `/api/session/{id}/speak` | Send the patient's audio → transcript + doctor text + doctor audio |
| `POST` | `/api/session/{id}/switch-language` | Change language mid-call |
| `POST` | `/api/session/{id}/end` | End the call → farewell + conversation summary |
| `GET`  | `/api/health` | Status and active providers |

---

## 💰 Rough cost per consultation

| Setup | Stack | Estimate |
|---|---|---|
| Free | Ollama (local Qwen) + Whisper + OpenAI TTS | LLM free; pay only for speech |
| Budget | Whisper + GPT-4o-mini + OpenAI TTS | ~$0.05 |
| Recommended | Whisper / Azure + GPT-4o + Azure Neural voices | ~$0.08 |
| Premium | Azure STT + GPT-4o + ElevenLabs | ~$0.15 |

<sub>Estimates for a short consultation; actual cost depends on call length and provider pricing.</sub>

---

## 🛣️ Roadmap

- [ ] Real phone calls (Twilio) and WhatsApp voice notes
- [ ] Real-time streaming voice with WebRTC
- [ ] Pashto and Punjabi
- [ ] Patient history and appointment booking with real doctors

---

## ⚠️ Medical disclaimer

This agent gives **preliminary guidance only** and is **not** a replacement for a qualified doctor. In an emergency, call your local emergency number or go to the nearest hospital.

---

## 👥 Team

| Name | Role |
|---|---|
| **Aysha** | AI Engineer |
| Mubashir | Data Scientist |
| Aqib | Software Engineer |

[LinkedIn](https://www.linkedin.com/in/aysha-nazir-1bab46265/) · [GitHub](https://github.com/AYSHA0021)

# Sovereign Voice Collections Agent — Sarvam AI

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-WebSockets-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Sarvam AI](https://img.shields.io/badge/Sarvam_AI-Saaras_v3_%7C_105B_%7C_Bulbul_v3-F97316?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-Hindi_%7C_Marathi_%7C_Hinglish-4285F4?style=for-the-badge)
![License](https://img.shields.io/badge/License-Apache_2.0-22C55E?style=for-the-badge)

A real-time, multilingual voice agent for **NBFC loan collections**, paired with an agentic backend that creates CRM tickets and notifies operations via webhook whenever a call requires human intervention.

Built on **Saaras v3 (STT)**, **Sarvam-105B (LLM)**, and **Bulbul v3 (TTS)**—speaking **Hindi and Marathi**, handling **Hinglish code-mixing**, supporting **mid-sentence barge-in**, and escalating to human operations through deterministic downstream tool calls while keeping borrower PII within Indian infrastructure.

---

## System Architecture

```mermaid
flowchart LR
    U["Borrower Mic\n(Chrome AudioWorklet)"] -->|"Live Audio Stream"| WS["FastAPI WebSocket\nbackend_stream.py"]
    WS -->|"saaras:v3-realtime\n(auto + codemix + VAD)"| STT["Saaras v3 STT"]
    STT -->|"Transcript + Turn End"| LLM["Sarvam-105B\n(Strict JSON Schema)"]
    LLM -->|"Intent + Slot Extraction"| SM["State Machine & Script Engine\nscripts.py"]
    SM -->|"Zero-Latency Cached Audio"| TTS["Bulbul v3 TTS\n(hi-IN / mr-IN)"]
    TTS -->|"Streaming Audio + Barge-In"| U
    SM -->|"Hardship / Dispute Escalation"| CRM["CRM Tool & Webhook\ncrm.py"]
    CRM -->|"Ticket + Alert"| OPS["Operations Console\n/api/crm/tickets"]
```

## Architecture & Business Collateral
* **System Architecture Diagram:** [`docs/architecture/Sarvam Architecture Diagram.pdf`](docs/architecture/Sarvam%20Architecture%20Diagram.pdf)
* **Decision State Machine Flowchart:** [`docs/architecture/Sarvam Flowchart.pdf`](docs/architecture/Sarvam%20Flowchart.pdf)
* **Business & Executive Strategy Writeup:** [`docs/business/Business Writeup - Sarvam.pdf`](docs/business/Business%20Writeup%20-%20Sarvam.pdf)

---

## Quick Start

```bash
python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env                # edit .env and add your SARVAM_API_KEY for live mode
```

### Step 1 — Rehearse with No API Calls (Recommended First Run)

Set these values in `.env`:

```env
SARVAM_MODE=mock
SARVAM_MOCK_PATH=promise            # Options: promise | hardship | dispute
```

Start the server from the repository root:

```bash
uvicorn backend_stream:app --port 8000
```

Open **http://localhost:8000** in **Chrome**, click **Start call**, allow microphone access, and speak. Mock mode runs a scripted conversation so you can test microphone capture, barge-in sensitivity sliders, and the live CRM console without spending API credits.

### Step 2 — Run Live Against Sarvam AI

Update `.env`:

```env
SARVAM_MODE=live
SARVAM_API_KEY=your_real_key
```

Launch the backend:

```bash
uvicorn backend_stream:app --port 8000
```

**Wait for the startup TTS pre-warm to finish before starting a call.** The console prints:

```text
[prewarm] synthesising 64 lines across 2 languages…
[prewarm] 8/64
...
[prewarm] cached 64/64 lines
```

This runs once at startup (~20–40 seconds) and caches every pre-approved script line in both languages so agent replies play with **zero TTS network latency**.

### Step 3 — Sample Conversation Flows

| You say (Hindi / Hinglish) | Agent action |
| :--- | :--- |
| *"Haan ji, Ravi bol raha hoon."* | Confirms identity, states the overdue amount, asks for a payment date |
| *"Main pandrah tareekh tak kar dunga."* | Repeats **your** date back and asks for explicit confirmation |
| *"Haan bilkul, sahi hai."* | Logs the promise-to-pay commitment and closes the call |
| *"Salary late aayi hai, thoda time chahiye."* | Hardship path — offers a 7-day extension and **creates a CRM ticket** on acceptance |
| *"Maine pichle hafte hi pay kiya tha."* | Dispute path — immediate escalation & CRM ticket creation |

### Step 4 — Inspect Downstream CRM Actions

Open **http://localhost:8000/api/crm/tickets** (or watch the right-hand *Downstream actions (CRM)* panel in the UI) to verify tickets created during the call.

Reset ticket state between runs:

```bash
curl -X POST http://localhost:8000/api/crm/reset
```

---

## Compliance & Operational Notes

* **Zero LLM-generated speech (Lending Compliance):** The LLM never free-forms what the borrower hears. It strictly classifies intent and extracts a single slot value against a JSON schema; every spoken line comes from pre-approved scripts in `scripts.py`. This satisfies lender compliance and enables the zero-latency pre-warmed audio cache.
* **Data Sovereignty:** Borrower PII (name, loan amount, repayment history) remains within Indian infrastructure end-to-end—a core procurement requirement for RBI-regulated lenders.
* **Use Headphones & Chrome:** The microphone stays open continuously for mid-sentence barge-in (`AudioWorklet`); headphones prevent speaker echo from triggering false interruptions.
* **Live Noise Tuning:** Open the **Live controls** panel during a call to adjust *Interrupt sensitivity* or toggle *Allow interruption* without restarting the server.

---

## Repository Structure

| Path | Responsibility |
| :--- | :--- |
| [`backend_stream.py`](backend_stream.py) | FastAPI WebSocket server, Sarvam streaming integration, and call session state |
| [`scripts.py`](scripts.py) | Deterministic conversation state machine and approved Hindi/Marathi scripts |
| [`crm.py`](crm.py) | Downstream tool execution: CRM ticket creation, routing policy, and webhook dispatch |
| [`static/`](static/) | Browser call UI, `AudioWorklet` capture, agent console, and live controls |
| [`docs/`](docs/) | System architecture diagram, state machine flowchart, and business writeup PDFs |

---

## Sarvam AI Stack & Design Rationale

| API | Role | Why This Model |
| :--- | :--- | :--- |
| **Saaras v3 Realtime STT** (`saaras:v3-realtime`) | Continuous mic stream | Streaming transcription with server-side VAD. Uses `language_code="auto"` + `mode="codemix"` because borrowers naturally switch between Hindi, Marathi, and English mid-sentence. |
| **Chat Completions** (`sarvam-105b-conversations`) | Intent & slot extraction | Post-trained for low-latency voice turns. Configured with `reasoning_effort=None`, small token cap, and strict JSON `response_format` for deterministic in-vocabulary outputs. |
| **Bulbul v3 TTS** (streaming) | Indic voice synthesis | Streaming Indic-native voices (`hi-IN`, `mr-IN`) with startup pre-synthesis caching for instant turn playback. |

---

## Environment Configuration

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `SARVAM_API_KEY` | — | Required when `SARVAM_MODE=live` |
| `SARVAM_MODE` | `live` | `mock` runs scripted flows with zero API calls |
| `SARVAM_MOCK_PATH` | `promise` | Script path in mock mode (`promise` / `hardship` / `dispute`) |
| `SARVAM_CHAT_MODEL` | `sarvam-105b-conversations` | Conversational intent-classification model |
| `SARVAM_TTS_SPEAKER` | `rohan` | Voice speaker (per-language defaults configured in `scripts.py`) |
| `CRM_WEBHOOK_URL` | — | Optional downstream webhook (n8n, Make, Slack, or webhook.site) |
| `VAD_SILENCE_MS` | `400` | Silence duration before agent takes its turn |
| `VAD_MIN_SPEECH_MS` | `250` | Minimum speech window (raise in noisy rooms) |
| `VAD_THRESHOLD` | `0.6` | VAD sensitivity threshold (raise in noisy rooms) |

---

## Production Hardening Roadmap

* **Telephony Transport:** Swap browser mic capture for a SIP trunk (Exotel / Twilio) at `8kHz` mu-law—Saaras supports `8kHz` natively, keeping the pipeline intact.
* **Latency Profile:** Cascaded STT → LLM → TTS incurs an inherent ~2–4s turn floor; sub-second turns require a native speech-to-speech transport.
* **Orchestration:** For large-scale concurrent call fleets, migrate session orchestration to Pipecat or LiveKit with official Sarvam plugins for built-in reconnection and turn-taking.
* **Enterprise CRM Integration:** Replace the local JSON store in `crm.create_ticket()` with a direct Salesforce, LeadSquared, or core-banking API adapter.

---

## License

Licensed under the [Apache License 2.0](LICENSE).

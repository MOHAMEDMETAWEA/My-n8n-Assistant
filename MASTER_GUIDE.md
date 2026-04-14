# 🤖 AI Personal Assistant v3 — Multi-Agent System
## Complete Master Guide & Architecture Documentation

> **Production-ready multi-agent AI ecosystem**
> **Status:** Production-ready | **Cost:** $0/month | **Agents:** 9

---

## 📊 UPGRADE SUMMARY: v1 → v3

### What Changed

| Component | v1 (Original) | v3 (Current) | Savings |
|-----------|---------------|--------------|---------|
| **Orchestrator LLM** | GPT-4.1-mini 💸 | gemma-4-31b-it:free ✅ | ~$30/mo |
| **Agent LLMs (x5)** | GPT-4.1-mini 💸 | llama-3.3-70b:free ✅ | ~$50/mo |
| **Vision/Image** | GPT-4o-mini 💸 | Gemini 2.0 Flash ✅ | ~$15/mo |
| **STT (Speech)** | OpenAI Whisper 💸 | Groq Whisper ✅ | ~$10/mo |
| **TTS (Voice)** | OpenAI TTS 💸 | Piper TTS (local) ✅ | ~$5/mo |
| **Web Search** | SerpAPI 💸 | Brave Search ✅ | ~$10/mo |
| **Memory** | Session-only ❌ | Per-user session ✅ | — |
| **Documents** | Not supported ❌ | PDF extraction ✅ | — |
| **Notes** | Not supported ❌ | Google Sheets ✅ | — |
| **Weather** | Not supported ❌ | Open-Meteo ✅ | — |
| **Tasks** | Not supported ❌ | Google Sheets ✅ | — |
| **Data Analysis** | Not supported ❌ | JS Code node ✅ | — |
| **Web Automation** | Not supported ❌ | HTTP tools ✅ | — |
| **Telegram** | Not supported ❌ | Bot API ✅ | — |
| **Security** | Hardcoded tokens 🔴 | Env variables ✅ | — |
| **Error Handling** | None 🔴 | Retry + fallback ✅ | — |
| **Auth Gate** | Hardcoded phone 🔴 | Configurable ✅ | — |

### **Total Monthly Savings: ~$120/month → $0/month** 🎉

---

## 🏗️ SYSTEM ARCHITECTURE v3

```
                  ┌─────────────────────────────────────────────┐
                  │            TRIGGER LAYER                     │
                  │  📱 WhatsApp Business  │  💬 Telegram Bot    │
                  └──────────┬─────────────────────┬────────────┘
                             │                     │
                        ┌────▼────┐          ┌─────▼──────┐
                        │🔒 Auth  │          │ Normalize  │
                        │  Gate   │          │  Telegram  │
                        └────┬────┘          └─────┬──────┘
                             │                     │
                        ┌────▼────┐                │
                        │⚡Route  │                │
                        │by Type  │                │
                        └─┬──┬──┬─┘               │
            ┌─────────────┘  │  └────────┐         │
            ▼                ▼           ▼         │
       📝 Text         🖼 Image     📄 Document    │
       🎤 Voice         │            │             │
       ┌──────┐    ┌────┴───┐   ┌────┴───┐        │
       │Groq  │    │Gemini  │   │ PDF    │        │
       │STT   │    │Vision  │   │Extract │        │
       └──┬───┘    └────┬───┘   └────┬───┘        │
          └─────────────┼────────────┘             │
                        ▼                          │
                ┌───────────────┐                  │
                │  🧠 ORCHESTRATOR  ◄──────────────┘
                │  gemma-4-31b-it:free              │
                │  + 🧠 Think Tool                  │
                │  + 💾 Session Memory              │
                │  + Retry (3x)                     │
                └───────┬───────┘
                        │ intelligent routing
    ┌──────────┬────────┴────────┬──────────┐
    ▼          ▼                 ▼          ▼
┌──────┐  ┌──────┐          ┌──────┐  ┌──────┐
│📅 Cal│  │📧Mail│          │🔎Find│  │📱Post│
│endar │  │      │          │      │  │      │
└──────┘  └──────┘          └──────┘  └──────┘
    ▼          ▼                 ▼          ▼
┌──────┐  ┌──────┐          ┌──────┐  ┌──────┐
│📝Note│  │🌤 Wx │          │⏰Task│  │📊Data│
│      │  │      │          │      │  │      │
└──────┘  └──────┘          └──────┘  └──────┘
                 ┌──────┐
                 │🌐 Web│
                 │ Auto │
                 └──────┘

                ┌───────────────┐
                │ 📤 OUTPUT     │
                │ ROUTER        │
                ├───────────────┤
                │ Telegram →    │
                │  TG Send      │
                │ WA Voice →    │
                │  TTS → Audio  │
                │ WA Text →     │
                │  Text Send    │
                └───────────────┘
```

---

## 🛠️ DETAILED SETUP GUIDE

### STEP 1: Get Free API Keys

#### 1.1 OpenRouter (FREE LLMs — Most Important)
1. Go to https://openrouter.ai/
2. Sign up → Go to "Keys" → Create new key
3. **Free models available (no credit card):**
   - `google/gemma-4-31b-it:free` ← Orchestrator (best reasoning)
   - `meta-llama/llama-3.3-70b-instruct:free` ← Sub-agents (best tool-use)
   - `qwen/qwen-2.5-72b-instruct:free` ← Backup
4. Copy your key: `sk-or-v1-...`

#### 1.2 Groq API (FREE Whisper STT)
1. Go to https://console.groq.com/
2. Sign up → API Keys → Create key
3. Free limits: 3 hours audio/day
4. Copy your key: `gsk_...`

#### 1.3 Google Gemini API (FREE Vision)
1. Go to https://aistudio.google.com/app/apikey
2. Sign in → Create API Key
3. Free limits: 15 RPM, 1500 RPD
4. Copy your key: `AIza...`

#### 1.4 Brave Search API (FREE Web Search)
1. Go to https://api.search.brave.com/register
2. Sign up → Get API key
3. Free tier: 2000 searches/month
4. Copy your key: `BSA...`

#### 1.5 Telegram Bot (FREE)
1. Open Telegram → Search for `@BotFather`
2. Send `/newbot` → Follow prompts
3. Copy your bot token: `123456:ABC-DEF...`

---

### STEP 2: Google Cloud Setup

1. Go to https://console.cloud.google.com/
2. Create new project: "AI-Assistant"
3. Enable these APIs:
   - ✅ Gmail API
   - ✅ Google Calendar API
   - ✅ Google Sheets API
   - ✅ Google Drive API
4. Create OAuth credentials:
   - APIs & Services → Credentials → OAuth 2.0 Client ID
   - Type: Web application
   - Redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`

#### Create Google Sheets
**Sheet: "AI_Assistant_Data"** (one spreadsheet, two tabs):
- **Tab 1 "Notes"**: Headers → `ID | Timestamp | Category | Content | Tags`
- **Tab 2 "Tasks"**: Headers → `ID | Title | DueDate | Status | Priority | CreatedAt`
- Copy the Sheet ID from the URL

**Sheet: "Social Media Posts Log"**:
- Headers → `Date | Platform | Content | Topic`
- Copy the Sheet ID

---

### STEP 3: Configure Environment

```bash
cp .env.example .env
nano .env   # Fill in ALL your API keys
```

---

### STEP 4: Deploy with Docker

```bash
docker-compose up -d

# Verify all services are running
docker-compose ps

# Check n8n logs
docker-compose logs n8n -f
```

---

### STEP 5: Import Workflow into n8n

1. Open browser: `http://localhost:5678`
2. Workflows → Import from File
3. Select `AI_Personal_Assistant_v3_MultiAgent.json`

---

### STEP 6: Configure Credentials in n8n

Go to **Settings → Credentials → Add Credential**:

| # | Credential Type | Name | Key Fields |
|---|----------------|------|------------|
| 1 | OpenRouter API | "OpenRouter account" | API Key: `sk-or-v1-...` |
| 2 | WhatsApp OAuth | "WhatsApp OAuth" | From Meta Developer |
| 3 | WhatsApp API | "WhatsApp API" | Phone ID + Token |
| 4 | Google Calendar OAuth2 | "Google Calendar" | Client ID + Secret |
| 5 | Gmail OAuth2 | "Gmail" | Client ID + Secret |
| 6 | Google Sheets OAuth2 | "Google Sheets" | Client ID + Secret |
| 7 | HTTP Header Auth | "Brave Search" | Header: `X-Subscription-Token`, Value: Brave key |
| 8 | Telegram API | "Telegram Bot" | Bot Token |

**Important:** After importing, click each node and select the correct credential from the dropdown.

---

### STEP 7: Activate & Test

1. Review all nodes have green credential indicators
2. Click **Activate** toggle (top right)
3. Send a test message from WhatsApp or Telegram!

---

## 🔑 FREE API LIMITS REFERENCE

| API | Free Limit | Usage Pattern |
|-----|-----------|---------------|
| OpenRouter (gemma-4-31b) | ~20 req/min shared | Orchestrator + routing |
| OpenRouter (llama-3.3-70b) | ~20 req/min shared | All 9 sub-agents |
| Groq Whisper | 3 hrs audio/day | Voice transcription |
| Gemini 2.0 Flash | 15 RPM, 1500 RPD | Image analysis |
| Brave Search | 2000 req/month | Web search |
| Open-Meteo | Unlimited, no key | Weather data |
| Google Calendar/Gmail/Sheets | OAuth free tier | Calendar, email, storage |
| WhatsApp Business | Free personal tier | Messaging |
| Telegram Bot | Unlimited | Alternative messaging |
| Piper TTS | Local, unlimited | Voice responses |

---

## 🔧 MAINTENANCE

### Update Models
If a free model gets rate-limited or deprecated, change in any LLM node:
- `google/gemma-4-31b-it:free`
- `meta-llama/llama-3.3-70b-instruct:free`
- `qwen/qwen-2.5-72b-instruct:free`
- `mistralai/mistral-7b-instruct:free`

### Refresh Facebook Token (every 60 days)
```bash
curl "https://graph.facebook.com/oauth/access_token?grant_type=fb_exchange_token&client_id=APP_ID&client_secret=APP_SECRET&fb_exchange_token=OLD_TOKEN"
```

### Add New Agents
1. Create `agentTool` node → system prompt
2. Add `lmChatOpenRouter` node → connect as `ai_languageModel`
3. Add `memoryBufferWindow` node → connect as `ai_memory`
4. Add tool nodes → connect as `ai_tool`
5. Connect agent to Orchestrator as `ai_tool`
6. Update Orchestrator system prompt

---

## 🚨 TROUBLESHOOTING

### Agent Not Responding
- Check https://openrouter.ai/activity for rate limits
- Switch to backup model in the LLM node
- Check n8n execution logs (Executions tab)

### Voice Transcription Fails
- Verify `GROQ_API_KEY` in n8n environment variables
- Check Groq dashboard for usage limits
- Test: `curl -X POST https://api.groq.com/openai/v1/audio/transcriptions -H "Authorization: Bearer YOUR_KEY" -F "file=@test.ogg" -F "model=whisper-large-v3-turbo"`

### Image Analysis Fails
- Verify `GEMINI_API_KEY` in n8n environment variables
- Check: https://aistudio.google.com/ for key status
- Ensure the Prepare Vision Request code node is receiving binary data

### TTS Not Working
- Check `http://localhost:5002/health`
- If Piper fails, gTTS auto-activates (needs internet)
- Verify service: `docker-compose logs stt_tts`

### Telegram Not Working
- Verify bot token with: `https://api.telegram.org/bot<TOKEN>/getMe`
- Ensure webhook URL is publicly accessible
- Check n8n webhook configuration

### Memory Not Persisting
- Session memory resets when n8n restarts
- For persistence: use PostgreSQL-backed memory node
- Or use the Notes Agent to store important context

---

## 🔮 FUTURE ENHANCEMENTS

1. **RAG over documents** — Add ChromaDB for document retrieval
2. **Code execution** — Add Python Code node as Coding Agent
3. **YouTube summaries** — Add YouTube transcript tool
4. **Reminder notifications** — n8n Cron trigger for due-date alerts
5. **Voice input for Telegram** — Add Telegram audio processing
6. **Multi-language TTS** — Add Arabic/other language voices
7. **Auto-learning** — Log interactions and improve prompts
8. **Plugin system** — Dynamically load new agent capabilities

---

## 📁 FILES REFERENCE

| File | Purpose |
|------|---------|
| `AI_Personal_Assistant_v3_MultiAgent.json` | **Import this** — The v3 multi-agent workflow |
| `AI Personal Assistant.json` | Original v2 workflow (backup) |
| `README.md` | Project overview and quick start |
| `MASTER_GUIDE.md` | This file — detailed documentation |
| `.env.example` | Environment variables template |
| `docker-compose.yml` | Docker services configuration |
| `main.py` | Local STT/TTS service code |

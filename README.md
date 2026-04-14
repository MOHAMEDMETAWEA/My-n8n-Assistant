<p align="center">
  <img src="./assets/conceptual_workflow.png" width="100%" alt="AI Personal Assistant Banner">
</p>

<h1 align="center">🤖 AI Personal Assistant — Multi-Agent System v3</h1>

<p align="center">
  <strong>A production-ready, modular multi-agent system powered by n8n</strong><br>
  WhatsApp + Telegram | 9 Specialized Agents | 100% FREE Forever
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cost-$0%2Fmonth-brightgreen?style=for-the-badge" alt="Cost">
  <img src="https://img.shields.io/badge/Agents-9-blue?style=for-the-badge" alt="Agents">
  <img src="https://img.shields.io/badge/n8n-Powered-orange?style=for-the-badge" alt="n8n">
  <img src="https://img.shields.io/badge/LLM-OpenRouter%20Free-purple?style=for-the-badge" alt="LLM">
  <img src="https://img.shields.io/badge/Privacy-Local%20TTS-red?style=for-the-badge" alt="Privacy">
</p>

---

## 🌟 Overview

Transform your messaging apps into a **Personal Command Center**. This advanced AI system orchestrates specialized agents to handle your digital life — from scheduling meetings and analyzing data to managing emails and creative social media posting.

> [!TIP]
> **Why this project?** Unlike standard GPT wrappers, this system uses a "Think Tool" orchestrator to decompose complex tasks and route them to experts with specialized tools.

---

## 🏗️ System Architecture

### 🧠 Conceptual Flow
The system uses a **Central Orchestrator** pattern. Every request is analyzed for intent, then delegated to one or more of the 9 specialized agents.

![Conceptual Workflow](./assets/conceptual_workflow.png)

### ⚙️ n8n Implementation (Deep Dive)
Below is the actual production workflow logic. It handles authentication, multi-platform normalization, multi-modal processing (Voice/Image/Doc), and intelligent routing.

![n8n Workflow Snapshot](./assets/n8n_workflow.png)

---

## ✨ Features & Agents

| Category | Agent | Capabilities | Free API Power |
|:---:|---|---|---|
| **Office** | 📅 **Calendar** | CRUD events, find slots, check availability | Google Calendar (OAuth2) |
| **Office** | 📧 **Email** | Read, Search, Draft, Send, Delete | Gmail (OAuth2) |
| **Knowledge** | 🔎 **Search** | Real-time web search, Wiki, Tech news | Brave Search + Wikipedia |
| **Knowledge** | 🌤 **Weather** | Live weather & 7-day forecasts | Open-Meteo (No key) |
| **Creativity** | 📱 **Social** | LinkedIn & Facebook posting | Platform APIs |
| **Personal** | 📝 **Notes** | Save insights, search personal vault | Google Sheets |
| **Personal** | ⏰ **Reminders** | Task management & to-do lists | Google Sheets |
| **Utilities** | 📊 **Data** | JS-based calculations & data processing | Native Code Node |
| **Utilities** | 🌐 **Web** | URL fetching & API interactions | HTTP Request Node |

### 🎙️ Multi-Modal Support
- **Voice**: Speak to your bot via WhatsApp/Telegram. Transcribed by **Groq Whisper** and replied via **Piper TTS**.
- **Vision**: Send photos. Analyzed by **Gemini 2.0 Flash**.
- **Files**: Upload PDFs for instant summarization.

---

## 🚀 Deployment in 5 Minutes

### 1. Prerequisites
- Docker & Docker Compose
- API Keys: [OpenRouter](https://openrouter.ai), [Groq](https://console.groq.com), [Gemini](https://aistudio.google.com/app/apikey), [Brave](https://api.search.brave.com/register).

### 2. Environment Setup
```bash
cp .env.example .env
# Fill in your keys
```

### 3. Launch Services
```bash
docker-compose up -d
```

### 4. Import Workflow
1. Open n8n (`localhost:5678`)
2. Go to **Workflows → Import from File**
3. Select `AI_Personal_Assistant_v3_MultiAgent.json`
4. Connect credentials and **ACTIVATE**.

---

## 🔑 Cost Efficiency Report

By moving from paid APIs to a strategic free-tier stack, this system achieves professional performance with **zero operational cost**.

| Service | Old Cost (v1) | Current Cost (v3) | Savings |
|---|---|---|---|
| **LLMs** | $40+ / mo | **$0** (OpenRouter) | 100% |
| **Voice/STT** | $15+ / mo | **$0** (Groq) | 100% |
| **Vision** | $10+ / mo | **$0** (Gemini) | 100% |
| **Search** | $10 / mo | **$0** (Brave) | 100% |
| **Total** | ~$75 / mo | **$0** | **$900/year** |

---

## 🔧 Extension Guide

Want to add a new talent to your assistant?
1. Create a tool node (e.g., Notion, Spotify).
2. Wrap it in an `Agent Tool`.
3. Link to the Orchestrator.
4. Update the Orchestrator's System Prompt.

---

<p align="center">
  <strong>Built with ❤️ using n8n and OpenRouter</strong><br>
  <em>Making advanced AI accessible to everyone.</em>
</p>

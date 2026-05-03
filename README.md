<div align="center">

![ByteTerminal Banner](GIFS/banner.gif)

<br/>

![Byte Robot](GIFS/byte_robot.gif)

**A cyberpunk IT assistant that lives in your browser.**
Scripts · Troubleshooting · Networking · Local AI · Web Search

![HTML](https://img.shields.io/badge/HTML-Single%20File-00cce4?style=flat-square&logo=html5&logoColor=white)
![AI](https://img.shields.io/badge/AI-Ollama%20%7C%20Anthropic%20%7C%20HuggingFace-00f0c8?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-005570?style=flat-square)
![Mobile](https://img.shields.io/badge/Mobile-Ready-00cce4?style=flat-square)

</div>

---

## 🤖 Meet Byte

Byte is your pixel-art robot companion who patrols the terminal floor, reacts to your queries with a speech bubble, and — if you're feeling chaotic — can be picked up and thrown across the screen. Gravity applies on release.

ByteTerminal is a **single HTML file** that runs in any browser with no installation, no server, and no dependencies. Connect it to a local Ollama model and it works completely offline.

---

## ✨ Features

![Features](GIFS/features.gif)

| Feature | Description |
|---|---|
| 🤖 **Byte the Robot** | Physics-based mascot with walking, idle, look-around, and drag & throw |
| 🔒 **IT-Only Assistant** | Strictly refuses off-topic questions — no jailbreaks |
| 📜 **4 Specialized Modes** | IT Help, Troubleshoot, Scripts, Networking |
| 💻 **Local AI Support** | Connects to Ollama — fully offline and private |
| ☁️ **Cloud Providers** | Anthropic and HuggingFace supported |
| 🌐 **Web Search** | Toggle live search via Tavily, Brave, or SerpAPI |
| 📎 **File Upload** | Attach logs, configs, screenshots, and scripts |
| 🔊 **Terminal Sounds** | Web Audio boot sweeps, key taps, and response chimes |
| 📱 **Mobile Responsive** | Slide-in sidebar, scaled input, touch friendly |
| 💾 **Session History** | Save and restore past conversations |

---

## 🚀 Quick Start

**1.** Download `ByteTerminal_Chatbot.html`

**2.** Open it in Chrome, Edge, or Firefox

**3.** Open **⚙ Settings** and connect an AI model *(see setup below)*

**4.** Pick a mode and start typing

> Byte drops in from above on first load. That's normal. He's fine.

---

## 💻 Local AI Setup — Ollama

Run a full AI model on your own machine. No API keys. No data leaves your computer.

### Step 1 — Install Ollama

Download and install from **[ollama.com](https://ollama.com)**

---

### Step 2 — Pull a Model

Open Command Prompt, PowerShell, or Terminal and run:

```bash
ollama pull qwen2.5:7b
```

**Choose the right size for your RAM:**

| Your RAM | Recommended Model | Command |
|---|---|---|
| 8 GB | Qwen 2.5 7B ⭐ | `ollama pull qwen2.5:7b` |
| 16 GB | Qwen 2.5 14B | `ollama pull qwen2.5:14b` |
| 32 GB | Qwen 2.5 32B | `ollama pull qwen2.5:32b` |
| 64 GB+ | Qwen 2.5 72B | `ollama pull qwen2.5:72b` |

> ⭐ **Qwen 2.5 7B** is the recommended starting point. Strong at IT tasks, scripts, and troubleshooting on modest hardware.

---

### Step 3 — Start Ollama with CORS Enabled

Browsers block local API requests by default. Run this instead of plain `ollama serve`:

**Windows — Command Prompt:**
```cmd
set OLLAMA_ORIGINS=* && ollama serve
```

**Windows — PowerShell:**
```powershell
$env:OLLAMA_ORIGINS="*"; ollama serve
```

**macOS / Linux:**
```bash
OLLAMA_ORIGINS=* ollama serve
```

> **Already running?** If you see `address already in use`, Ollama is already active in the background. Skip this step.

---

### Step 4 — Verify Ollama is Running

Open your browser and visit:

```
http://localhost:11434
```

You should see: **`Ollama is running`**

---

### Step 5 — Connect ByteTerminal

In ByteTerminal:

1. Click **⚙ SETTINGS**
2. Select the **🤗 HUGGING FACE** tab
3. Fill in the following:

```
HF_TOKEN        →  (leave blank)
MODEL_ID        →  qwen2.5:7b
CUSTOM_ENDPOINT →  http://localhost:11434/v1/chat/completions
```

4. Click **SAVE\_SETTINGS ▸**

You're now running fully local and offline. ✅

---

## ☁️ Cloud AI Providers

Prefer a cloud model? ByteTerminal supports two providers out of the box.

| Provider | Settings Tab | Get Your Key |
|---|---|---|
| **Anthropic** | ANTHROPIC | [console.anthropic.com](https://console.anthropic.com) → API Keys |
| **HuggingFace** | 🤗 HUGGING FACE | [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) |

**Best free cloud model:** `Qwen/Qwen2.5-72B-Instruct` on HuggingFace — strongest free-tier option for IT scripts and troubleshooting.

---

## 🎛️ Modes

Each mode changes how Byte thinks and responds. Select from the sidebar.

<br>

**⌨ IT\_HELP** — *Learning something new*
> Explains concepts with plain language and real-world analogies. Defines acronyms, structures answers clearly, and ends with related topics to explore.
>
> *Example: "What is Active Directory and how does it work?"*

---

**◈ TROUBLESHOOT** — *Something is broken*
> Acts as a senior IT technician. Gives numbered diagnostic steps starting from the most likely cause. Asks for your OS and error message if not provided. Always ends with an escalation path.
>
> *Example: "My PC won't boot after a Windows update."*

---

**▶ SCRIPTS** — *Need to automate a task*
> Generates complete, production-ready scripts only — never pseudocode. Every script includes a header block, error handling, inline comments, and usage instructions. Warns about required permissions.
>
> *Example: "Write a PowerShell script to disable inactive AD accounts."*

---

**⬡ NETWORKING** — *Network or connectivity issue*
> Thinks in OSI layers. Troubleshoots bottom-up. Shows subnet calculations with full working. Includes CLI verification commands and ends with a `VERIFY WITH:` section.
>
> *Example: "Users on VLAN 20 can't reach the file server on VLAN 10."*

---

## 🌐 Web Search Setup

Click the **🌐 globe icon** in the input bar to toggle web search on/off. When active, Byte fetches live results before answering — useful for current patches, CVEs, or software versions.

| Provider | Free Tier | Get Key |
|---|---|---|
| **Tavily** ⭐ | 1,000 searches / month | [tavily.com](https://tavily.com) |
| **Brave Search** | 2,000 searches / month | [brave.com/search/api](https://brave.com/search/api) |
| **SerpAPI** | 100 searches / month | [serpapi.com](https://serpapi.com) |

Add your key under **⚙ Settings → // WEB SEARCH**. The globe glows cyan when search is active.

---

## 🎮 Byte Controls

| Action | How |
|---|---|
| **Pick up Byte** | Click and hold him |
| **Throw Byte** | Click, drag, release with momentum |
| **Byte reacts** | He trots toward the message area when a response arrives |
| **Looking around** | During idle, Byte scans left and right |
| **Toggle Byte off** | Settings → `BYTE_ACTIVE` toggle |
| **Speech bubble** | Appears above Byte when a query is processing |

---

## ⚙️ Settings Reference

Open **⚙ SETTINGS** in the sidebar to configure:

| Setting | Description |
|---|---|
| `BYTE_ACTIVE` | Show or hide the robot character |
| `AI PROVIDER` | Switch between Anthropic and HuggingFace/Ollama |
| `API_KEY` | Your Anthropic or HuggingFace token |
| `MODEL_ID` | Which model to use |
| `CUSTOM_ENDPOINT` | Override the API URL (used for Ollama) |
| `WEB SEARCH PROVIDER` | Tavily, Brave, SerpAPI, or None |
| `SCAN_LINES` | Toggle the CRT scan line overlay |
| `SOUND_FX` | Toggle terminal audio feedback |

---

## 📁 File Upload

Click the **📎 paperclip** in the input bar to attach a file before sending.

**Supported file types:**

```
Images     →  .png  .jpg  .gif  .webp   (vision analysis)
Documents  →  .pdf                      (document analysis)
Text       →  .txt  .log  .csv  .json  .xml  .yaml  .md
Scripts    →  .ps1  .sh  .py  .bat  .cmd
```

Byte reads the file and answers in the context of IT — paste in an error log, a firewall config, or a broken script and ask what's wrong.

---

## 🗂️ Session History

- Starting a **NEW\_SESSION** saves your current conversation to the sidebar
- Click any past session to **restore the full conversation**
- Sessions persist in your browser's `localStorage`
- To clear all sessions, open the browser console `(F12)` and run:

```javascript
localStorage.removeItem('byteITHistory')
```

---

## 🔐 Privacy

| Scenario | Data stays local? |
|---|---|
| Using Ollama | ✅ Yes — 100% local |
| Using Anthropic | ❌ Sent to Anthropic API |
| Using HuggingFace | ❌ Sent to HuggingFace API |
| Session history | ✅ Browser localStorage only |
| API keys | ✅ Stored in localStorage only, never transmitted elsewhere |

---

## 🛠️ Troubleshooting

**`Failed to fetch` error with Ollama**
> Ollama is running but CORS is blocked. Restart it with `OLLAMA_ORIGINS=* ollama serve`

**`Address already in use` when running `ollama serve`**
> Ollama is already running in the background. Skip the serve command and go straight to connecting in Settings.

**Model answers off-topic questions**
> Smaller local models (7B) follow instructions less strictly than larger models. Try upgrading to the 14B or 32B version, or switch to a cloud provider.

**No sound**
> Browsers require a user gesture before playing audio. Click anywhere on the page first. Check that `SOUND_FX` is enabled in Settings.

---

<div align="center">

```
// BYTESIZED.TERMINAL · BUILT FOR IT PROFESSIONALS
// bytesized.ws
```

</div>

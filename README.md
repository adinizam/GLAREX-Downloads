# GLAREX v2.0.0

**GLAREX** is a lightweight, privacy-first hybrid autonomous AI desktop agent for Windows. Built in pure Rust with a modern purple-and-white light UI, GLAREX understands voice and text commands, navigates desktop apps autonomously, and runs smoothly even on standard **8 GB RAM** PCs.

---

## ✨ What's New in v2.0.0

### 🧠 Hybrid AI Engine (Offline + Cloud)
- **100% Local Offline AI:** Bundled `llama.cpp` server with resumable GGUF model downloads (including compact vision/reasoning models like Qwen3-VL-2B) running strictly on `127.0.0.1`.
- **Cloud BYOK Support:** Connect your own API keys for **Google Gemini**, **Groq**, **OpenRouter**, **OpenAI**, **Anthropic**, or any OpenAI-compatible endpoint.
- **Vision & Reasoning Guards:** Smart routing and safety checks before executing UI plans.

### 🎙️ Multilingual Voice & Real-Time Steering
- **Bundled Local Whisper:** Ships with `whisper.cpp` + quantized `ggml-base-q5_1.bin` for private, offline speech recognition.
- **English, Hindi & Hinglish Support:** Optimized vocabulary with hallucination filtering and real-time mid-task voice interruption/stop commands.

### 🎨 Modern Light Purple-White Desktop UI
- **Native Chat & Welcome UI:** Clean light white-and-purple interface, custom GLAREX branding, floating activity notch, and interactive confirmation cards.
- **On-Demand Setup & Settings:** Authenticated local loopback (`127.0.0.1`) setup wizard with 256-bit session tokens, masked API keys, and zero background overhead once closed.

### 🛡️ Privacy, Safety & Verified Workflow Memory
- **Privacy Redaction Engine:** Automatically scrubs API keys, passwords, OTPs, Bearer/JWT tokens, and Luhn-valid payment card numbers before saving any memory or logs.
- **Verified-Only Workflow Memory:** Learns only from verified successful runs for faster repeat execution without heavy ML embeddings.
- **Keyboard-First & Human-in-the-Loop:** Prioritizes reliable keyboard shortcuts and Windows UI Automation (UIA), protected by interactive confirmation prompts for sensitive actions.

---

## 📦 Downloads (Windows x64)

| File | Type | Size | SHA-256 Checksum |
| :--- | :--- | :--- | :--- |
| **`GLAREX-Setup-2.0.0-win-x64.exe`** | **Windows Installer (Recommended)** | 78.77 MB | `D96C308D86BFE83410ADB6540FD5BA1B63E50CC59201A14FAF8811042AB74A34` |
| **`GLAREX-2.0.0-win-x64.zip`** | **Portable ZIP (No Install)** | 87.61 MB | `127E3F66E10A4E863305DBAAA2EDDDE06FAD57C0D842826C095038DA6FDCE09F` |

> **First-Time Install Note:** Because this release is not yet code-signed with an EV certificate, Windows SmartScreen may show a warning. Click **More info → Run anyway** to proceed.

---

## 🚀 Quick Start

### Option 1: Windows Installer (Recommended)
1. Download and run **`GLAREX-Setup-2.0.0-win-x64.exe`** (per-user install, no administrator rights required).
2. Launch **GLAREX** from the Desktop or Start Menu shortcut.
3. Click **Setup & Settings** inside the app (or right-click the System Tray icon) to configure a Cloud API key or download a local offline GGUF model.

### Option 2: Portable ZIP
1. Extract **`GLAREX-2.0.0-win-x64.zip`** to any folder.
2. Run **`GLAREX.exe`** directly (keep the `vendor\` folder alongside the executable).

---

## 💻 System Requirements
- **OS:** Windows 10 / 11 (64-bit)
- **RAM:** 8 GB minimum (for Cloud API or 2B quantized local models)
- **Disk Space:** ~200 MB base install (+1.5–4 GB if downloading optional offline GGUF models)

---

*Includes bundled precompiled binaries from `llama.cpp` / `ggml` (MIT License).*

# miro-2.0
# 🧠 Miro: An Autonomous Local AGI Personal Agent

Miro is an advanced, privacy-first Artificial General Intelligence (AGI) agent built to operate natively and locally on your machine. Moving past traditional, reactive "walkie-talkie" chatbots, Miro is engineered around an event-driven, ambient architecture that enables real-time screen vision, persistent intelligence, and background execution loops without relying on third-party cloud APIs.

---

## 🚀 Key Features

### 👁️ Multimodal Screen Vision & Spatial Awareness
* **Local Eye Integration:** Built-in vision system leveraging the **Qwen3-VL 8B** model via Ollama.
* **Contextual Comprehension:** Miro handles 2D spatial layouts, interface structures, and real-time text/code reading (OCR) seamlessly to assist with active workspace diagnostics.
* **Instant Disk Management:** Captures transient monitor states and instantly purges byte strings post-inference to minimize hardware overhead.

### 📧 Free Real-Time Email Push Network
* **IMAP IDLE Pipeline:** Completely bypasses standard API quotas and rate limits by establishing a permanent, secure server-to-server push tunnel.
* **Offline SQLite Caching:** Incoming emails are instantly cached in a local SQLite database (`miro_intelligence.db`), allowing full data availability even when completely offline.
* **Intelligent Scoring Engine:** Uses a localized `Llama3` logic loop to silently analyze, categorize, and summarize critical updates before any vocal alert is triggered.

### 📁 Native Operating System Mastery
* **Local Execution Core:** Operates with native system administrative control to programmatically generate documents, structured text logs, or manipulate assets within specified system paths.
* **Media Pipelines:** Capable of hooking into localized text-to-image diffuser frameworks for local media generation.

---

## 🏗️ System Architecture & Workflow

```text
               [User Voice / Ambient Interface]
                              │
                              ▼
                      [router.py / Core]
                              │
               ┌──────────────┴──────────────┐
               ▼                             ▼
     [Vision Interceptor]           [Background Event Bus]
       (Qwen3-VL 8B Core)             (IMAP IDLE Listener)
               │                             │
               ▼                             ▼
    [Live Workspace Analysis]       [SQLite Intelligence Cache]
                                             │
                                             ▼
                                    [Llama3 Scoring Engine]    

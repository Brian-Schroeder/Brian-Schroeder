<div align="center">

# Brian Schroeder

Computer Science Student | Local AI and Agents | Systems and Security

</div>

I build software around AI models that run on your own computer, with a focus on agents that do real work, sandboxes that keep them contained, and apps that keep your data on your machine.

---

## Featured Projects

### LocalChat (Private Repository)

A Windows desktop app for chatting with AI models that run on your own computer. Nothing goes to the cloud: no accounts, no telemetry, and your chats stay local.

- Runs llama.cpp models for you, or connects to Ollama, LM Studio, or any OpenAI-compatible local server
- Searches and downloads GGUF models from Hugging Face, and fits each model to your graphics card
- Works like a coding assistant: reads and edits files, runs commands, and searches the web, asking before anything risky
- Runs models and commands in a locked-down WSL2 + Docker sandbox with no network access that sees only the folder you choose
- Ships as a one-click installer with in-app updates

**Technologies:** JavaScript, Electron, Node.js, llama.cpp, WSL2, Docker, Python, PowerShell

### [Speech to Text Chat](https://github.com/Brian-Schroeder/Speech_To_Text_Chat) (In Progress)

A Windows desktop app that turns live speech into captions that read like a chat room. It listens to your PC's audio or your microphone and shows each line next to the speaker's name, in an always-on-top window.

- Transcribes on your own computer with Faster-Whisper, on the CPU or an NVIDIA GPU, so audio never goes to the cloud
- Labels who is speaking: enroll a voice once, and its lines appear under that person's name
- Rechecks each label a moment later using recent context, and lets you correct any it gets wrong
- Manages voice profiles (rename, recolor, mute, back up) and exports transcripts to a text file

**Technologies:** Python, PyQt6, Faster-Whisper, librosa, NumPy, SQLite

### Home Server (Private)

A Proxmox server at home that runs a 10-map ARK: Survival Ascended cluster for friends on PC and PS5, managed from Discord.

```
Proxmox VE host (12-core Ryzen 9, 128 GB RAM)
└── Ubuntu Server VM
    └── Docker
        ├── Game servers: one container per map, with shared server files
        ├── Discord bot (Rust): starts, stops, saves, and updates maps
        └── Settings dashboard (Python): home network only
```

- **Isolation:** the game servers run inside a virtual machine, separate from the host, and each map has its own container and memory limit
- **On demand:** maps start from a Discord command, with at most three running at once so they can't use up the server's memory
- **Automatic updates:** the bot checks for game updates, warns players, saves, updates the cluster, and brings the maps back up
- **Networking:** the host is on Wi-Fi, which can't be bridged to a virtual machine the usual way, so traffic is routed to it with proxy ARP instead

**Technologies:** Proxmox VE, Linux, Docker, Rust, Python, Bash

---

## How I Build

I build with Claude, and with local LLMs running in LocalChat.

---

## Current Focus

- **Local AI:** running capable language models on consumer hardware, fast and private
- **Agent Building:** agents that plan, use tools, and complete multi-step tasks, with a person approving the risky steps
- **Sandboxing and Security:** isolating what models and their commands can reach
- **Speech and Language:** turning live speech into text people can follow and reply to

---

## Contact

- **LinkedIn:** [linkedin.com/in/brian-g-schroeder](https://www.linkedin.com/in/brian-g-schroeder)

---

<h1 align="center">Hi, I'm Naresh 👋</h1>
<h3 align="center">Smart Meter Cloud Engineer @ Virgin Media O2</h3>
<p align="center"><b>Network operations · Automation · DevOps · AI for operations</b></p>

<p align="center">
  <a href="mailto:mail@nareshconda.com"><img src="https://img.shields.io/badge/Email-mail%40nareshconda.com-D14836?style=flat" alt="Email"></a>
  <img src="https://img.shields.io/badge/Location-London%2C%20UK-0A66C2?style=flat&logo=googlemaps&logoColor=white" alt="London, UK">
  <img src="https://img.shields.io/badge/Cisco-CCNA-1BA0D7?style=flat&logo=cisco&logoColor=white" alt="CCNA">
  <img src="https://img.shields.io/badge/MSc-Network%20%26%20Information%20Security-5C2D91?style=flat" alt="MSc">
</p>

---

I keep a **national smart meter network** running at Virgin Media O2, across on-prem infrastructure and Azure. I also lead the requirements and proof-of-concept work for its **operational automation programme**, which has catalogued multiple manual processes so far to be turned into AI powered API integrations, rules-based workflows and automated monitoring.

Outside work I build **LLM agents that do real operations work**: they query databases, run scripts, and control desktops and smart-home devices, all on a self-hosted GPU home lab. Lately I've given my assistant a **fully local memory** of everything I've discussed with AI tools, so it can recall past answers and decisions.

> 🆕 **Just released:**
> - **[Jarvis v11](https://github.com/nareshconda/jarvis)**, my self-hosted AI assistant, rebuilt so anyone can run it at home. It now has its own Android app (voice assistant, home screen and "Hey Jarvis" on the phone itself), a desktop app for Linux and macOS with Windows in beta, and real-time voice you can interrupt.
> - **[freefall-gui](https://github.com/nareshconda/freefall-gui)**, a floating desktop agent for KDE Plasma. Press Meta+Space, type a request, and a vision model on my own GPU moves the mouse, clicks and types to do it, asking first before risky steps. Built on the open-source [Freefall](https://github.com/walidboulanouar/freefall) engine.
> - **[jarvis-brain](https://github.com/nareshconda/jarvis-brain)**, a fully local memory for a voice assistant. It imports chat history from 7 AI tools, makes it searchable (BM25 + embeddings), keeps an Obsidian wiki up to date with a local LLM, and shows it all as a live HUD that pulses with the assistant's voice.
> - **[secscan](https://github.com/nareshconda/secscan)**, a read-only security and CVE scanner for homelabs and servers. It audits local and SSH hosts, Docker and Kubernetes, and produces a PDF report with fix commands.

- 🛰️ **Now:** smart meter network operations, plus automation POCs for the operations teams
- 🤖 **Building:** local-first AI agents with tool calling, model failover and safety rails, real-time voice, Android and desktop apps for my assistant, and its long-term memory
- 🌱 **Learning:** BGP and network automation at scale (Containerlab, Nornir, NAPALM), and vulnerability management
- 🤝 **Open to:** Network Automation, NetDevOps and AI-for-network-ops roles

## 💼 What I do at work

As a **Smart Meter Cloud Engineer at Virgin Media O2**, I support the network that carries smart meter traffic. It spans on-prem infrastructure and Microsoft Azure.

- **Incident response:** I monitor, troubleshoot and restore incidents across on-prem and cloud. I diagnose faults and escalate to vendors and third parties with evidence and analysis.
- **Operations support:** I support L1 operations and contribute to L2/L3 investigations for complex, high-impact issues.
- **Change and maintenance:** I support planned maintenance, test and validate changes, and confirm services are healthy after each change.
- **Data and reporting:** I write PostgreSQL queries and reports for incident investigation, trend analysis and performance monitoring.
- **Automation programme:** I gather requirements from the operations teams, analyse their manual processes, and build proofs of concept for the smart metering automation programme.
- **BAU automation:** I write Python and Bash scripts that take repetitive L1 checks and L2 processes off the team's plate and cut manual errors.

## ⚙️ DevOps & automation

| Area | What I've done | Where |
|---|---|---|
| **Operational automation** | Scripted BAU checks and L2 processes. I design automation around API integration, data validation, rules-based workflows, and monitoring and alerting with human approval for exceptions. | Virgin Media O2 |
| **CI/CD & Git workflow** | GitHub Actions CI running test suites on push. Protected branches with rulesets and CODEOWNERS. Contributions to upstream projects through forks and PRs. | [freefall-gui](https://github.com/nareshconda/freefall-gui), [wayland-pc-agent](https://github.com/nareshconda/wayland-pc-agent), [secscan](https://github.com/nareshconda/secscan), [jarvis-brain](https://github.com/nareshconda/jarvis-brain), [jarvis-opencode](https://github.com/nareshconda/jarvis-opencode), [jarvis](https://github.com/nareshconda/jarvis), Ollama, kdotool |
| **Containers & orchestration** | Containerised Java services with Docker and supported Kubernetes deployments, including pod troubleshooting. At home I run a k3s cluster across several namespaces, plus Docker Compose stacks and a private image registry. | BT, [jarvis](https://github.com/nareshconda/jarvis), [Home lab](#-home-lab) |
| **Linux & self-hosting** | systemd services, a multi-node GPU home lab (Linux PCs plus an Apple Silicon Mac), Ollama tuned for GPU memory limits and KV-cache quantization, and Wake-on-LAN/Home Assistant wake-up for GPU nodes on demand. | Home lab, [jarvis-opencode](https://github.com/nareshconda/jarvis-opencode) |
| **APIs & backend** | REST APIs and backend modules for a ticketing and automated issue-resolution platform, with JUnit test suites. Flask and HTTP APIs for AI agents. | BT, [jarvis](https://github.com/nareshconda/jarvis) |
| **Data pipelines & search** | Scheduled pipelines (launchd and cron) that import chat history from seven AI tools, index it with SQLite FTS5 and embeddings, and wake a GPU node through Home Assistant for the heavy LLM jobs, then put it back to sleep. Syncthing carries the results to my phones. | [jarvis-brain](https://github.com/nareshconda/jarvis-brain) |
| **Observability & data** | Grafana and Prometheus monitoring, plus PostgreSQL and Azure Synapse reporting. | Virgin Media O2, [work-assistant-ai](https://github.com/nareshconda/work-assistant-ai) |
| **AI-assisted engineering** | I build and refactor my projects with AI coding agents (Claude Code and Google Antigravity), and built my own offline one on local models. I review every change, and keep it tested and running through CI. | All projects, [jarvis-opencode](https://github.com/nareshconda/jarvis-opencode) |
| **Edge & identity** | Cloudflare Tunnel with no open inbound ports, Traefik and nginx as reverse proxies, Authentik single sign-on, Pi-hole DNS/DHCP and an MQTT broker. | [Home lab](#-home-lab) |
| **Security auditing** | Read-only scanning of local and SSH hosts: OS and SSH hardening, firewalls, exposed ports and databases, risky Docker and Kubernetes settings, secret-file permissions, and live CVE lookups against OSV.dev, all turned into a PDF report with fix commands. | [secscan](https://github.com/nareshconda/secscan), [Home lab](#-home-lab) |
| **Secure by default** | Token auth, LAN-only services, allow-listed commands, read-only database access, kill switches and approval prompts for agents, privacy filters that keep secrets and ID numbers out of AI memory, and no secrets in repos. | All projects |

## 🚀 Featured projects

| Project | What it does | Stack |
|---|---|---|
| **[Jarvis](https://github.com/nareshconda/jarvis)** | A self-hosted AI assistant platform for the whole home (MIT). A Flask server routes work across local GPU nodes and cloud LLMs, and connects Home Assistant, k3s, Nextcloud and Immich. It talks in real time with Whisper and Kokoro, and comes with a native Android app and a desktop app. Logins are hashed, guests are limited, every part has its own token, and it asks before it sends a message or switches a PC off. Tests and all four app builds run in GitHub Actions. | Python · Flask · FastAPI · Java (Android) · PySide6 · Ollama · k3s · CI |
| **[jarvis-brain](https://github.com/nareshconda/jarvis-brain)** | A fully local memory for a voice assistant (MIT). It turns chats from Claude, ChatGPT, Gemini, Claude Code, OpenCode, Antigravity and Jarvis into one searchable archive (BM25 + embeddings), keeps an Obsidian wiki up to date with Hermes Agent on local models, and gives Jarvis "you asked this before" recall and drafts in my own style. A live HUD shows the memory and pulses with Jarvis's voice. | Python · SQLite · Ollama · SSE |
| **[freefall-gui](https://github.com/nareshconda/freefall-gui)** | A floating desktop agent for KDE Plasma on Wayland (MIT), built on the open-source Freefall engine and my wayland-pc-agent. A small cursor sits next to yours, takes a typed request, and a local vision model carries it out with the real mouse and keyboard. Each model must pass a pointing test before it gets full control, risky steps need approval, guards stop small models from going round in circles, and a second look checks that every part of a request is really done. | Python · GTK · KWin · Ollama · CI |
| **[jarvis-opencode](https://github.com/nareshconda/jarvis-opencode)** | An offline coding agent for the terminal (MIT). It runs OpenCode on local Ollama models across three machines, fixes Ollama's context handling, proves each model can really call tools with an edit test, and wakes sleeping GPU nodes. It works on files far larger than the model's context, piece by piece. | Python · OpenCode · Ollama · CI |
| **[secscan](https://github.com/nareshconda/secscan)** | A read-only security, configuration and CVE scanner for homelabs and servers (MIT). It audits the local machine or a whole fleet over SSH, with no agents installed. It covers six layers, from OS and SSH hardening through Docker and Kubernetes risks to live OSV.dev CVE lookups, and produces a colour-coded PDF report with fix commands. Passwords stay in memory and never touch disk. | Python · SSH · OSV.dev · ReportLab |
| **[work-assistant-ai](https://github.com/nareshconda/work-assistant-ai)** | An LLM operations assistant. It queries PostgreSQL and Azure Synapse (read-only by default) and runs approved scripts as tools, streaming the output live. | Python · WebSockets · SQL |
| **[wayland-pc-agent](https://github.com/nareshconda/wayland-pc-agent)** | A token-protected HTTP API that lets AI agents control Linux/KDE Wayland desktops reliably, using a closed-loop uinput pointer, the AT-SPI accessibility tree and allow-listed commands. Has CI and tests. | Python · uinput · AT-SPI |
| **[Ragifier-AI](https://github.com/nareshconda/Ragifier-AI)** | Chat with documents and get page-level citations. Retrieval combines BM25 keyword search with embeddings, over PDF, Office, HTML and code files. | Python · RAG · BM25 |

<p align="center">
  <a href="https://github.com/nareshconda/jarvis-brain"><img src="https://raw.githubusercontent.com/nareshconda/jarvis-brain/main/docs/img/hud-speaking.jpg" alt="jarvis-brain HUD: a graph of the assistant's memory, glowing where memories are recalled, with subtitles of what it is saying" width="85%"></a>
  <br><sub>The jarvis-brain HUD, rendered from demo data: recalled memories glow gold while Jarvis speaks.</sub>
</p>

## 🏠 Home lab

Five machines and 20+ services, run like a small production estate: everything in containers, published through a zero-trust tunnel with single sign-on in front, and monitored.

<p align="center">
  <img src="homelab-architecture-v2.png" alt="Home lab architecture: browsers reach a zero-trust tunnel with SSO, then a Raspberry Pi 5 control plane running the Jarvis orchestrator, k3s and storage, with a Pi Zero, a Mac mini and two GPU PCs, and cloud AI APIs as fallback" width="100%">
</p>

| Machine | Role | Runs |
|---|---|---|
| **Raspberry Pi 5** | k3s control node and edge | k3s with namespaces for automation, cloud, monitoring and proxy apps · Traefik ingress · Cloudflare Tunnel · Authentik SSO (with PostgreSQL) and a k3s outpost · private Docker registry · Jarvis server · Home Assistant and Matter server · Prometheus, Grafana and node-exporter · Headlamp and Kubernetes Dashboard · a wake-on-demand proxy |
| **Raspberry Pi Zero** | Network services | Pi-hole (DNS and DHCP) · Mosquitto MQTT broker · MQTT bridge for game-console automation · nginx |
| **Mac mini (Apple Silicon)** | Storage, media and AI | Nextcloud (MariaDB and Redis) · Immich with machine learning (PostgreSQL with vector search) · Kokoro text-to-speech · browser-based Linux desktop · Ollama with a 27B model tuned to run fully on the GPU · launchd services for Jarvis voice · the jarvis-brain memory service, live HUD and Obsidian vault (synced to phones with Syncthing) |
| **GPU PCs** (two, one on CachyOS Linux) | Local LLM nodes | Ollama with Qwen and Gemma models, from fast 9B models to a 35B mixture-of-experts, woken on demand through Home Assistant |

**How it fits together**

- **Access:** public apps go through Cloudflare Tunnel, so the house network has no open inbound ports. Traefik routes them inside the cluster, and Authentik checks who you are before anything loads.
- **Builds and deploys:** images are pushed to my own registry on the Pi and deployed to k3s with manifests.
- **Monitoring and security:** Prometheus scrapes the nodes, and Grafana dashboards show CPU, memory, disk and NAS usage. I've recovered the cluster from disk-pressure evictions using these. [secscan](https://github.com/nareshconda/secscan) audits every machine for misconfigurations and known CVEs.
- **AI:** Jarvis spreads requests across the Mac and the GPU PCs, wakes sleeping machines when needed, and falls back to cloud models.
- **Memory:** every night the Mac collects new chats from all my AI tools and indexes them; once a week it wakes a GPU PC to update the wiki with a local Qwen model, then puts it back to sleep. Jarvis checks this memory before each reply.

## 🔧 Open-source contributions

- **[ollama/ollama #19527](https://github.com/ollama/ollama/pull/19527):** documents the Apple Silicon GPU memory limit and how to raise it, with measured benchmarks *(under review)*
- **[jinliu/kdotool #69](https://github.com/jinliu/kdotool/pull/69):** adds a `setwindowgeometry` command for KDE window automation, in Rust *(under review)*

## 🧰 Toolbox

**Networking:** TCP/IP · IPv4/IPv6 · VLANs · Routing & Switching · Firewalls & ACLs · DHCP/DNS · Wi-Fi/LAN · MQTT

![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat&logo=traefikproxy&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare%20Tunnel-F38020?style=flat&logo=cloudflare&logoColor=white)
![Authentik](https://img.shields.io/badge/Authentik-FD4B2D?style=flat&logo=authentik&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?style=flat&logo=pihole&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-18BCF2?style=flat&logo=homeassistant&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)

**Automation & DevOps**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![KDE Plasma](https://img.shields.io/badge/KDE%20Plasma-Wayland-1D99F3?style=flat&logo=kdeplasma&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![OSV.dev](https://img.shields.io/badge/OSV.dev-CVE%20scanning-4285F4?style=flat&logo=google&logoColor=white)

**Cloud, data & observability**

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-FTS5-003B57?style=flat&logo=sqlite&logoColor=white)
![Nextcloud](https://img.shields.io/badge/Nextcloud-0082C9?style=flat&logo=nextcloud&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)

**AI & AI coding agents**

![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=claude&logoColor=white)
![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-4285F4?style=flat&logo=google&logoColor=white)
![OpenCode](https://img.shields.io/badge/OpenCode-offline%20coding%20agent-111111?style=flat)
![LLM Agents](https://img.shields.io/badge/LLM%20Agents-tool%20calling-8A2BE2?style=flat)
![RAG](https://img.shields.io/badge/RAG-BM25%20%2B%20embeddings-8A2BE2?style=flat)
![Hermes Agent](https://img.shields.io/badge/Hermes%20Agent-LLM%20wiki-8A2BE2?style=flat)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat&logo=obsidian&logoColor=white)
![Syncthing](https://img.shields.io/badge/Syncthing-0891D1?style=flat&logo=syncthing&logoColor=white)

## 💼 Experience

| Role | Where | When |
|---|---|---|
| Smart Meter Cloud Engineer | Virgin Media O2 | 2022 – now |
| 3rd Line IT Support | Kingston University | 2021 – 2022 |
| SDN Backend Developer | BT (British Telecom) | 2019 – 2020 |

---

<p align="center"><i>Feel free to open an issue on any repo, or email me at mail@nareshconda.com.</i></p>

<p align="center">
  <img src="./assets/hero.png" alt="Bilal Orabi — Building software from foundations to AI" width="100%" />
</p>

> I enjoy understanding how software works under the hood and turning that into practical projects — from **backend applications and systems fundamentals** to **AI-powered tools** and **containerized infrastructure**.

---

<p align="center">
  <img src="./assets/section-systems.png" alt="01 — Systems & Backend" width="100%" />
</p>

| Project | Overview | Core Stack |
| :--- | :--- | :--- |
| [**DVLD — Driving License Management System**](https://github.com/BilalOrabi/Driving_License_Management_System) | Full-lifecycle desktop license management application built with a **3-Tier Architecture** (Presentation, Business Logic, Data Access) covering testing workflows, renewals, replacements, and international permits. | `C#` `.NET 4.8` `WinForms` `ADO.NET` `SQL Server` |
| [**HTTP/1.1 Server from Scratch**](https://github.com/BilalOrabi/HTTP-1.1-server-from-scratch) | Concurrent HTTP/1.1 server over raw TCP sockets in Go — streaming request/header parser, chunked transfer encoding, SHA-256 trailers, reverse proxying, and graceful shutdown. | `Go` `TCP/UDP` `HTTP/1.1` `State Machine` |
| [**Codexion**](https://github.com/BilalOrabi/Codexion) | Multithreaded simulation engine in pure C solving Dining Philosophers with deadlock prevention, custom Min-Heap FIFO/EDF scheduling, cooldowns, and `<10ms` watchdog monitoring. | `C` `pthreads` `Mutex` `Min-Heap` `Valgrind` |
| [**Pac-Man (Clean Architecture)**](https://github.com/BilalOrabi/Pac-Man) | Decoupled Python game engine separating domain logic from Pygame rendering — BFS ghost AI, 10 procedural mazes, finite state machine, and **525+ pytest tests** with strict `mypy` & `flake8`. | `Python` `Pygame` `BFS` `pytest` `mypy` `uv` |
| [**A-Maze-ing**](https://github.com/BilalOrabi/A_maze_ing) | Modular Python maze generator & BFS solver using MVC & Strategy patterns, Randomized DFS, ANSI terminal rendering, a pip-installable Poetry wheel, and GitHub Actions CI. | `Python` `Poetry` `DFS/BFS` `GitHub Actions` |
| [**Push_swap**](https://github.com/BilalOrabi/Push_swap) | Adaptive two-stack sorting engine in pure C — selects Selection, Range-Partition, or Bitwise Radix Sort based on input disorder with `--bench` profiling. | `C` `Algorithms` `Radix Sort` `Data Structures` |

> **42 C Foundations:** Built core C utilities from scratch — [**libft**](https://github.com/BilalOrabi/libft) *(43 libc & linked-list functions)* · [**ft_printf**](https://github.com/BilalOrabi/Printf) *(variadic `printf` reimplementation)* · [**GetNextLine**](https://github.com/BilalOrabi/GetNextLine) *(buffered `read()` line reader)*.

---

<p align="center">
  <img src="./assets/section-ai.png" alt="02 — AI & Agentic Systems" width="100%" />
</p>

| Project | Overview | Core Stack | Status |
| :--- | :--- | :--- | :---: |
| **RAG against the Machine** <!-- When public, replace with: [**RAG against the Machine**](https://github.com/BilalOrabi/rag-against-the-machine) --> | Local Retrieval-Augmented Generation pipeline over codebase & docs — AST/Markdown chunking, BM25 retrieval, IoU/Recall@k evaluation, and local `Qwen3-0.6B` generation. | `Python` `PyTorch` `BM25` `Qwen3` `Pydantic` | `WIP · Private` |
| [**call_me_maybe**](https://github.com/BilalOrabi/call_me_maybe) | LLM function calling via **constrained decoding** — guiding models to produce structured, reliable tool calls. | `Python` `LLMs` `Constrained Decoding` | `Public` |
| [**Exploring-OpenCode**](https://github.com/BilalOrabi/Exploring-OpenCode) | Exploration of agentic coding workflows with OpenCode — composable skills, `AGENTS.md` context rules, custom agents, TypeScript plugins, MCP servers, and safety guardrails. | `OpenCode` `MCP` `TypeScript` `Agent Skills` | `Public` |
| [**AI-Engineering-Mentor**](https://github.com/BilalOrabi/AI-Engineering-Mentor) | Structured 8-stage AI engineering and mentorship workflow covering planning, system design, debugging, code review, and retrospectives. | `Prompt Systems` `Workflows` `Engineering` | `Public` |

---

<p align="center">
  <img src="./assets/section-devops.png" alt="03 — DevOps & Infrastructure" width="100%" />
</p>

| Project | Overview | Core Stack |
| :--- | :--- | :--- |
| [**Kubernetes-Practice**](https://github.com/BilalOrabi/Kubernetes-Practice) | Declarative Kubernetes manifests for a multi-service app featuring **Gateway API (Envoy)**, `HTTPRoute`s, **HPA** autoscaling, multi-container Pods, PVCs, health probes, Jobs & CronJobs. | `Kubernetes` `Envoy Gateway` `HPA` `YAML` |
| [**Multi-Container Infrastructure (42 Inception)**](https://github.com/BilalOrabi/Multi-Container-Infrastructure--IaaC-) | 3-tier containerized WordPress stack with Docker Compose & Makefile — NGINX TLSv1.2+ reverse proxy, PHP-FPM, MariaDB, bridge networking, named volumes, and Docker Secrets. | `Docker` `Docker Compose` `NGINX` `TLS` `IaC` |
| [**Born2BeRoot**](https://github.com/BilalOrabi/Born2BeRoot) | Hardened Debian Linux virtual server — encrypted LVM partitioning, AppArmor, UFW firewall, hardened SSH, sudo audit logging, and cron monitoring. | `Linux` `Debian` `LVM` `AppArmor` `UFW` `SSH` |
| [**learn-cicd-starter**](https://github.com/BilalOrabi/learn-cicd-starter) | Automated GitHub Actions CI/CD pipeline for a Go + SQL backend — PR testing with coverage, `gosec` security checks, `staticcheck`, and production builds. | `GitHub Actions` `CI/CD` `Go` `gosec` `Docker` |

---

### Core Toolkit

| Area | Technologies |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C-0B1221?style=flat-square&logo=c&logoColor=A8B9CC) ![Go](https://img.shields.io/badge/Go-0B1221?style=flat-square&logo=go&logoColor=00ADD8) ![Python](https://img.shields.io/badge/Python-0B1221?style=flat-square&logo=python&logoColor=3776AB) ![C# / .NET](https://img.shields.io/badge/C%23%20%2F%20.NET-0B1221?style=flat-square&logo=dotnet&logoColor=512BD4) ![SQL](https://img.shields.io/badge/SQL-0B1221?style=flat-square&logo=postgresql&logoColor=4169E1) ![Bash](https://img.shields.io/badge/Bash-0B1221?style=flat-square&logo=gnubash&logoColor=4EAA25) ![TypeScript](https://img.shields.io/badge/TypeScript-0B1221?style=flat-square&logo=typescript&logoColor=3178C6) |
| **AI & Agents** | ![PyTorch](https://img.shields.io/badge/PyTorch-0B1221?style=flat-square&logo=pytorch&logoColor=EE4C2C) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-0B1221?style=flat-square&logo=huggingface&logoColor=FFD21E) ![MCP](https://img.shields.io/badge/MCP-0B1221?style=flat-square&logo=modelcontextprotocol&logoColor=F4F1EA) ![RAG](https://img.shields.io/badge/RAG-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![BM25](https://img.shields.io/badge/BM25-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![Constrained Decoding](https://img.shields.io/badge/Constrained_Decoding-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![OpenCode](https://img.shields.io/badge/OpenCode-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) |
| **DevOps & Infra** | ![Docker](https://img.shields.io/badge/Docker-0B1221?style=flat-square&logo=docker&logoColor=2496ED) ![Kubernetes](https://img.shields.io/badge/Kubernetes-0B1221?style=flat-square&logo=kubernetes&logoColor=326CE5) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0B1221?style=flat-square&logo=githubactions&logoColor=2088FF) ![Debian](https://img.shields.io/badge/Debian-0B1221?style=flat-square&logo=debian&logoColor=A81D33) ![Linux](https://img.shields.io/badge/Linux-0B1221?style=flat-square&logo=linux&logoColor=FCC624) ![NGINX](https://img.shields.io/badge/NGINX-0B1221?style=flat-square&logo=nginx&logoColor=009639) ![UFW](https://img.shields.io/badge/UFW-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![AppArmor](https://img.shields.io/badge/AppArmor-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) |
| **Data & Quality** | ![MariaDB](https://img.shields.io/badge/MariaDB-0B1221?style=flat-square&logo=mariadb&logoColor=C0765A) ![SQL Server](https://img.shields.io/badge/SQL_Server-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![Pydantic](https://img.shields.io/badge/Pydantic-0B1221?style=flat-square&logo=pydantic&logoColor=E92063) ![pytest](https://img.shields.io/badge/pytest-0B1221?style=flat-square&logo=pytest&logoColor=0A9EDC) ![uv](https://img.shields.io/badge/uv-0B1221?style=flat-square&logo=uv&logoColor=DE5FE9) ![Makefile](https://img.shields.io/badge/Makefile-0B1221?style=flat-square&logo=gnu&logoColor=F4F1EA) ![mypy](https://img.shields.io/badge/mypy-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![flake8](https://img.shields.io/badge/flake8-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) ![Valgrind](https://img.shields.io/badge/Valgrind-0B1221?style=flat-square&labelColor=0B1221&color=1D283E) |

---

<p align="center">
  <sub>42 Irbid · Learning from first principles, building step by step.</sub>
</p>

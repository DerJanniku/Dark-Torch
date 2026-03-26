# 🔦 Dark-Torch

[![Python CI](https://github.com/DerJanniku/Dark-Torch/actions/workflows/python-ci.yml/badge.svg)](https://github.com/DerJanniku/Dark-Torch/actions)
[![React CI](https://github.com/DerJanniku/Dark-Torch/actions/workflows/frontend-ci.yml/badge.svg)](https://github.com/DerJanniku/Dark-Torch/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Platform-Docker-blue?logo=docker)](docker-compose.yml)

**Illuminate your codebase. A specialized tool for architectural visualization and context-aware project management.**

Dark-Torch bridge the gap between abstract source code and human understanding. It analyzes file connections, visualizes dependencies in a graph, and allows developers to attach contextual notes directly to specific project modules.

---

## 🏗 System Architecture

Dark-Torch follows a microservice-oriented design to separate intensive code analysis from the interactive user experience.

```mermaid
graph TD
    subgraph Frontend
        UI[React / Vite Dashboard]
        Graph[Visualization Engine]
    end
    subgraph Backend
        API[FastAPI Service]
        Analy[AST / Git Analyzer]
        AI[AI Context Service]
    end
    DB[(SQLite / PostgreSQL)]
    
    UI <--> API
    API --> Analy
    API <--> DB
    Analy --> AI
```

### Key Technical Pillars:
- **Structural Analysis:** Utilizes AST (Abstract Syntax Tree) parsing to identify logical links between modules.
- **Git Intelligence:** Hooks into local and remote repositories to track architectural evolution.
- **Dynamic Visualization:** Interactive force-directed graphs for deep-dive code exploration.

---

## ✨ Features

- **🚀 Automated Code Mapping:** Import any Git repository and generate a structural map in seconds.
- **📝 Contextual Notes:** Persistent, node-level documentation that stays with your code.
- **🔎 Deep Dependency Inspection:** Uncover hidden circular dependencies and complex module coupling.
- **🔒 Private by Design:** Runs entirely in Docker. Your proprietary code never leaves your infrastructure.
- **🤖 AI-Ready Logic:** Integrated hooks for future LLM-based architectural advice.

---

## 🛠 Tech Stack

| Component | Technologies |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, D3.js / Cytoscape |
| **Backend** | Python 3.11+, FastAPI, Pydantic |
| **Analysis** | LibCST, GitPython |
| **Infrastructure** | Docker, Docker Compose, Nginx |

---

## 🚀 Getting Started

### Quick Launch (Docker)
```bash
# Clone the repository
git clone https://github.com/DerJanniku/Dark-Torch.git
cd Dark-Torch

# Start services
docker-compose up --build
```

Access the dashboard at `http://localhost:80` (or as configured in `nginx.conf`).

---

## 🤝 Professional Standards

We maintain a high bar for code quality and collaboration. 

- **Testing:** Every core logic update requires a passing suite of `pytest` and `vitest` checks.
- **Documentation:** All architectural changes must be reflected in the internal Wiki.
- **Branching:** We utilize strict PR-based workflows for all feature updates.

Interested in helping? Read our [Contributing Guide](CONTRIBUTING.md).

---

<p align="center">
  <b>Designed and engineered by DerJanniku</b><br>
  <i>Empowering developers to understand the complex.</i>
</p>

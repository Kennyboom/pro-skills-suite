# Professional Skills Suite 🏗️

![Skills](https://img.shields.io/badge/Skills-30-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![AI Agent](https://img.shields.io/badge/AI_Agent-Ready-purple?style=for-the-badge)

> A comprehensive suite of **30 professional skills** for AI Agents, covering project management, mobile development, systems programming, AI engineering, and Boom Open platform development.

---

## 🎯 What Is This?

This repository contains modular **SKILL.md** files that teach AI Agents (Antigravity, Claude, Copilot, Cursor) how to perform expert-level development across the entire software lifecycle.

Each skill contains deep domain knowledge, code examples, templates, and best practices drawn from the latest industry standards (2025-2026).

## 📦 Skills Overview

### 🏢 Project Management & SDLC (8 skills)

| # | Skill | Role | Key Capabilities |
|---|-------|------|-----------------|
| 1 | [`business-analyst`](skills/business-analyst/SKILL.md) | Business Analyst | Requirements engineering, stakeholder analysis, process modeling |
| 2 | [`product-owner`](skills/product-owner/SKILL.md) | Product Owner | Vision, backlog, RICE/MoSCoW/WSJF prioritization, PRDs |
| 3 | [`domain-modeler`](skills/domain-modeler/SKILL.md) | Domain Expert | Event Storming, DDD, bounded contexts, story mapping |
| 4 | [`software-architect`](skills/software-architect/SKILL.md) | Architect | C4 model, API design, ADRs, cloud-native patterns |
| 5 | [`project-planner`](skills/project-planner/SKILL.md) | Project Manager | WBS, PERT/Monte Carlo, RAID log, SAFe PI Planning |
| 6 | [`workflow-designer`](skills/workflow-designer/SKILL.md) | DevOps Engineer | CI/CD pipelines, Git branching, deployment strategies |
| 7 | [`qa-strategist`](skills/qa-strategist/SKILL.md) | QA Architect | Test pyramid, contract testing, quality gates, TDD/BDD |
| 8 | [`tech-lead`](skills/tech-lead/SKILL.md) | Tech Lead | Tech debt, incident response, build-vs-buy, culture |

### 📱 Mobile Development (6 skills)

| # | Skill | Focus | Key Capabilities |
|---|-------|-------|-----------------|
| 9 | [`react-native-expert`](skills/react-native-expert/SKILL.md) | React Native / Expo | Expo Router, NativeWind, Zustand, TanStack Query, EAS |
| 10 | [`flutter-expert`](skills/flutter-expert/SKILL.md) | Flutter / Dart 3+ | BLoC/Riverpod, GoRouter, Freezed, golden tests |
| 11 | [`android-native`](skills/android-native/SKILL.md) | Android / Kotlin | Jetpack Compose, MVVM+Hilt, Coroutines, Room, Material 3 |
| 12 | [`ios-native`](skills/ios-native/SKILL.md) | iOS / Swift | SwiftUI, Observation, async/await, SwiftData, SPM |
| 13 | [`mobile-ui-ux`](skills/mobile-ui-ux/SKILL.md) | Design | Material 3 vs HIG, accessibility, gestures, dark mode |
| 14 | [`mobile-devops`](skills/mobile-devops/SKILL.md) | CI/CD | Fastlane, EAS, code signing, TestFlight, ASO |

### ⚙️ Systems & Web Programming (4 skills)

| # | Skill | Focus | Key Capabilities |
|---|-------|-------|-----------------|
| 15 | [`rust-expert`](skills/rust-expert/SKILL.md) | Rust | Ownership, async Tokio, Axum, serde, traits, Wasm |
| 16 | [`go-expert`](skills/go-expert/SKILL.md) | Go | Goroutines, generics, gRPC, Docker/K8s, OpenTelemetry |
| 17 | [`webassembly-expert`](skills/webassembly-expert/SKILL.md) | Wasm | WASI, Component Model, Rust→Wasm, edge deployment |
| 18 | [`graphql-expert`](skills/graphql-expert/SKILL.md) | GraphQL | Schema design, DataLoader, Federation 2, subscriptions |

### 🤖 AI Engineering (4 skills)

| # | Skill | Focus | Key Capabilities |
|---|-------|-------|-----------------|
| 19 | [`rag-engineer`](skills/rag-engineer/SKILL.md) | RAG | Chunking, vector DBs, hybrid search, reranking, RAGAS |
| 20 | [`ai-agent-architect`](skills/ai-agent-architect/SKILL.md) | AI Agents | LangGraph, CrewAI, function calling, multi-agent, memory |
| 21 | [`mlops-engineer`](skills/mlops-engineer/SKILL.md) | MLOps | vLLM, LoRA, evaluation, monitoring, guardrails, cost |
| 22 | [`multimodal-ai`](skills/multimodal-ai/SKILL.md) | Multimodal | Vision, image gen, Whisper/TTS, video, CLIP |

### 🏪 Boom Open Platform (8 skills) — NEW

| # | Skill | Focus | Key Capabilities |
|---|-------|-------|-----------------|
| 23 | [`rustdesk-fork-expert`](skills/rustdesk-fork-expert/SKILL.md) | Remote Desktop | RustDesk v1.4.6 fork, AI control layer, gRPC bridge, cross-platform build |
| 24 | [`ollama-integration-expert`](skills/ollama-integration-expert/SKILL.md) | Local AI Engine | Tiered brain (PicoLM→Ollama→Cloud), streaming, multimodal Gemma 3n |
| 25 | [`flowise-fork-expert`](skills/flowise-fork-expert/SKILL.md) | Visual Builder | Flowise 3.0.13 fork, custom nodes, Agent Flows v2, Tauri embedding |
| 26 | [`grpc-rust-expert`](skills/grpc-rust-expert/SKILL.md) | gRPC Bridge | tonic + prost, proto definitions, bidirectional streaming, Node.js client |
| 27 | [`wasm-sandbox-expert`](skills/wasm-sandbox-expert/SKILL.md) | Security | Wasmtime WASM sandbox, permission system, resource limits, isolation |
| 28 | [`desktop-automation-expert`](skills/desktop-automation-expert/SKILL.md) | Desktop Control | enigo mouse/keyboard, screenshots, AI vision pipeline, multi-monitor |
| 29 | [`hand-toml-spec`](skills/hand-toml-spec/SKILL.md) | Package Format | HAND.toml specification, SKILL.md structure, validation, marketplace |
| 30 | [`marketplace-backend-expert`](skills/marketplace-backend-expert/SKILL.md) | Marketplace API | SQLite schema, FTS5 search, credit system, review pipeline, payouts |

## 🛠️ Installation

### For Antigravity / Agent Skills
```bash
cd /path/to/your/skills/folder
git clone https://github.com/Kennyboom/pro-skills-suite.git
```

### For GitHub Copilot
Copy individual skill folders to `.github/skills/` in your repository.

### Manual Reference
Read individual `SKILL.md` files for frameworks, templates, and best practices.

## 💡 Example Prompts

```
"Using the react-native-expert skill, build a product listing screen with Expo Router and TanStack Query."

"Using the flutter-expert skill, set up Clean Architecture with BLoC for a new Flutter app."

"Using the rag-engineer skill, design a RAG pipeline with hybrid search and reranking."

"Using the ai-agent-architect skill, build a multi-agent research system with LangGraph."

"Using the rust-expert skill, create an Axum REST API with SQLx and structured error handling."

"Using the ollama-integration-expert skill, implement a tiered AI brain with local Gemma 3n."

"Using the marketplace-backend-expert skill, build a credit-based marketplace with FTS5 search."
```

## 📂 Repository Structure

```
pro-skills-suite/
├── README.md
├── LICENSE
└── skills/
    ├── business-analyst/           ← Project Management (8)
    ├── product-owner/
    ├── domain-modeler/
    ├── software-architect/
    ├── project-planner/
    ├── workflow-designer/
    ├── qa-strategist/
    ├── tech-lead/
    ├── react-native-expert/        ← Mobile (6)
    ├── flutter-expert/
    ├── android-native/
    ├── ios-native/
    ├── mobile-ui-ux/
    ├── mobile-devops/
    ├── rust-expert/                ← Systems & Web (4)
    ├── go-expert/
    ├── webassembly-expert/
    ├── graphql-expert/
    ├── rag-engineer/               ← AI Engineering (4)
    ├── ai-agent-architect/
    ├── mlops-engineer/
    ├── multimodal-ai/
    ├── rustdesk-fork-expert/       ← Boom Open Platform (8) 🆕
    ├── ollama-integration-expert/
    ├── flowise-fork-expert/
    ├── grpc-rust-expert/
    ├── wasm-sandbox-expert/
    ├── desktop-automation-expert/
    ├── hand-toml-spec/
    └── marketplace-backend-expert/
```

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

# Professional Skills Suite 🏗️

![Skills](https://img.shields.io/badge/Skills-8-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![AI Agent](https://img.shields.io/badge/AI_Agent-Ready-purple?style=for-the-badge)

> A comprehensive suite of **8 professional skills** for AI Agents, covering the entire software development lifecycle — from business analysis to production deployment.

---

## 🎯 What Is This?

This repository contains modular **SKILL.md** files that teach AI Agents (Antigravity, Claude, Copilot, Cursor) how to perform expert-level planning, analysis, and architecture for **enterprise software projects**.

Each skill contains deep domain knowledge, templates, frameworks, and best practices drawn from the latest industry standards (2025-2026).

## 📦 Skills Overview

| # | Skill | Role | Key Capabilities |
|---|-------|------|-----------------|
| 1 | [`business-analyst`](skills/business-analyst/SKILL.md) | Business Analyst | Requirements engineering, stakeholder analysis, process modeling, gap analysis |
| 2 | [`product-owner`](skills/product-owner/SKILL.md) | Product Owner | Vision, backlog management, prioritization (RICE, MoSCoW, WSJF), Shape Up, PRDs |
| 3 | [`domain-modeler`](skills/domain-modeler/SKILL.md) | Domain Expert | Event Storming, DDD, bounded contexts, story mapping, ubiquitous language |
| 4 | [`software-architect`](skills/software-architect/SKILL.md) | Software Architect | System design, C4 model, API design, ADRs, cloud-native patterns |
| 5 | [`project-planner`](skills/project-planner/SKILL.md) | Project Manager | WBS, estimation (PERT, Monte Carlo), RAID log, Agile ceremonies, SAFe PI Planning |
| 6 | [`workflow-designer`](skills/workflow-designer/SKILL.md) | DevOps Engineer | CI/CD pipelines, Git branching, code review process, deployment strategies |
| 7 | [`qa-strategist`](skills/qa-strategist/SKILL.md) | QA Architect | Test pyramid, contract testing, performance testing, quality gates, TDD/BDD |
| 8 | [`tech-lead`](skills/tech-lead/SKILL.md) | Tech Lead | Tech debt management, incident response, build-vs-buy, engineering culture |

## 🔄 Recommended Workflow

```
Business Analyst → Product Owner → Domain Modeler → Software Architect
                                                          ↓
Tech Lead ← QA Strategist ← Workflow Designer ← Project Planner
```

**Phase 1 — Discovery**: Use `business-analyst` and `product-owner` to understand the problem and define the product.

**Phase 2 — Modeling**: Use `domain-modeler` to decompose the domain and `software-architect` to design the system.

**Phase 3 — Planning**: Use `project-planner` to scope, estimate, and plan the delivery.

**Phase 4 — Execution**: Use `workflow-designer` for CI/CD and development processes.

**Phase 5 — Quality**: Use `qa-strategist` for testing strategy and quality gates.

**Phase 6 — Leadership**: Use `tech-lead` for ongoing technical decisions and team processes.

## 🛠️ Installation

### For Antigravity / Agent Skills
Clone into your agent's skills directory:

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
"Using the business-analyst skill, perform a stakeholder analysis for our e-commerce platform."

"Using the product-owner skill, create a PRD for the new checkout feature with RICE prioritization."

"Using the domain-modeler skill, run an Event Storming session for the order management domain."

"Using the software-architect skill, design a C4 Container diagram for our microservices."

"Using the project-planner skill, create a WBS with 3-point estimation for the MVP."

"Using the qa-strategist skill, design a test pyramid and quality gates for our CI/CD pipeline."
```

## 📂 Repository Structure

```
pro-skills-suite/
├── README.md
├── LICENSE
└── skills/
    ├── business-analyst/SKILL.md
    ├── product-owner/SKILL.md
    ├── domain-modeler/SKILL.md
    ├── software-architect/
    │   ├── SKILL.md
    │   └── templates/adr-template.md
    ├── project-planner/
    │   ├── SKILL.md
    │   └── templates/project-charter.md
    ├── workflow-designer/SKILL.md
    ├── qa-strategist/SKILL.md
    └── tech-lead/SKILL.md
```

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

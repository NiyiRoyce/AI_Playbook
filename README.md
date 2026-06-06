# The AI Playbook

**A Practical Software Engineering Workflow for Building with LLMs**
*by Adeniyi Adebowale — niyi.py@gmail.com | Version 1.0*

---

## Overview

A structured guide for AI-assisted software development built around one core idea:

> *Prompts are not the source of truth. Intent is.*

Most AI dev failures stem from the model misunderstanding the desired outcome — not from lacking coding ability. This playbook introduces an **Intent-First Development Workflow** to close that gap.

---

## What's Inside

| Part | Topic |
|------|-------|
| I | Core Philosophy — Intent over prompts |
| II | The Intent Compiler Pattern |
| III | Why XML as an intermediate representation |
| IV | Context Layers — separating concerns in prompts |
| V | Project Knowledge Files (`structure.md`, `architecture.md`, etc.) |
| VI | Intent Mapping — tracing code back to requirements |
| VII | Gap Analysis before coding |
| VIII | Prompt Generation Strategy |
| IX | Recommended 7-step workflow |
| X | Advanced Patterns — test gen, versioning, context compression |

---

## The Core Workflow

```
Human Requirement
      ↓
Intent Compiler
      ↓
XML Intent
      ↓
Prompt Generation
      ↓
Code Generation
      ↓
Intent Validation
```

---

## Key Concepts

- **Intent Compiler** — transforms loose business requirements into structured XML before any prompt is written
- **Context Layers** — separates intent, business rules, architecture, codebase structure, and task into distinct prompt sections
- **Gap Analysis** — surfaces missing requirements, edge cases, and security concerns *before* generation
- **Project Knowledge Files** — `structure.md`, `architecture.md`, `conventions.md`, `dependencies.md`, and `roadmap.md` prevent hallucinated imports and architecture drift
- **Prompt Versioning** — treats prompts as source artifacts (`v1.xml`, `v2.xml`) for reproducibility and team collaboration

---

## Files

| File | Description |
|------|-------------|
| `The_AI_Playbook.pdf` | Primary document (print-ready) |
| `The_AI_Playbook.html` | Web version with syntax-highlighted code blocks |
| `README.md` | This file |

---

*Model capabilities evolve rapidly — maintain benchmark-driven evaluations and reassess periodically.*

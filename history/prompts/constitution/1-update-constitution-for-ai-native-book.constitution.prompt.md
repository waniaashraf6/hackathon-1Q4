---
id: 1
title: Update constitution for AI-Native Book project
stage: constitution
date: 2025-12-26
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: Wania
command: /sp.constitution
labels: [constitution, spec-driven-development, ai-book]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
  - .specify/templates/plan-template.md
  - .specify/templates/spec-template.md
  - .specify/templates/tasks-template.md
tests:
  - none
---

## Prompt

/sp.constitution

Project: AI-Native Book with Embedded RAG Chatbot

Core principles:
- Spec-driven development using Spec-Kit Plus
- Accuracy through source-grounded content and verified code
- Clarity for technical readers
- Reproducibility and deployability
- No hallucinated APIs or features

Key standards:
- All book content generated from explicit specs
- Claude Code is the primary coding agent
- Docusaurus (Markdown/MDX) for book authoring
- Deploy to GitHub Pages without manual fixes
- All technical claims must map to working code
- RAG responses must be grounded strictly in book content
- Selected-text Q&A must use only the provided text span

Technical stack:
- Backend: FastAPI
- AI: OpenAI Agents / ChatKit SDKs
- Database: Neon Serverless Postgres
- Vector store: Qdrant Cloud (Free Tier)

Constraints:
- No placeholder or pseudo code in final output
- Free-tier limits respected
- Secure handling of secrets
- Reproducible setup from a clean repository

Success criteria:
- Book builds and deploys successfully

## Response snapshot

Updated the constitution file with project-specific principles for the AI-Native Book with Embedded RAG Chatbot project. The new constitution includes:

1. Core Principles:
   - Spec-Driven Development
   - Accuracy Through Source-Grounded Content
   - Clarity and Reproducibility
   - Technical Standards Compliance
   - RAG Integrity
   - Technical Stack Adherence

2. Development Constraints
3. Quality Requirements
4. Governance section

Also updated dependent templates (plan, spec, tasks) to align with the new constitution principles.

## Outcome

- ✅ Impact: New constitution created for AI-Native Book project with all specified principles
- 🧪 Tests: none
- 📁 Files: Updated 4 files to align with new constitution
- 🔁 Next prompts: Next steps would involve creating specs based on the new constitution
- 🧠 Reflection: The constitution now properly reflects the project requirements and will guide future development

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): PASS
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Create feature specifications based on the new constitution
<!-- SYNC IMPACT REPORT
Version change: N/A -> 1.0.0
Modified principles: N/A (new constitution)
Added sections: All sections (new constitution based on user requirements)
Removed sections: N/A
Templates requiring updates:
- .specify/templates/plan-template.md ⚠ pending
- .specify/templates/spec-template.md ⚠ pending
- .specify/templates/tasks-template.md ⚠ pending
Follow-up TODOs: None
-->
# AI-Native Book with Embedded RAG Chatbot Constitution

## Core Principles

### I. Spec-Driven Development
All development follows spec-driven approach using Spec-Kit Plus; every feature starts with explicit specifications before implementation; maintain clear traceability from requirements to code.

### II. Accuracy Through Source-Grounded Content
All content and code must be verified and grounded in authoritative sources; no hallucinated APIs or features allowed; technical claims must map to working code.

### III. Clarity and Reproducibility (NON-NEGOTIABLE)
Content must be clear for technical readers; all implementations must be reproducible and deployable; setup should work from a clean repository.

### IV. Technical Standards Compliance
Use Docusaurus (Markdown/MDX) for book authoring; deploy to GitHub Pages without manual fixes; Claude Code is the primary coding agent.

### V. RAG Integrity
RAG responses must be grounded strictly in book content; selected-text Q&A must use only the provided text span; maintain strict content boundaries.

### VI. Technical Stack Adherence
Backend: FastAPI; AI: OpenAI Agents/ChatKit SDKs; Database: Neon Serverless Postgres; Vector store: Qdrant Cloud (Free Tier); respect free-tier limits.

## Development Constraints

No placeholder or pseudo code in final output; secure handling of secrets; all book content generated from explicit specs; no hallucinated APIs or features.

## Quality Requirements

All technical claims must map to working code; deploy to GitHub Pages without manual fixes; reproducible setup from a clean repository; free-tier limits respected.

## Governance

This constitution guides all development decisions for the AI-Native Book project; all team members must follow spec-driven development principles; changes to this constitution require documented approval; all implementations must be deployable and reproducible.

**Version**: 1.0.0 | **Ratified**: 2025-12-26 | **Last Amended**: 2025-12-26

# Project context

## Product
- Name: AI Engineering Workspace
- Problem: Provide a repeatable, auditable workflow for a human-led AI team to plan, research, design, implement, test, review, market, and deliver digital products.
- Target users: Project owner / Product Owner and AI-assisted product, engineering, and marketing roles operating through persistent ChatGPT conversations, GitHub, and connected tools.
- Primary value: Coordinate specialist role chats around explicit tasks, shared repository context, traceable handoffs, tool permissions, and human approval gates.

## Scope and boundaries
- This repository is a Markdown-first operating system and reusable template for AI-assisted product and engineering work.
- It contains team instructions, agent role definitions, reusable skills, task tracking, dashboard assets, and GitHub Actions automation.
- It is not itself a customer-facing SaaS application or production autonomous-agent runtime.
- Current execution is human-coordinated: the user manually routes tasks and handoffs; GitHub is the shared source of truth.
- Agent profiles do not automatically create chats, share history, route tasks, enforce permissions, or provide unattended execution.
- The marketing practice is initially designed for Astron and its standalone digital products. It is an operating framework, not evidence that any market hypothesis has been validated.

## Technology
- Source of truth: Markdown in `docs/`.
- Tasks: Markdown with YAML-style frontmatter in `docs/tracking/tasks/`.
- Agent roles: `.github/agents/`; reusable skills: `.github/skills/`.
- Automation: Node.js scripts and GitHub Actions.
- Integrations available to owner: GitHub, Figma, Postman, Context7, and tldraw.
- No application frontend/backend/database or production agent runtime is defined in this template.
- Future runtime design is documented separately; it is not current functionality.

## Team and roles
The workspace includes Product Owner, Project Manager, Business Analyst, UI/UX Designer, Software Architect, Backend Engineer, Frontend Engineer, QA Engineer, Security Reviewer, DevOps Engineer, and Team Lead.

The marketing practice adds Marketing Director, Market Researcher, Product Marketing Manager, Growth Marketer, SEO & Content Strategist, and CRO & Analytics Specialist. The Marketing Director is the primary marketing intake/coordinator; specialists are engaged only when needed.

Each role is intended to have a dedicated persistent ChatGPT conversation. The user manually routes approved task/artifact links. The Product Owner retains final authority over product scope, positioning decisions with strategic impact, pricing, budgets, external communications, security-sensitive changes, production deployment, and other gated actions.

## Constraints
- Never commit secrets, access tokens, private keys, or personal data.
- Agents may research, draft, analyze, and prepare changes; consequential actions require explicit owner approval.
- Record material architecture decisions as ADRs.
- Every meaningful workstream has a stable task file and durable handoff.
- Chat history is not authoritative shared memory; persist tasks, decisions, artifacts, and evidence in GitHub.
- Do not manually edit generated `dashboard/data/dashboard.json`; use the documented build script.
- Work on feature branches and propose changes through PRs.
- Prefer existing tools and lightweight processes; record cost considerations before recurring/high-volume agent execution.
- Marketing must distinguish verified evidence from assumptions; never fabricate demand, customer quotes, market size, conversion data, or competitor claims.
- No ad spend, bulk outreach, public publishing, or customer data processing without explicit approval and appropriate privacy controls.

## Current state
- Engineering workspace foundation and persistent-chat operating model are documented.
- Eleven product/engineering role profiles exist, alongside the new six-role marketing practice.
- Marketing operating system, specialist skills, opportunity brief, experiment card, and TASK-MKT-001 are being introduced on a feature branch.
- Chat-to-chat routing and shared runtime memory remain manual; no autonomous marketing execution runtime exists.

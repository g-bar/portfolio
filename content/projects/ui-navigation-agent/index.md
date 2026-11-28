---
title: "AI UI Navigation Agent"
description: "Component-registered frontend tools and deterministic guardrails for the Open Brain Platform AI assistant"
---

{{< video src="videos/ui-navigation-agent.mp4" >}}

**Role:** Lead Engineer

**Project:** [Open Brain Platform](../open-brain-platform/)

**Stack:** TypeScript, React, Next.js, Hono, Vercel AI SDK, Zod, JSON Patch, PostgreSQL

---

## Context

The Open Brain Platform spans dozens of nested routes, modals, and multi-step scientific workflows. Its AI assistant could query data and suggest links, but could not act inside the UI or operate on live client state.

I designed and built a full-stack frontend tool runtime across the Next.js app and the Hono/Vercel AI SDK backend so the assistant can navigate the interface, highlight controls, and edit active workflow forms directly in the browser. Safety is enforced through deterministic runtime guardrails, not prompt rules.

## Architecture and guardrails

- **Mount-scoped tool registration:** React components expose actions only while mounted and actionable (opening panels, buying credits, running notebooks, editing settings). Opener tools unregister when the target view is already open, making invalid or redundant calls structurally impossible. Only JSON Schemas and approval flags go to the backend agent loop; handlers stay in the browser.
- **Deterministic execution and concurrency locks:** Tools invoke real component handlers through React refs (pulsing each target control first) with no DOM selectors or synthetic clicks. Once a turn touches the page, an overlay blocks competing user clicks across chained tool steps while leaving the chat panel open for approvals and cancellation.
- **Live state checks and clean stream recovery:** Before running, the runtime verifies arguments against live component state and fails cleanly if the page changed mid-turn. Opener actions wait for the next screen's tools to mount before returning, resumed turns send only compact client tool results and approvals, and interrupted or dangling frontend tool calls are automatically failed so threads cannot deadlock.
- **Schema-scoped workflow state:** JSON-Patch form editing and config validation execute in the browser against live form state, with the tool prompt scoped to the active page's single JSON Schema, live diff highlights, and snapshot restore.

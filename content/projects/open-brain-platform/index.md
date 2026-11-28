---
title: "Open Brain Platform"
description: "Web platform for simulating neuronal circuits"
---

**Site:** <a href="https://www.openbraininstitute.org/" target="_blank">openbraininstitute.org</a>

**Role:** Full-Stack Developer

---

A web platform for simulating neuronal circuits inside access-controlled virtual labs and projects. Users work with morphologies, electrical models, and circuit datasets, and can use an integrated AI agent to query data and run simulations.

## Architecture

- **Core Web App** (Next.js, React, TypeScript) — Frontend UI. <a href="https://github.com/openbraininstitute/core-web-app" target="_blank"><img src="https://img.shields.io/badge/GitHub-core--web--app-181717?logo=github" style="display:inline;vertical-align:middle;height:16px;"></a>
- **EntityCore** (Python, PostgreSQL) — Central data repository and API. <a href="https://github.com/openbraininstitute/entitycore" target="_blank"><img src="https://img.shields.io/badge/GitHub-entitycore-181717?logo=github" style="display:inline;vertical-align:middle;height:16px;"></a>
- **Obi-One** (Python, FastAPI, Pydantic) — Job orchestration for scientific simulations. <a href="https://github.com/openbraininstitute/obi-one" target="_blank"><img src="https://img.shields.io/badge/GitHub-obi--one-181717?logo=github" style="display:inline;vertical-align:middle;height:16px;"></a>
- **Virtual Lab API** (Python, PostgreSQL) — Access control and workspace management API. <a href="https://github.com/openbraininstitute/virtual-lab-api" target="_blank"><img src="https://img.shields.io/badge/GitHub-virtual--lab--api-181717?logo=github" style="display:inline;vertical-align:middle;height:16px;"></a>

## Contributions

### [Dynamic UI Generation Framework](../python-to-ui-framework/)

Led four engineers to standardize a JSON Schema-to-UI pipeline adopted across the organization.

### [Open Brain Platform Education Engine](../education-engine/)

Built the university licensing and provisioning system, including concurrency-safe seat allocation, time-based access control, workspace cloning, and scheduled cleanup jobs.

### [AI UI Navigation Agent](../ui-navigation-agent/)

Built a full-stack frontend tool runtime where mounted React components register live UI actions and state tools, letting the AI assistant navigate the app, highlight controls, and edit active workflow forms directly in the browser.

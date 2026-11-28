---
title: "Dynamic UI Generation Framework"
description: "JSON Schema-driven UI framework for workflow configuration pages"
---

**Role:** Lead Engineer

**Project:** [Open Brain Platform](../open-brain-platform/)

**Stack:** Python, FastAPI, Pydantic, React, TypeScript, JSON Schema, CI/CD

---

## Problem

Workflow configuration pages were generated from JSON schemas served by FastAPI, but the original implementation was hard-coded to a single workflow. Adding new workflows required cross-team workarounds and caused frequent regressions.

## What I built

After agreeing on the redesign with the CTO, I led four engineers (two backend, two frontend) to build a shared schema-driven pipeline:

- Defined a JSON Schema spec mapping backend models to reusable React components, validation rules, and interaction behavior.
- Built the Python/Pydantic backend layer to generate and validate schemas consistently across workflows.
- Shipped the first end-to-end workflow as the reference implementation for the rest of the team.
- Added schema validation checks to CI to catch breaking changes before deployment.
- Set up a lightweight change process so engineers can extend the schema without breaking existing workflows.

## Results

The spec became the standard across engineering. Decoupling workflow parameters from UI code sped up new workflow development and cut schema regressions and hotfixes.

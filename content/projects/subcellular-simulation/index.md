---
title: "Subcellular Simulation Web App"
description: "Molecular network simulation web app"
---

Repository: <a href="https://github.com/BlueBrain/BlueNaaS-Subcellular" target="_blank"><img src="https://img.shields.io/badge/GitHub-BlueBrain/BlueNaaS--Subcellular-181717?logo=github" style="display:inline;vertical-align:middle;height:16px;"></a> — <small><em>no longer maintained</em></small>

{{< img src="images/subcellular-simulation.png" alt="Subcellular Simulation" >}}

**Role:** Main Architect & Maintainer

**Stack:** Vue.js, Python, PostgreSQL, Redis Queue

---

A web app for scientists to define mathematical models and run molecular network simulations.

## Architecture

Scientists define molecular models in Vue.js, and simulations run asynchronously in Python workers via Redis Queue. I replaced a custom task queue with Redis Queue to make concurrent, heavy jobs fault-tolerant.

Each simulation produces up to 10 million data points. I migrated storage from MongoDB to PostgreSQL for transactional integrity and native SQL aggregation. A PostgreSQL aggregation layer computes min, max, and average summaries at variable resolutions (100, 1,000, or 10,000 points). That keeps payloads and browser memory low so the Vue.js interface plots running simulations in real time.

---
title: "Elementary"
description: "Machine vision inspection platform"
---

{{< img src="images/elementary-robotics.png" alt="Elementary" >}}

**Role:** Primary Frontend Developer & Full-Stack Contributor

**Stack:** TypeScript, React, Django, PostgreSQL, Redis, WebSockets

---

## Overview

Web platform for launching, browsing, and reviewing machine-vision defect inspections on factory production lines. Organizations contain Products, Products contain Items, and each Inspection tracks a run of Items. Hardware cameras publish results to a Redis queue for storage and live display.

## Contributions

- Built the React/TypeScript frontend to render thousands of inspected items per hour.
- Co-developed the Redis queue integration and built a microservice that streams camera results from Redis to the frontend over WebSockets.
- Extended the PostgreSQL schema and built Django API endpoints to serve inspection data.
- Built the client data layer to combine historical PostgreSQL queries with live WebSocket streams.

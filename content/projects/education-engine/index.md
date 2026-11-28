# Open Brain Platform Education Engine

**Role:** Lead Architect & Full-Stack Engineer

**Project:** [Open Brain Platform](../open-brain-platform/)

**Stack:** Python, PostgreSQL, React, TypeScript, Redis

**Scope:** Architecture, backend, database design, frontend

---

## Context

On the Open Brain Platform, users work inside isolated virtual lab workspaces backed by Projects. Each Project is a security boundary holding datasets, Jupyter notebooks, workflows, and results, with two ACL roles: **Admin** (manages the project and members) and **Member** (collaborates inside it).

The commercial model assumes individual customers subscribe, create projects, invite collaborators, and buy compute credits. Universities needed a different model: an institution buys an **Education Plan** with a fixed seat count, faculty maintain a master **Template Project** with course materials, and each enrolled student gets an isolated clone of that template for the semester.

I designed and built the Education Engine to replace manual university onboarding with an automated system for seat licensing, workspace provisioning, course windows, credit limits, and semester cleanup.

## Seat allocation and provisioning

During registration, hundreds of students can enroll at once. Each enrollment allocates a seat from the Education Plan, creates the enrollment record, clones the faculty template (notebooks, workflows, datasets, and config) into an isolated student project, assigns permissions, and initializes compute credits.

I wrapped the enrollment flow in a single PostgreSQL transaction using pessimistic row locks (`SELECT ... FOR UPDATE`). Seat allocation is serialized on the plan rows while unrelated enrollments run concurrently. This prevents race conditions across seat counts, memberships, and provisioned workspaces.

If a student withdraws within a configurable grace period and has used fewer than 50 compute credits, the seat returns to the available pool. Otherwise, the seat stays consumed for the semester.

## Time-based access control

I extended the ACL model with a **Pending** role for students enrolled before a course starts, alongside **Admin** (faculty) and **Member** (active students). On authentication, the backend checks course start dates and promotes eligible **Pending** users to **Member** on the spot. This avoids scheduled bulk updates and enforces the academic calendar immediately.

## Scheduled semester cleanup

At semester end, background workers revoke project access, expire unused credits, and close enrollments. Because multiple Python instances run concurrently, workers coordinate via Redis distributed locks to prevent duplicate runs and are written to be idempotent so retries cannot corrupt state or credit balances.

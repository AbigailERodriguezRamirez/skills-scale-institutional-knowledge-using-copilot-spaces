# OctoAcme Project Management Docs

This folder contains OctoAcme's project management process documents. Use this README as a single entry point to discover our processes, understand our approach, and find links to detailed guidance for each phase of project delivery.

## OctoAcme Project Management Overview

OctoAcme follows a **customer-first, iterative delivery model** with clear ownership and data-informed decision-making. Our approach is built on five core phases:

### Lifecycle & Workflow

**Initiation** validates business need through a lightweight Project One-pager that captures the problem statement, objectives, success metrics, and stakeholder alignment. Once approved, **Planning** breaks work into shippable increments with prioritized backlogs, acceptance criteria, and a documented Definition of Done. **Execution** focuses on daily delivery through a project board with columns (Backlog, Ready, In Progress, In Review, QA, Done), supported by small pull requests (≤400 lines), automated CI/CD testing, and linting. This iterative approach prioritizes delivering testable value incrementally while maintaining code quality and security.

### Roles & Communication

OctoAcme defines clear ownership across four key personas: **Project Managers** coordinate schedules, risks, and communications; **Product Managers** define outcomes and prioritize based on data; **Developers** implement features and maintain quality; and **QA/Testing** validates acceptance criteria. Communication occurs through a structured cadence:
- Daily standups (15 min) — focus on progress and blockers
- Weekly delivery syncs — show progress, updates, and flagged risks
- Monthly stakeholder briefings — provide strategic updates
- Risk escalation paths flow from team-level triage to sponsor-level intervention for business-impacting issues

### Quality & Release Management

Quality is embedded throughout execution with mandatory unit tests for new logic, integration tests where applicable, and end-to-end smoke tests before release. Security scanning runs in CI, and manual QA validates feature acceptance. Before any release, the team ensures all acceptance criteria are met, CI/CD and security scans pass, and a rollback plan is documented. Deployments follow a staged approach: test in staging, deploy to production via automated pipeline, run post-deploy verifications, and announce to stakeholders. This disciplined approach, combined with retrospectives after each sprint or release, enables continuous improvement through blameless post-incident reviews and tracked action items.

---

## Process Documents

### Core Reference
- **[Project Management Overview](./octoacme-project-management-overview.md)** — High-level introduction to our approach, principles, roles, key artifacts, and lifecycle

### Lifecycle Phases
- **[Project Initiation Guide](./octoacme-project-initiation.md)** — Validate business need, align stakeholders, and approve projects for planning
- **[Project Planning](./octoacme-project-planning.md)** — Break work into shippable increments, estimate scope, and create release plans
- **[Execution & Tracking](./octoacme-execution-and-tracking.md)** — Manage day-to-day delivery, track progress toward milestones, and maintain quality
- **[Release & Deployment Guide](./octoacme-release-and-deployment.md)** — Standardize releases, reduce risk, and improve observability
- **[Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and convert them into actionable improvements

### Cross-functional Guidance
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** — Identify, assess, and monitor risks; manage stakeholder communication
- **[Roles & Personas](./octoacme-roles-and-personas.md)** — Detailed descriptions of typical roles, responsibilities, goals, and communication patterns

---

## How to Use These Docs

1. **New to OctoAcme?** Start with the [Project Management Overview](./octoacme-project-management-overview.md) for a quick orientation.
2. **Starting a project?** Follow the path: Initiation → Planning → Execution → Release → Retrospective, using the linked docs above.
3. **Need specific guidance?** Use the table of contents above to find the doc that matches your current phase or need.
4. **Contributing improvements?** Use the [Process Doc Update issue template](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) to propose changes.

---

## Key Artifacts & Checklists

Each process document includes practical templates and checklists:
- **Project One-pager** (Initiation) — Problem, goal, success metrics, stakeholders, timeline, risks, team
- **Backlog Item Template** (Planning) — Title, description, acceptance criteria, priority, estimate, owner
- **Risk Register** (Planning & Risk Management) — ID, description, impact, likelihood, owner, mitigation, status
- **Weekly Status Template** (Communication) — Progress, next steps, risks & blockers, decisions needed
- **Release Notes Template** (Release & Deployment) — Name, date, summary, notable changes, migration steps, known issues
- **Execution Checklist** (Execution & Tracking) — Branching conventions, CI configuration, demos, risk updates

---

## Questions or Feedback?

If you have questions about these processes or suggestions for improvements, please:
1. Check the relevant process doc first
2. Reach out to your Project Manager or Product Lead
3. Submit a process improvement request using the [Process Doc Update issue template](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)

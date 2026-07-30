# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Additional Personas and Interaction Patterns

The following additional personas help clarify accountability, handoffs, and cross-functional interactions that are common in program and project work.

### Program Coordinator
Role summary:
- Coordinates schedules, maintains central project artifacts, tracks non-technical dependencies, and ensures meetings and follow-ups occur.

Responsibilities:
- Maintain and update shared project artifacts (timeline, meeting notes, decisions).
- Coordinate recurring meetings, agendas, and follow-ups.
- Track non-technical dependencies and action items.
- Keep stakeholders informed of scheduling changes.

Interactions:
- Reports status and outstanding action items to the Project Manager.
- Works with the Delivery Lead to confirm delivery milestones and meeting cadence.

### Delivery Lead
Role summary:
- Owns day-to-day delivery execution, sprint coordination, and dependency tracking with engineering teams.

Responsibilities:
- Coordinate sprint planning and day-to-day execution with engineering teams.
- Track implementation dependencies and escalate blockers.
- Maintain the delivery plan and update the Project Manager on progress.
- Validate that implementation aligns with acceptance criteria and timelines.

Interactions:
- Coordinates closely with the Technical Lead to resolve implementation details.
- Updates Program Coordinator and Project Manager on delivery status and risks.

### Technical Lead
Role summary:
- Owns technical decisions, architecture alignment, and code-quality gates.

Responsibilities:
- Make or coordinate technical design choices and architecture decisions.
- Ensure coding standards, code review quality, and release readiness.
- Identify technical risk and propose mitigation plans.
- Participate in planning to provide effort and feasibility guidance.

Interactions:
- Collaborates with Delivery Lead and Developers to unblock technical issues.
- Reviews trade-offs with Product Manager / Project Owner for scope adjustments.

### Business SME (Subject Matter Expert)
Role summary:
- Provides domain expertise, validates requirements, and helps define acceptance criteria.

Responsibilities:
- Provide domain context and validate business rules.
- Assist with acceptance criteria definition and feature validation.
- Participate in planning and acceptance activities where domain knowledge is required.

Interactions:
- Works with Product Manager / Project Owner to prioritize feature behavior.
- Engages with Developers/QA for acceptance testing and clarifications.

### Compliance / Risk Liaison
Role summary:
- Ensures regulatory and compliance concerns are considered and coordinates risk mitigation.

Responsibilities:
- Review features and designs for compliance/regulatory impacts.
- Flag compliance-related risks and track mitigations.
- Coordinate with Risk Manager or relevant teams to approve controls.

Interactions:
- Consulted during design and planning phases for items with compliance impact.
- Notified ahead of releases that touch regulated areas.

### Stakeholder Representative
Role summary:
- Represents major stakeholder groups (e.g., legal, sales, customer success) during reviews and approvals.

Responsibilities:
- Capture stakeholder-specific requirements and concerns.
- Represent stakeholder readiness for milestones and releases.
- Approve or provide feedback during review gates.

Interactions:
- Engaged during planning and release approvals.
- Works with Product Manager and Project Manager to make trade-offs visible.

---

## Collaboration matrix (quick reference)

Activity | Responsible | Consulted | Informed | Approver
---|---:|:---:|:---:|:---:
Planning & scope | Product Manager, Project Manager | Technical Lead, Business SME | Program Coordinator, Stakeholder Rep | Product Manager
Delivery execution | Delivery Lead | Technical Lead, Developers | Program Coordinator, Stakeholder Rep | Project Manager
Release readiness | Delivery Lead, Technical Lead | Compliance Liaison, Business SME | Program Coordinator, Stakeholder Rep | Product Manager / Release Manager
Escalation & risk | Project Manager | Compliance Liaison, Technical Lead | Stakeholder Rep | Project Sponsor

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

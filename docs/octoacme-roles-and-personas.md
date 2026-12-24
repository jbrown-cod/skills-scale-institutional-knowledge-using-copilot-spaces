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

## QA/Test Leads

### Role Summary
QA/Test Leads own the test strategy and quality gates across the delivery lifecycle. They ensure that quality expectations are testable, risks are visible, and releases meet agreed entry and exit criteria.

### Responsibilities
- Define test scope, entry and exit criteria, and quality metrics
- Coordinate automated, exploratory, regression, and acceptance testing
- Track defects, test progress, and quality trends
- Advise teams on testability and release readiness
- Approve test readiness or escalate unresolved quality risks

### Goals
- Prevent defects from reaching production
- Provide fast, reliable feedback on release quality
- Make quality risks and decisions visible

### Typical Communication
- Test plans and quality-risk reports
- Defect triage with Developers
- Acceptance-criteria reviews with Product Managers
- Release-readiness updates with Project Managers

### Interactions with Existing Roles
- **Developers:** Collaborate on testability, reproduce defects, and verify fixes.
- **Product Managers:** Align test coverage and sign-off with acceptance criteria and risk tradeoffs.
- **Project Managers:** Report quality dependencies, test schedules, and unresolved blockers.

---

## Release/Delivery Managers

### Role Summary
Release/Delivery Managers own repeatable, low-risk delivery of approved releases. They coordinate deployment readiness, stakeholder approvals, and post-release verification.

### Responsibilities
- Plan deployment windows and coordinate release activities
- Maintain rollback and recovery plans
- Track release dependencies, approvals, and readiness
- Coordinate deployment verification and post-release checks
- Communicate release status and customer impact

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and recovery time
- Maintain a consistent, documented release process

### Typical Communication
- Release checklists and go/no-go reviews
- Deployment plans and rollback procedures
- Post-release verification summaries
- Release timelines and stakeholder updates

### Interactions with Existing Roles
- **Developers:** Coordinate build, deployment, and recovery readiness.
- **Product Managers:** Confirm release scope, timing, and customer impact.
- **Project Managers:** Align release schedules, dependencies, and communications.
- **QA/Test Leads:** Obtain quality sign-off and incorporate test evidence.

---

## Customer/Support Representatives

### Role Summary
Customer/Support Representatives represent customer needs and frontline product experience. They bring support insights into discovery and planning and help prepare customers for delivery.

### Responsibilities
- Surface customer pain points, recurring issues, and adoption signals
- Clarify customer-facing impact and support requirements
- Participate in discovery and acceptance reviews
- Coordinate support readiness, documentation, and enablement
- Share post-launch feedback and validate customer outcomes

### Goals
- Keep delivery connected to real customer needs
- Improve customer adoption and supportability
- Reduce avoidable support demand and escalation

### Typical Communication
- Customer feedback summaries and issue trends
- Support-readiness reviews
- Acceptance and launch-impact discussions
- Post-launch outcome and adoption reports

### Interactions with Existing Roles
- **Developers:** Provide reproduction details and validate issue resolution.
- **Product Managers:** Influence priorities and success measures using customer evidence.
- **Project Managers:** Coordinate communications, launch dependencies, and escalations.

---

## Security/Compliance Representatives

### Role Summary
Security/Compliance Representatives provide security, privacy, and regulatory guidance throughout delivery. They help teams identify requirements and make risk decisions before issues reach release.

### Responsibilities
- Identify applicable security, privacy, and regulatory requirements
- Review threat models and compliance risks
- Define required controls, evidence, and exception processes
- Advise on remediation and risk acceptance
- Support audits and required approvals

### Goals
- Reduce security, privacy, and compliance exposure
- Make risk decisions explicit and evidence-based
- Integrate required controls into delivery planning

### Typical Communication
- Risk and threat assessments
- Control and evidence requirements
- Remediation reviews and exception records
- Audit-readiness and approval updates

### Interactions with Existing Roles
- **Developers:** Advise on secure implementation and validate remediation.
- **QA/Test Leads:** Define and review validation evidence for security and compliance controls.
- **Product Managers:** Align requirements and tradeoffs with product priorities and customer impact.
- **Project Managers:** Escalate dependencies, approvals, and unresolved compliance risks.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define and validate the measurements used to evaluate project outcomes. They turn delivery and adoption activity into reliable, decision-ready evidence.

### Responsibilities
- Define success metrics and instrumentation requirements
- Review data quality and measurement completeness
- Analyze adoption, performance, and outcome trends
- Validate expected vs. observed results
- Recommend metric-informed decisions and follow-up actions

### Goals
- Make project outcomes measurable and comparable
- Improve the reliability of dashboards and reports
- Connect data to prioritization and continuous improvement

### Typical Communication
- Success-metric and instrumentation plans
- Data-quality reviews
- Outcome dashboards and experiment reports
- Retrospective and decision-readout summaries

### Interactions with Existing Roles
- **Developers:** Define events, instrumentation, and data availability requirements.
- **QA/Test Leads:** Validate measurement behavior and data quality.
- **Product Managers:** Establish goals, interpret outcomes, and inform prioritization.
- **Project Managers:** Coordinate reporting milestones and decision tracking.

---

## Cross-Role Collaboration

| Lifecycle activity | Accountable or primary roles | Key interactions |
|---|---|---|
| Discovery | Product Manager, Customer/Support Representative | Customers and support evidence inform problem statements, success measures, and scope with Product Managers. |
| Planning | Project Manager, Product Manager, Developers | QA/Test Leads, Security/Compliance Representatives, and Data/Analytics Leads identify test, control, and measurement requirements; Project Managers record dependencies and plans. |
| Delivery | Developers, QA/Test Lead | Developers implement and remediate issues; QA/Test Leads verify requirements and report quality risks. |
| Release | Release/Delivery Manager | Coordinates with QA/Test, Developers, Product, Security/Compliance, and Project Managers for readiness, approvals, rollback, and communications. |
| Outcomes and retrospectives | Product Manager, Data/Analytics Lead, Project Manager | Data informs outcomes and improvement actions; Customer/Support Representatives add post-launch feedback; Project Managers track follow-up actions. |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


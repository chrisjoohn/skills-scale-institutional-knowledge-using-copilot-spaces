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

## UX/UI Designers and Researchers

### Role Summary
UX/UI Designers and Researchers understand user needs and turn them into accessible, usable, and testable experience guidance.

### Responsibilities
- Plan and conduct user research and usability evaluation
- Define information architecture, workflows, wireframes, and visual patterns
- Document interaction and accessibility requirements
- Validate designs against user and business outcomes
- Provide design assets and review implementation quality

### Goals
- Improve usability, accessibility, and customer value
- Reduce rework caused by unclear or unvalidated experiences
- Ensure design decisions are supported by evidence

### Typical Communication
- Discovery and prioritization sessions with Product Managers
- Design reviews and implementation handoffs with Developers
- Acceptance and usability reviews with QA/Test Engineers

### Interactions with Existing Roles
- **Product Managers:** Aligns research findings and experience proposals with problem statements and outcome metrics. The Product Manager prioritizes the resulting work, while the designer/researcher owns the usability rationale and recommendations.
- **Developers:** Supplies testable design requirements and reviews implementation. Developers own technical feasibility and implementation details and raise constraints early.
- **Project Managers:** Communicates design dependencies, decision deadlines, and research milestones. The Project Manager incorporates these needs into the plan and escalates blocked approvals.

---

## QA/Test Engineers

### Role Summary
QA/Test Engineers define and execute the quality strategy needed to validate acceptance criteria and reduce delivery risk.

### Responsibilities
- Identify quality risks and define test scope and coverage
- Create and maintain automated and manual test suites where appropriate
- Validate acceptance criteria and report defects
- Participate in testability and release-readiness reviews
- Provide quality evidence and release recommendations

### Goals
- Detect defects early and improve confidence in releases
- Ensure acceptance criteria are complete, measurable, and testable
- Maintain repeatable quality signals across environments

### Typical Communication
- Backlog refinement and test-plan reviews
- Defect and readiness updates in delivery syncs
- Release verification results and quality reports

### Interactions with Existing Roles
- **Developers:** Reviews testability and acceptance criteria during planning, adds coverage as features evolve, and collaborates on reproducing and resolving defects.
- **Product Managers:** Provides quality evidence and risk information for product decisions. The Product Manager confirms that acceptance criteria reflect the desired outcome.
- **Project Managers:** Reports testing progress, dependencies, defects, and release-blocking risks. The Project Manager coordinates schedules and escalations without changing quality ownership.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads establish measurement plans, instrumentation requirements, and reporting that show whether project outcomes are achieved.

### Responsibilities
- Translate success metrics into measurable events and reports
- Define analytics instrumentation and data-quality expectations
- Build or guide dashboards and analysis plans
- Interpret results and recommend follow-up experiments or actions
- Identify privacy, consent, and reporting constraints

### Goals
- Produce trustworthy, decision-ready outcome data
- Ensure projects measure customer and business impact
- Improve learning cycles through timely analysis

### Typical Communication
- Metrics planning with Product Managers
- Instrumentation and event design with Developers
- Progress, findings, and measurement risks in project reviews

### Interactions with Existing Roles
- **Product Managers:** Partners on success metrics and prioritizes learning questions. The Product Manager owns outcome decisions; the analytics lead owns data validity and analysis quality.
- **Developers:** Defines instrumentation requirements and validates event implementation. Developers implement and test the technical components.
- **Project Managers:** Highlights measurement dependencies and blockers. The Project Manager ensures data work is scheduled and escalates unresolved access or cross-team constraints.

---

## Security and Privacy Leads

### Role Summary
Security and Privacy Leads advise teams on threats, privacy obligations, secure implementation, and compliance requirements.

### Responsibilities
- Conduct risk and threat assessments for relevant work
- Define security, privacy, and compliance requirements
- Review designs and controls for material risks
- Advise on security testing and incident readiness
- Track remediation and communicate accepted residual risk

### Goals
- Reduce preventable security and privacy incidents
- Embed control and compliance requirements early
- Give delivery teams clear, actionable guidance

### Typical Communication
- Design and threat-model reviews
- Security findings and remediation updates
- Risk escalations and incident coordination

### Interactions with Existing Roles
- **Developers:** Provides control requirements and reviews implementations. Developers own remediation work and technical design decisions unless an explicit policy or approval is required.
- **QA/Test Engineers:** Partners on security test coverage and validates remediation evidence.
- **Product and Project Managers:** Advises on trade-offs and communicates risk severity, impact, and deadlines. The Project Manager coordinates escalation and tracks remediation in the risk register.

---

## Operations and SRE Representatives

### Role Summary
Operations and SRE Representatives ensure services are observable, supportable, deployable, and ready to operate in production.

### Responsibilities
- Define monitoring, alerting, capacity, and service-level requirements
- Review deployment and rollback approaches
- Define operational runbooks and on-call handoff needs
- Participate in release readiness and incident response
- Identify operational risks and track remediation

### Goals
- Improve reliability and recovery time
- Ensure production ownership and support are clear
- Make deployments and incidents safer and more predictable

### Typical Communication
- Architecture and release-readiness reviews
- Operational risk updates in project syncs
- Deployment verification and incident coordination

### Interactions with Existing Roles
- **Developers:** Aligns on service requirements, observability, deployment automation, and production changes. Developers implement application and platform changes; operations/SRE provide operational guardrails and review readiness.
- **QA/Test Engineers:** Collaborates on smoke tests, resilience checks, and operational acceptance criteria.
- **Project Managers:** Tracks operational dependencies and release criteria, and coordinates readiness decisions and escalations.

---

## Business Sponsors and Domain Stakeholders

### Role Summary
Business Sponsors and Domain Stakeholders provide business context, align proposed outcomes with organizational priorities, and make or facilitate timely decisions and approvals.

### Responsibilities
- Clarify intended business outcomes and constraints
- Secure necessary resources and stakeholder alignment
- Approve scope, priority, or policy decisions within delegated authority
- Resolve cross-organizational conflicts and provide domain expertise
- Support adoption and organizational change

### Goals
- Ensure the project delivers meaningful business value
- Enable timely decisions and remove organizational blockers
- Maintain alignment between delivery and strategic priorities

### Typical Communication
- Initiation and milestone reviews
- Sponsor briefings and decision records
- Change, rollout, and adoption updates

### Interactions with Existing Roles
- **Product Managers:** Align on outcomes, customer or domain needs, and trade-offs. The Product Manager owns backlog prioritization and presents recommended decisions.
- **Project Managers:** Provides decisions and approvals needed to resolve scope or escalation issues. The Project Manager owns transparent status, risk reporting, and facilitation.
- **Developers and Delivery Specialists:** Supplies domain context and approves material scope or policy choices. Delivery teams remain responsible for implementation estimates and technical recommendations.

---

## Applying the Additional Personas

The personas above are candidates, not a requirement that every project include every role. Assign personas based on project scope and organizational context; one person may fill multiple roles when practical. Before assigning a role, confirm:

- Who owns the responsibilities and final decision in that role
- What inputs and outputs are required
- Where handoffs occur with Developers, Product Managers, Project Managers, and any other specialists
- How the role is represented in planning, status reporting, and escalation paths

Validate proposed role assignments with stakeholders and document combined or delegated responsibilities in the project charter or delivery plan.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. A person may hold more than one role on a small project; teams should assign clear ownership for each responsibility rather than assume every role requires a dedicated person.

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

## QA / Test Lead

### Role Summary
The QA / Test Lead coordinates the project's quality approach and ensures that validation is planned and reported throughout delivery.

### Responsibilities
- Define the test strategy with appropriate unit, integration, and end-to-end coverage
- Coordinate manual and automated testing against acceptance criteria
- Track defects, test progress, and quality risks
- Confirm test evidence is available for release readiness

### Goals
- Find important defects early and provide transparent quality signals
- Ensure delivered work meets agreed acceptance criteria

### Typical Communication
- Test plans and results shared with Developers and the Product Manager
- Quality risks and readiness updates shared with the Project Manager and Release Manager
- Defect triage with Developers and relevant stakeholders

### Interactions with Existing Roles
- Partners with the Product Manager to make acceptance criteria testable
- Works with Developers to improve testability and resolve defects
- Reports schedule or quality risks to the Project Manager and provides release evidence to the Release Manager

---

## UX / Design Lead

### Role Summary
The UX / Design Lead represents usability, accessibility, and user research in product and delivery decisions.

### Responsibilities
- Translate research and user needs into design guidance and usable flows
- Consider accessibility and consistency in proposed experiences
- Validate designs with users or stakeholders where appropriate
- Communicate design decisions and constraints to the delivery team

### Goals
- Deliver accessible, coherent experiences that solve user problems
- Reduce usability gaps between intended and shipped functionality

### Typical Communication
- Design reviews and prototypes with the Product Manager and Developers
- Research findings and user feedback shared with stakeholders
- Usability concerns raised during planning and acceptance review

### Interactions with Existing Roles
- Works with the Product Manager to connect user needs to outcomes and backlog priorities
- Collaborates with Developers on feasible implementation and design trade-offs
- Shares validation findings with the Project Manager and stakeholders so risks and decisions are visible

---

## Technical Lead / Architecture Owner

### Role Summary
The Technical Lead provides technical direction and coordinates architectural decisions, integration points, and implementation trade-offs.

### Responsibilities
- Guide technical design and maintainability decisions
- Identify architectural dependencies, constraints, and technical risks
- Support estimation and sequencing of complex work
- Encourage appropriate engineering standards and knowledge sharing

### Goals
- Keep implementation reliable, maintainable, and aligned with product needs
- Surface technical risks and dependencies early

### Typical Communication
- Design discussions and technical documentation with Developers
- Estimates, dependencies, and risk updates with the Project Manager
- Technical options and trade-offs with the Product Manager

### Interactions with Existing Roles
- Supports Developers with design decisions and review, without replacing their implementation ownership
- Advises the Product Manager on technical implications of scope choices
- Coordinates with the Project Manager on dependencies, sequencing, and technical risks

---

## Security Lead

### Role Summary
The Security Lead helps the team identify and manage security risks and integrate security requirements into delivery.

### Responsibilities
- Identify relevant security requirements and threat scenarios
- Coordinate security review and remediation of findings
- Confirm security checks and risk decisions are visible before release
- Support security incident escalation through the applicable runbook

### Goals
- Reduce security exposure and avoid late discovery of security blockers
- Make security ownership, findings, and mitigations clear

### Typical Communication
- Security requirements and review findings with Developers and the Technical Lead
- Risk and mitigation updates with the Project Manager
- Security readiness concerns with the Release Manager and relevant stakeholders

### Interactions with Existing Roles
- Partners with Developers and the Technical Lead to address security in design and implementation
- Coordinates with the QA / Test Lead where security validation is part of the test plan
- Reports material risks to the Project Manager and Release Manager; incident escalation follows the security incident runbook

---

## Release Manager

### Role Summary
The Release Manager coordinates release readiness, deployment activities, and communication for a project release.

### Responsibilities
- Confirm release requirements, approvals, and readiness evidence are gathered
- Coordinate deployment timing and handoffs with the delivery and operations teams
- Ensure rollback or mitigation plans and smoke tests are prepared
- Communicate release status and coordinate post-deployment verification

### Goals
- Make releases predictable, observable, and recoverable
- Ensure stakeholders understand release status and any known issues

### Typical Communication
- Readiness reviews with the Project Manager, QA / Test Lead, Developers, and Operations / Support Lead
- Deployment and verification updates with stakeholders
- Release notes and announcements coordinated with the Product Manager

### Interactions with Existing Roles
- Coordinates with the Project Manager on timelines, blockers, and go/no-go decision ownership
- Collects acceptance and quality status from the Product Manager and QA / Test Lead
- Works with Developers and Operations / Support Lead on deployment, monitoring, and rollback; escalates unresolved readiness risks to the designated decision-maker

---

## Operations / Support Lead

### Role Summary
The Operations / Support Lead represents operational readiness and the needs of teams that monitor, operate, and support the delivered service.

### Responsibilities
- Identify monitoring, alerting, support, and operational documentation needs
- Review operational readiness and incident response arrangements before release
- Share production feedback, recurring issues, and support trends with the team
- Coordinate operational handoffs and post-release monitoring

### Goals
- Keep services supportable and observable after delivery
- Reduce avoidable customer impact and improve feedback loops

### Typical Communication
- Readiness and monitoring discussions with Developers and the Release Manager
- Support trends and customer-impact updates with the Product Manager
- Operational risks and dependencies with the Project Manager

### Interactions with Existing Roles
- Partners with Developers on observability, runbooks, and supportability
- Confirms operational readiness and post-deploy checks with the Release Manager
- Shares incidents and customer feedback with the Product Manager and raises delivery risks with the Project Manager

---

## Risk / Compliance Owner

### Role Summary
The Risk / Compliance Owner coordinates project-specific compliance obligations and tracks related risks, evidence, and approvals.

### Responsibilities
- Identify applicable compliance requirements and required evidence
- Track risk owners, mitigations, exceptions, and approval status
- Raise gaps or overdue actions through agreed escalation paths
- Coordinate with subject-matter experts when specialist review is required

### Goals
- Make compliance obligations and residual risks visible throughout delivery
- Avoid missed controls or approvals at release time

### Typical Communication
- Risk register updates and escalations with the Project Manager
- Control evidence and security-related requirements with the Security Lead
- Decisions, exceptions, and obligations with relevant stakeholders

### Interactions with Existing Roles
- Works with the Project Manager to maintain risk ownership, mitigations, and escalation
- Coordinates with the Security Lead on security controls and evidence
- Advises the Product Manager and stakeholders on relevant obligations and decision points; specialist legal or compliance advice should be obtained when needed

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead helps define how project outcomes will be measured and ensures required instrumentation and reporting are available.

### Responsibilities
- Translate success metrics into measurable events, definitions, and reporting needs
- Identify instrumentation and data-quality requirements
- Validate dashboards or analysis used to assess outcomes
- Communicate measurement limitations and findings

### Goals
- Provide reliable evidence of whether delivered work achieves intended outcomes
- Enable informed iteration after release

### Typical Communication
- Metric definitions and outcome reviews with the Product Manager
- Instrumentation requirements with Developers and the Technical Lead
- Progress and measurement risks with the Project Manager

### Interactions with Existing Roles
- Aligns metrics with the Product Manager's success criteria
- Works with Developers and the Technical Lead to implement and validate instrumentation
- Shares measurement status and results with the Project Manager and stakeholders

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

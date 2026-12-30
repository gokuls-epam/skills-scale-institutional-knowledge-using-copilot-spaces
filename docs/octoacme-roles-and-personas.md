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

## QA Leads / Test Managers

### Role Summary
QA Leads define the test strategy and quality gates that demonstrate whether a product increment meets acceptance criteria and is ready for release.

### Responsibilities
- Define test scope, methods, environments, and quality risks
- Coordinate unit, integration, end-to-end, and manual acceptance testing
- Maintain acceptance evidence and track defects or unresolved quality risks
- Contribute to release readiness decisions and rollback checks

### Goals
- Provide reliable evidence that features meet agreed acceptance criteria
- Find and communicate quality risks early
- Improve test coverage and release confidence

### Typical Communication
- Test plans and acceptance-status updates
- Defect triage and quality-risk reviews
- Release go/no-go and quality-gate reporting

### Interactions with Existing Roles
- With Developers: review testability, reproduce defects, and coordinate fixes and verification.
- With Product Managers: clarify acceptance criteria and communicate quality tradeoffs.
- With Project Managers: report quality gates, dependencies, and schedule impacts.

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent customer needs in the design process by creating usable experiences and validating assumptions with evidence.

### Responsibilities
- Translate customer problems into flows, prototypes, and usability requirements
- Conduct or synthesize user research and accessibility reviews
- Maintain design patterns and validate that implementation matches intended behavior
- Help identify usability risks and opportunities

### Goals
- Improve usability, accessibility, and customer confidence
- Ground product decisions in user evidence
- Reduce rework caused by unclear or unvalidated experiences

### Typical Communication
- Research findings and usability reports
- Design reviews and annotated prototypes
- User-feedback summaries and design acceptance criteria

### Interactions with Existing Roles
- With Product Managers: shape problem framing, success measures, and backlog priorities based on user evidence.
- With Developers: review feasibility, clarify interaction details, and verify implemented experiences.
- With QA Leads: align design and accessibility expectations with acceptance tests.

---

## DevOps / Platform Engineers

### Role Summary
DevOps and Platform Engineers provide the delivery infrastructure, automation, environments, and operational capabilities needed to build and run software reliably.

### Responsibilities
- Operate CI/CD pipelines, environments, and deployment automation
- Define infrastructure and observability requirements
- Support capacity, reliability, and operational readiness
- Improve developer workflows and incident recovery capabilities

### Goals
- Make delivery repeatable, automated, and observable
- Reduce deployment risk and recovery time
- Provide stable environments for development and testing

### Typical Communication
- Pipeline and environment status
- Deployment plans and operational runbooks
- Reliability, capacity, and infrastructure-risk updates

### Interactions with Existing Roles
- With Developers: support build, deployment, observability, and production-readiness requirements.
- With QA Leads: provide reliable test environments and support smoke testing.
- With Project Managers: identify infrastructure dependencies, delivery constraints, and readiness milestones.

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads ensure that project decisions account for security, privacy, and applicable regulatory obligations.

### Responsibilities
- Define security and compliance requirements for a project
- Assess threats, controls, evidence needs, and residual risk
- Advise on secure design, implementation, and remediation
- Support security reviews and release-control decisions

### Goals
- Reduce security and compliance risk
- Make requirements and exceptions explicit
- Improve evidence and accountability for release decisions

### Typical Communication
- Threat and risk assessments
- Control and remediation status
- Security review findings and exception requests

### Interactions with Existing Roles
- With Developers: review designs, confirm mitigations, and guide remediation.
- With QA Leads: define and validate relevant security and compliance tests.
- With Project Managers: track gates, dependencies, unresolved risks, and required escalations.

---

## Business Stakeholders / Sponsors

### Role Summary
Business Stakeholders and Sponsors provide organizational authority, strategic direction, funding or priority support, and resolution for escalated project decisions.

### Responsibilities
- Define business priorities and constraints
- Approve major scope, funding, timing, or risk decisions
- Remove organizational barriers and resolve cross-functional conflicts
- Support adoption and realization of the intended outcomes

### Goals
- Ensure the project remains aligned with strategic and customer needs
- Enable timely decisions that protect business value
- Support measurable outcomes and accountable adoption

### Typical Communication
- Milestone and executive status updates
- Decision forums and stakeholder reviews
- Escalation summaries and approved actions

### Interactions with Existing Roles
- With Product Managers: align roadmap priorities, value measures, and scope tradeoffs.
- With Project Managers: review status, risks, milestones, dependencies, and decisions requiring sponsorship.
- With Delivery Teams: clarify business constraints while leaving implementation decisions to those closest to the work.

---

## Support / Customer Operations Leads

### Role Summary
Support and Customer Operations Leads represent customer-facing teams and operational readiness, ensuring that releases can be supported and that production feedback reaches delivery teams.

### Responsibilities
- Identify training, documentation, and support requirements
- Prepare support processes and escalation paths for releases
- Triage customer impact and summarize production feedback
- Communicate known issues and operational constraints

### Goals
- Improve customer readiness and issue resolution
- Reduce support gaps and customer disruption
- Return actionable operational insight to the backlog

### Typical Communication
- Release readiness and support-readiness updates
- Known-issue and incident summaries
- Customer-feedback reports and backlog recommendations

### Interactions with Existing Roles
- With Product Managers: communicate customer impact and recommend priority changes.
- With Developers: provide reproduction details and collaborate on defects and fixes.
- With Project Managers: report readiness dependencies and coordinate release communications.

---

## Using Additional Personas

Smaller teams may assign multiple personas to the same person or distribute a persona's responsibilities across several team members. The project should name accountable owners, document shared responsibilities, and preserve the interaction patterns above so unclear handoffs do not become gaps.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


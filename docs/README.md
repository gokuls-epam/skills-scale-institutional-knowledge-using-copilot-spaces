# OctoAcme Project Management Docs

OctoAcme manages projects through a clear lifecycle: initiation, planning, execution, release, and retrospective. Initiation validates the problem, success metrics, stakeholders, timeline, risks, and resources in a project one-pager. Approved initiatives move into planning, where teams prioritize and estimate backlog items, document acceptance criteria and a Definition of Done, identify dependencies and risks, and create a milestone-based release plan.

Delivery follows an iterative workflow using a project board from Backlog through Ready, In Progress, In Review, QA, and Done. Work moves through small pull requests linked to issues and acceptance criteria, with CI tests and linting and team-defined approval requirements before merging. Regular daily standups, weekly delivery and PM-PdM syncs, milestone demos, and stakeholder updates maintain delivery visibility, while risks are escalated from team triage through the PM, Product Lead, and Sponsor when needed.

The core personas are the Project Manager, Product Manager, Developers, QA/Testing, and stakeholders. The Project Manager owns schedules, risks, coordination, and status communication; the Product Manager defines outcomes, prioritizes work, and measures success; developers implement and test the solution; QA validates feature acceptance; and stakeholders provide input and approvals.

Quality assurance is integrated into development and release. Unit, integration, end-to-end smoke, security, and automated CI checks complement manual QA when needed. Releases require passing checks, completed acceptance criteria, release notes, rollback plans, and smoke testing across staging and production. Post-deployment verification and stakeholder announcements follow each release, while failures trigger incident response and rollback procedures. Retrospectives turn lessons from sprints, releases, and incidents into owned, dated actions that are tracked for measurable impact.

## Process Documentation

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risks and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)

## How to Use These Docs

Start with the overview, then use the stage-specific guides when initiating, planning, delivering, releasing, or improving a project. Keep project artifacts, decisions, risks, and status updates in the project repository so all team members have one shared source of truth.

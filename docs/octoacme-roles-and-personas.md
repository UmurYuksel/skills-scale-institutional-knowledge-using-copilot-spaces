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

## Technical/Delivery Leads

### Role Summary
Technical/Delivery Leads own technical direction, architecture decisions, and cross-team implementation coordination. They turn product and project requirements into an achievable delivery approach.

### Responsibilities
- Guide architecture and technical design decisions
- Coordinate implementation across Developers and dependent teams
- Assess technical feasibility, effort, and delivery tradeoffs
- Identify and mitigate technical risks and integration dependencies
- Establish engineering practices and support delivery quality

### Goals
- Deliver a maintainable, scalable solution
- Reduce technical blockers and integration risk
- Keep implementation aligned with product goals and delivery commitments

### Typical Communication
- Technical design reviews and implementation planning
- Dependency and risk updates with the Project Manager
- Scope and feasibility discussions with the Product Manager
- Design reviews and delivery guidance with Developers

---

## QA Leads / Test Engineers

### Role Summary
QA Leads and Test Engineers define and execute the quality strategy. They ensure acceptance criteria are testable and that validation covers the agreed risks before release.

### Responsibilities
- Define test strategy, coverage, and automation approach
- Review acceptance criteria for testability
- Coordinate unit, integration, end-to-end, and release smoke testing
- Track defects, quality risks, and release readiness
- Improve testing practices and reusable test assets

### Goals
- Prevent defects and detect regressions early
- Provide clear evidence of product readiness
- Keep quality work aligned with delivery pace

### Typical Communication
- Test planning and defect triage with Developers
- Acceptance and quality discussions with the Product Manager
- Release-readiness updates and risks with the Project Manager
- Smoke-test and usability validation with the Release/Operations Lead and UX/Design Lead

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent customer needs and translate product outcomes into clear, usable experiences. They validate design decisions and coordinate with delivery teams on feasibility.

### Responsibilities
- Translate customer and product needs into flows, prototypes, and specifications
- Facilitate or synthesize user research and usability feedback
- Maintain consistent interaction and visual design patterns
- Identify usability risks and validate designs with users
- Clarify design acceptance criteria with delivery and QA teams

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or unvalidated designs
- Deliver experiences that support measurable product outcomes

### Typical Communication
- Problem framing and success-measure alignment with the Product Manager
- Design reviews and implementation constraints with Developers and Technical Leads
- Usability acceptance criteria with QA/Test Engineers
- Tradeoff and schedule updates with the Project Manager

---

## Release/DevOps or Operations Leads

### Role Summary
Release/DevOps or Operations Leads own deployment readiness and operational support. They connect software delivery with stable, observable production operations.

### Responsibilities
- Plan deployment and rollback procedures
- Coordinate release environments and automation
- Define monitoring, alerting, and operational readiness checks
- Support incident response and production verification
- Communicate release status and operational risks

### Goals
- Make releases repeatable and low-risk
- Detect and recover from production issues quickly
- Maintain visibility into system health and deployment outcomes

### Typical Communication
- Release windows and stakeholder announcements with the Project Manager
- Deployment requirements and observability with Developers and Technical Leads
- Pre-release smoke testing with QA/Test Engineers
- Customer-impact and support readiness with Support Leads
- Production incidents and follow-up with Security/Compliance Leads when relevant

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads define applicable security and compliance requirements and advise teams on risk. They help delivery teams build controls into the plan rather than addressing them only at release.

### Responsibilities
- Define security and compliance requirements and review criteria
- Assess threats, controls, and residual risk
- Coordinate security reviews and required approvals
- Support incident handling and control remediation
- Communicate compliance constraints and exceptions

### Goals
- Prevent security and compliance gaps
- Make residual risk visible and actionable
- Keep required controls compatible with delivery goals

### Typical Communication
- Security design and implementation controls with Technical Leads and Developers
- Verification expectations and evidence with QA/Test Engineers
- Risk, gates, and escalation updates with the Project Manager
- Compliance decisions and tradeoffs with the Product Manager and stakeholders
- Incident coordination with Release/Operations Leads

---

## Support Leads

### Role Summary
Support Leads prepare customer-facing teams for new or changed services and bring customer feedback into delivery. They help ensure known issues and production impact are understood.

### Responsibilities
- Prepare support documentation, workflows, and training
- Triage customer-impact reports and recurring issues
- Coordinate known-issue and incident communications
- Provide customer feedback and usage patterns to product and delivery teams
- Support release readiness and post-release follow-up

### Goals
- Reduce customer friction during releases
- Improve incident and issue response
- Connect product decisions to real customer needs

### Typical Communication
- Customer insights and prioritization with the Product Manager
- Support readiness and rollout plans with Release/Operations Leads
- Known issues, fixes, and workarounds with Developers and Technical Leads
- Operational readiness and release timing with the Project Manager
- Usability feedback and documentation gaps with UX/Design Leads

---

## Shared Responsibility and Interaction

The following matrix summarizes key handoffs and shared accountability:

| Area | Primary owner | Key collaborators | Escalation or decision point |
|---|---|---|---|
| Technical direction | Technical/Delivery Lead | Product Manager, Developers, Project Manager | Architecture, feasibility, and cross-team integration risks |
| Quality and acceptance | QA Lead / Test Engineer | Product Manager, Developers, UX/Design Lead | Acceptance gaps, defect severity, and release-readiness risks |
| Customer experience | UX/Design Lead | Product Manager, Developers, QA Lead | Usability findings, design tradeoffs, and acceptance criteria |
| Deployment and operations | Release/DevOps or Operations Lead | Developers, QA Lead, Project Manager, Support Lead | Release window, rollback decision, and operational readiness |
| Security and compliance | Security/Compliance Lead | Technical Lead, Developers, QA Lead, stakeholders | Control exceptions, residual risk, and compliance approval |
| Customer support | Support Lead | Product Manager, Operations Lead, Developers | Customer-impact severity, support readiness, and known issues |
| Delivery coordination | Project Manager | Product Manager, all Leads | Schedule, dependencies, risks, and cross-team escalations |

Clear ownership does not remove shared accountability: Product Managers define outcomes, Project Managers coordinate delivery and risks, and delivery teams retain responsibility for implementing, validating, and operating the solution.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


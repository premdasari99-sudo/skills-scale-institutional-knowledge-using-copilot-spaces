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

## UX/Design Leads

### Role Summary
UX/Design Leads ensure that solutions are usable, accessible, and grounded in user needs.

### Responsibilities
- Plan and conduct user research and translate findings into design direction
- Create and maintain interaction designs, prototypes, and accessibility guidance
- Validate designs with users and incorporate feedback

### Interactions with Existing Roles
- Partner with Product Managers to frame user problems, shape requirements, and connect design decisions to success metrics
- Collaborate with Developers and Technical Leads to implement designs accessibly and within technical constraints
- Work with QA Leads to include usability and accessibility expectations in acceptance and test plans
- Share research and design decisions with Project Managers and Stakeholders to support planning and alignment

### Goals
- Deliver intuitive, accessible experiences that meet user needs
- Reduce design rework through early validation and collaboration

### Typical Communication
- Research findings, design specifications, and prototypes
- Design reviews with Product Managers and delivery teams

---

## Technical Leads / Engineering Leads

### Role Summary
Technical Leads guide engineering decisions and help ensure that solutions are feasible, maintainable, and aligned with technical standards.

### Responsibilities
- Guide architecture, technical design, and engineering standards
- Assess technical feasibility, effort, dependencies, and implementation risks
- Support Developers with design reviews and technical problem-solving
- Identify technical debt and recommend mitigation or sequencing

### Interactions with Existing Roles
- Advise Product Managers on technical trade-offs and options for delivering product outcomes
- Work with Developers and QA Leads on implementation standards, testability, and defect prevention
- Provide Project Managers with estimates, dependencies, and technical risk updates
- Consult Stakeholders when technical decisions affect scope, delivery, or system constraints

### Goals
- Enable reliable, maintainable solutions
- Surface technical risks and dependencies early

### Typical Communication
- Technical designs, architecture decisions, and engineering estimates
- Design reviews and technical risk updates

---

## QA Leads

### Role Summary
QA Leads coordinate the test strategy and quality practices used to verify that deliverables meet acceptance criteria and are ready for release.

### Responsibilities
- Define test scope, approach, and quality gates
- Coordinate functional, integration, and end-to-end testing as appropriate
- Track defects and communicate quality risks and release readiness
- Promote testability and defect prevention throughout delivery

### Interactions with Existing Roles
- Align with Product Managers on acceptance criteria and expected behavior
- Collaborate with Developers and Technical Leads on testability, automation, and defect resolution
- Coordinate with Project Managers on test timelines, blockers, and quality risks
- Share validation results with Stakeholders and Release Coordinators to inform acceptance and release decisions

### Goals
- Identify important issues early and provide clear evidence of quality
- Ensure release decisions account for known defects and residual risk

### Typical Communication
- Test plans, defect reports, and quality status
- Release-readiness recommendations

---

## Release Coordinators

### Role Summary
Release Coordinators organize release readiness and deployment activities so changes can be delivered and verified with managed risk.

### Responsibilities
- Maintain the release plan, schedule, and readiness checklist
- Coordinate deployment steps, post-deployment verification, and rollback preparedness
- Ensure release notes and stakeholder communications are prepared
- Track release issues and coordinate follow-up actions

### Interactions with Existing Roles
- Coordinate with Project Managers on milestones, dependencies, and release communications
- Confirm with QA Leads that planned validation is complete and quality risks are visible
- Work with Developers and Technical Leads on deployment steps, monitoring, and rollback plans
- Coordinate with Support/Operations Representatives on operational readiness and known issues
- Inform Product Managers and Stakeholders about release scope, timing, and outcomes

### Goals
- Make releases predictable, observable, and recoverable
- Ensure affected teams know what is changing and how to respond

### Typical Communication
- Release plans, readiness checklists, and deployment updates
- Release notes and post-release verification results

---

## Security Leads

### Role Summary
Security Leads help teams identify and address security requirements and risks throughout delivery.

### Responsibilities
- Identify applicable security requirements and review security risks
- Advise on threat modeling, secure design, and security controls
- Coordinate security findings, remediation priorities, and validation
- Escalate material security risks through the appropriate incident or governance process

### Interactions with Existing Roles
- Work with Product Managers to incorporate security requirements into scope and acceptance criteria
- Partner with Technical Leads and Developers on secure designs and remediation
- Coordinate with QA Leads on security testing and verification
- Advise Project Managers on security dependencies, risks, and escalation timing
- Engage Stakeholders and Release Coordinators when security findings affect release decisions

### Goals
- Reduce security risk without leaving ownership of remediation unclear
- Make security considerations visible early enough to inform planning

### Typical Communication
- Security requirements, review findings, and remediation guidance
- Risk and escalation updates through approved channels

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads help teams define how outcomes will be measured and ensure that product instrumentation supports reliable evaluation.

### Responsibilities
- Define measurement plans, metric definitions, and instrumentation needs
- Assess data quality and ensure metrics can be interpreted appropriately
- Analyze outcomes after delivery and communicate evidence and limitations
- Identify privacy or governance considerations for data collection and use

### Interactions with Existing Roles
- Partner with Product Managers to connect success metrics to product questions and decisions
- Work with Developers and Technical Leads to implement instrumentation and data pipelines
- Coordinate with QA Leads to validate event tracking and data quality
- Share measurement dependencies with Project Managers and findings with Stakeholders

### Goals
- Provide trustworthy evidence of whether project outcomes were achieved
- Enable teams to make informed product decisions after release

### Typical Communication
- Metric definitions, instrumentation requirements, and analysis summaries
- Dashboards and outcome reviews with product and delivery teams

---

## Support/Operations Representatives

### Role Summary
Support/Operations Representatives ensure that delivery plans account for production operations, customer support, and service readiness.

### Responsibilities
- Identify operational requirements, support impacts, and service risks
- Review monitoring, alerting, runbooks, and incident-response readiness
- Prepare support teams with release information and known issues
- Surface customer-impacting trends and operational feedback

### Interactions with Existing Roles
- Work with Product Managers to communicate customer impact, known issues, and support needs
- Collaborate with Developers and Technical Leads on observability, runbooks, and operational fixes
- Coordinate with Release Coordinators and QA Leads on rollout readiness and post-release checks
- Share operational risks and support readiness with Project Managers and Stakeholders

### Goals
- Make changes supportable and production issues easier to detect and resolve
- Ensure support teams can respond effectively to customer questions and incidents

### Typical Communication
- Operational readiness reviews, runbooks, and support briefings
- Incident trends and post-release feedback

---

## Executive Sponsors / Decision Owners

### Role Summary
Executive Sponsors provide strategic direction and make or secure high-level decisions needed to keep an initiative aligned and adequately supported.

### Responsibilities
- Confirm strategic intent and provide organizational sponsorship
- Resolve priority or resource conflicts that exceed the delivery team's authority
- Make or obtain major scope, investment, and risk-acceptance decisions
- Ensure accountable leaders are available for significant escalations

### Interactions with Existing Roles
- Align with Product Managers on intended outcomes, priority, and major scope decisions
- Receive escalations and decision requests from Project Managers and provide timely direction
- Engage Stakeholders and dependent teams to resolve organizational trade-offs
- Rely on Developers, Technical Leads, QA Leads, and Security Leads for evidence about delivery feasibility and risk

### Goals
- Keep projects aligned with organizational priorities and clear decision ownership
- Resolve escalations promptly while enabling delivery teams to manage day-to-day decisions

### Typical Communication
- Sponsor updates, decision records, and major-risk escalations
- Milestone reviews and investment or scope approvals

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


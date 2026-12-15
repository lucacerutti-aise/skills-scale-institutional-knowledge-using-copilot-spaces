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

## QA / Test Lead

### Role Summary
QA / Test Leads own the test strategy and quality sign-off for project deliverables. They coordinate acceptance validation and ensure defects are understood and resolved.

### Responsibilities
- Define test strategy, coverage, and test environments
- Coordinate acceptance validation and quality sign-off
- Track defects and verify that fixes meet exit criteria
- Support test automation and testability decisions

### Goals
- Deliver predictable quality and release readiness
- Surface quality risks early
- Keep acceptance criteria measurable and verifiable

### Typical Communication
- Partners with Developers on testability and defect resolution
- Works with Product Managers to clarify acceptance criteria
- Updates Project Managers on quality risks, defects, and release readiness
- Coordinates test coverage and environment needs with DevOps / Platform Engineers

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters and Delivery Facilitators enable effective team flow by facilitating ceremonies, removing impediments, and coaching delivery practices.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Remove or escalate team-level impediments
- Coach teams on sustainable delivery practices and continuous improvement
- Help teams visualize work, capacity, and flow

### Goals
- Improve predictability and team flow
- Reduce avoidable delivery interruptions
- Build consistent, inspect-and-adapt practices

### Typical Communication
- Works with Developers on blockers, capacity, and delivery practices
- Partners with Project Managers on dependencies and delivery reporting
- Works with Product Managers to support backlog readiness and refinement

---

## DevOps / Platform Engineer

### Role Summary
DevOps and Platform Engineers provide reliable CI/CD, environments, infrastructure, and observability for project delivery.

### Responsibilities
- Operate CI/CD pipelines and deployment automation
- Provision and maintain test and delivery environments
- Improve infrastructure reliability and observability
- Support rollback, recovery, and operational readiness

### Goals
- Reduce deployment effort and release risk
- Improve system reliability and recovery time
- Provide consistent environments and actionable telemetry

### Typical Communication
- Collaborates with Developers on delivery automation and monitoring
- Works with QA / Test Leads on test environments
- Aligns with Project Managers on release schedules and technical dependencies
- Coordinates release plans and operational checks with Release Managers

---

## Security Lead / Security Reviewer

### Role Summary
Security Leads define security requirements and risk reviews for project work. They help teams identify, prioritize, and remediate vulnerabilities.

### Responsibilities
- Define applicable security requirements and threat models
- Review designs and releases for security risk
- Coordinate vulnerability remediation and security sign-off
- Support incident response and escalation for critical findings

### Goals
- Reduce project and operational security risk
- Make security requirements clear and testable
- Resolve critical findings promptly

### Typical Communication
- Reviews implementation and test coverage with Developers and QA
- Advises Project Managers on security risks, mitigations, and deadlines
- Escalates critical findings through the established security incident path
- Coordinates remediation evidence with DevOps / Platform Engineers

---

## Release Manager

### Role Summary
Release Managers coordinate the people and checks required to deliver a release safely and communicate its outcome.

### Responsibilities
- Coordinate release windows and readiness checks
- Track required approvals and rollback planning
- Plan stakeholder and support communications
- Verify post-release health and communicate release status

### Goals
- Make releases repeatable and low-risk
- Ensure all readiness owners complete their checks
- Provide clear operational and stakeholder communication

### Typical Communication
- Aligns release readiness with QA / Test Leads, Developers, and DevOps / Platform Engineers
- Coordinates scope and timing with Product Managers
- Partners with Project Managers on schedules, dependencies, approvals, and stakeholder updates
- Confirms support readiness with Support / Operations Representatives

---

## Stakeholder / Sponsor

### Role Summary
Stakeholders and Sponsors provide business context, organizational authority, funding, and support for high-impact decisions.

### Responsibilities
- Confirm priorities, outcomes, funding, and constraints
- Make or sponsor decisions that require organizational authority
- Remove or escalate cross-organizational dependencies
- Provide business context and validate major trade-offs

### Goals
- Maintain alignment on outcomes and organizational priority
- Resolve material decisions and blockers promptly
- Ensure project value supports broader business goals

### Typical Communication
- Receives plans and status updates from Project Managers
- Aligns outcomes and trade-offs with Product Managers
- Provides escalation support to delivery teams and Product Managers

---

## Customer / User Representative

### Role Summary
Customer and User Representatives bring real user needs and perspectives into discovery, delivery, and acceptance.

### Responsibilities
- Represent target customer and user needs
- Review concepts, prototypes, and usability feedback
- Provide feedback that validates outcomes and acceptance
- Share real usage context, constraints, and priorities

### Goals
- Keep delivered solutions useful and usable
- Improve decisions through direct user evidence
- Ensure acceptance reflects real customer needs

### Typical Communication
- Works with Product Managers on discovery and prioritization
- Provides requirements and feedback to Developers and QA / Test Leads
- Coordinates research or feedback timelines with Project Managers

---

## Support / Operations Representative

### Role Summary
Support and Operations Representatives represent operational readiness and the needs of users after a release reaches production.

### Responsibilities
- Prepare operational runbooks, support plans, and known-issue guidance
- Triage production impact and customer-reported issues
- Provide operational feedback and usage trends
- Confirm support coverage and escalation readiness

### Goals
- Keep post-release impact visible and manageable
- Improve operational readiness and supportability
- Feed production learning back into delivery and improvement

### Typical Communication
- Works with Developers and QA / Test Leads on known issues and support evidence
- Coordinates monitoring and rollback readiness with DevOps / Platform Engineers
- Aligns launch readiness and stakeholder communications with Project Managers
- Confirms release communications and support coverage with Release Managers

---

## Responsibility and Interaction Matrix

| Area | Primary owner | Key collaborators | Decision / escalation point |
| --- | --- | --- | --- |
| Product scope and outcomes | Product Manager | Customer / User Representative, Stakeholder / Sponsor | Product Manager prioritizes scope; Sponsor resolves material trade-offs |
| Delivery plan and dependencies | Project Manager | Scrum Master / Delivery Facilitator, delivery roles | Project Manager escalates cross-team risks |
| Implementation | Developer | QA / Test Lead, DevOps / Platform Engineer | Developer lead resolves technical approach within agreed scope |
| Quality and acceptance | QA / Test Lead | Developer, Product Manager | QA / Test Lead recommends sign-off; Product Manager confirms acceptance |
| CI/CD and operations | DevOps / Platform Engineer | Developer, QA / Test Lead, Support / Operations Representative | DevOps / Platform Engineer leads technical readiness |
| Security risk | Security Lead / Security Reviewer | Developer, QA / Test Lead, Project Manager | Security Lead escalates critical findings through the incident path |
| Release coordination | Release Manager | DevOps / Platform Engineer, QA / Test Lead, Project Manager | Release Manager verifies readiness and coordinates go / no-go |
| Team flow and impediments | Scrum Master / Delivery Facilitator | Developer, Project Manager, Product Manager | Scrum Master resolves team impediments or escalates organizational blockers |
| Production support | Support / Operations Representative | DevOps / Platform Engineer, Developer, Release Manager | Support lead triages impact; established incident leadership directs response |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


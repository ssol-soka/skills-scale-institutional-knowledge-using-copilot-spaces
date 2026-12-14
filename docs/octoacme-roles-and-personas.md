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

## Engineering Managers

### Role Summary
Engineering Managers (EMs) ensure the delivery team is staffed, supported, and operating effectively. They balance people leadership with delivery health and help the team execute predictably.

### Responsibilities
- Plan team capacity and staffing against roadmap commitments
- Coach developers and support career growth
- Remove execution blockers and support escalations
- Improve delivery health through sustainable team practices
- Partner on hiring and onboarding for critical skill gaps

### Goals
- Build a healthy, high-performing engineering team
- Improve predictability of delivery without sacrificing quality
- Reduce bottlenecks caused by staffing or coordination gaps

### Typical Communication
- Weekly delivery planning with Project Managers and Product Managers
- 1:1s, team retrospectives, and incident follow-ups
- Capacity and staffing updates during milestone planning

### Interaction with Existing Roles
- **Developers:** Supports execution with coaching, staffing, and blocker removal
- **Product Managers:** Aligns scope with available capacity and delivery risk
- **Project Managers:** Coordinates timeline trade-offs, escalation paths, and team availability

---

## Technical Leads / Solution Architects

### Role Summary
Technical Leads and Solution Architects provide technical direction for implementation, integration, and non-functional requirements across project work.

### Responsibilities
- Define architecture direction and technical boundaries
- Document key technical decisions and trade-offs
- Drive integration strategy across systems and teams
- Set standards for maintainability, scalability, and reliability
- Guide complex implementation and technical risk mitigation

### Goals
- Ensure solutions are robust, maintainable, and scalable
- Reduce rework by making early, explicit technical decisions
- Keep technical execution aligned with product outcomes

### Typical Communication
- Design reviews and architecture decision discussions
- Cross-team technical planning and dependency alignment
- Implementation check-ins for high-risk work

### Interaction with Existing Roles
- **Developers:** Provides implementation guidance and technical standards
- **Product Managers:** Clarifies trade-offs between business goals and technical constraints
- **Project Managers:** Flags architectural risks that affect milestones or dependencies

---

## QA Leads / Test Strategists

### Role Summary
QA Leads and Test Strategists define the quality strategy for delivery, ensuring acceptance criteria are verifiable and testing is right-sized for risk.

### Responsibilities
- Define project-level test strategy and quality gates
- Ensure test coverage for functional and integration risks
- Coordinate defect triage and release-readiness signals
- Improve test process consistency and traceability
- Partner on acceptance criteria clarity and testability

### Goals
- Prevent defects from reaching production
- Make release decisions based on clear quality signals
- Improve confidence in delivery through reliable validation

### Typical Communication
- Test planning and defect triage sessions
- Release readiness reviews with delivery leads
- QA status updates in sprint and milestone reviews

### Interaction with Existing Roles
- **Developers:** Aligns on test coverage, defect fixes, and quality ownership
- **Product Managers:** Validates acceptance criteria are measurable and testable
- **Project Managers:** Communicates quality risks that may affect release dates

---

## DevOps / Site Reliability Engineers

### Role Summary
DevOps and SRE roles enable reliable software delivery and operations through CI/CD, observability, and production readiness practices.

### Responsibilities
- Maintain CI/CD pipelines and deployment reliability
- Manage environment readiness across development, staging, and production
- Define observability baselines (logs, metrics, alerts)
- Support rollback readiness and incident response practices
- Improve operational resilience and recovery workflows

### Goals
- Increase deployment safety and speed
- Improve production stability and detection of issues
- Reduce downtime and operational toil

### Typical Communication
- Release planning and deployment coordination
- Incident reviews and reliability improvement tracking
- Environment and pipeline health updates

### Interaction with Existing Roles
- **Developers:** Partners on build/deploy practices and operability requirements
- **Product Managers:** Provides operational constraints and release readiness input
- **Project Managers:** Aligns deployment windows, risk communication, and mitigation planning

---

## UX Designers / UX Researchers

### Role Summary
UX Designers and UX Researchers shape user experience quality by defining interaction design, validating usability, and incorporating customer feedback into delivery.

### Responsibilities
- Define user journeys, flows, and interaction patterns
- Validate usability through research and testing
- Incorporate accessibility requirements into design
- Partner on experience-focused acceptance criteria
- Translate user insights into actionable product recommendations

### Goals
- Improve user adoption, usability, and satisfaction
- Reduce usability defects discovered late in delivery
- Ensure solutions address real user needs

### Typical Communication
- Design reviews and prototype walkthroughs
- User research readouts and recommendation sharing
- Collaboration with product and engineering during refinement

### Interaction with Existing Roles
- **Developers:** Aligns implementation with intended experience and accessibility standards
- **Product Managers:** Shapes problem framing, prioritization, and success metrics with user evidence
- **Project Managers:** Plans design dependencies and ensures UX milestones are visible in delivery schedules

---

## Security Champions / Application Security Partners

### Role Summary
Security Champions and Application Security Partners embed security practices into planning, design, and delivery to reduce risk and improve resilience.

### Responsibilities
- Contribute threat modeling and secure design guidance
- Define security acceptance criteria for features
- Support vulnerability triage and remediation prioritization
- Ensure security controls are reflected in delivery workflows
- Coordinate with incident and compliance stakeholders when needed

### Goals
- Reduce security risk introduced during implementation
- Improve speed and quality of remediation decisions
- Make secure delivery a repeatable team habit

### Typical Communication
- Security design reviews and risk assessments
- Vulnerability triage and remediation planning sessions
- Security readiness updates during release planning

### Interaction with Existing Roles
- **Developers:** Provides secure coding guidance and remediation support
- **Product Managers:** Aligns feature priorities with security risk and compliance needs
- **Project Managers:** Escalates security risks and ensures mitigation work is tracked in plans

---

## Customer Success / Support Liaisons

### Role Summary
Customer Success and Support Liaisons connect delivery teams with customer-facing insights, helping ensure releases are operationally ready and aligned with user needs.

### Responsibilities
- Surface customer pain points and adoption blockers
- Share support trends that influence backlog priorities
- Coordinate release readiness messaging for customer-facing teams
- Help validate post-release impact and recurring issue patterns
- Improve feedback loops between support and product delivery

### Goals
- Increase customer satisfaction and feature adoption
- Reduce time-to-resolution for field issues
- Improve product decisions through direct customer insight

### Typical Communication
- Weekly issue trend and adoption updates
- Release readiness coordination with product and project leads
- Post-release feedback reviews and action planning

### Interaction with Existing Roles
- **Developers:** Provides reproducible field issues and customer context for prioritization
- **Product Managers:** Supplies adoption insights and unmet needs for roadmap decisions
- **Project Managers:** Communicates support readiness risks and cross-team coordination needs

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


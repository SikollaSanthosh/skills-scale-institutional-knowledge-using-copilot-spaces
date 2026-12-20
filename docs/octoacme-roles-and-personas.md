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

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters or Delivery Facilitators guide the team in agile ceremonies and practices, improve delivery flow, and help the team resolve blockers without taking ownership of business or technical decisions.

### Responsibilities
- Facilitate standups, sprint planning, reviews, and retrospectives
- Identify recurring impediments and coach the team on removing them
- Help teams limit work in progress and improve predictable flow
- Promote psychological safety and continuous improvement
- Coordinate team-level escalations with the Project Manager

### Goals
- Improve delivery flow and team predictability
- Reduce repeated blockers and meeting overhead
- Build a self-organizing, continuously improving delivery team

### Typical Communication
- Daily standup facilitation and team retrospectives
- Delivery metrics and impediment summaries
- Escalation of unresolved team blockers to the Project Manager

### Interactions with Existing Roles
- Partners with the Project Manager on schedules, dependencies, and delivery risks while retaining team-level facilitation.
- Works with Product Managers to ensure backlog discussions are focused and ready for implementation.
- Supports Developers and QA/Testing by removing process impediments and preserving time for delivery and quality work.
- Brings cross-team dependencies to planning and stakeholder reviews with the Project Manager.

---

## UX / Design Lead

### Role Summary
UX and Design Leads turn customer and business needs into usable, consistent experiences. They clarify interaction, accessibility, and visual requirements throughout planning and delivery.

### Responsibilities
- Research user needs and define user flows, wireframes, and prototypes
- Establish interaction and accessibility standards
- Collaborate on acceptance criteria and usability validation
- Conduct design reviews and incorporate feedback
- Communicate design decisions, trade-offs, and open questions

### Goals
- Improve usability, consistency, and accessibility
- Reduce rework caused by late or unclear experience decisions
- Create product experiences that support measurable customer outcomes

### Typical Communication
- Design reviews and discovery workshops
- Annotated designs and user-flow documentation
- Usability findings and acceptance feedback

### Interactions with Existing Roles
- Works with Product Managers to translate customer outcomes and prioritized needs into viable experiences.
- Collaborates with Developers on feasibility, implementation details, and technical constraints.
- Partners with QA/Testing to define usability checks and validate acceptance criteria.
- Coordinates with Project Managers on design dependencies, review schedules, and unresolved decisions.

---

## Business Analyst

### Role Summary
Business Analysts clarify requirements and scope, trace needs to backlog items, and maintain a shared understanding among business stakeholders and delivery teams.

### Responsibilities
- Facilitate discovery and elicit requirements from stakeholders
- Analyze scope, process changes, assumptions, and dependencies
- Break high-level needs into clear, traceable requirements
- Validate that implementation remains aligned with approved outcomes
- Maintain requirement decisions and support impact analysis

### Goals
- Reduce ambiguity and rework
- Maintain traceability from business need to delivered capability
- Surface assumptions and cross-functional impacts early

### Typical Communication
- Requirements workshops and stakeholder interviews
- Scope and decision logs
- Traceability maps and backlog refinement notes

### Interactions with Existing Roles
- Supports Product Managers by clarifying outcomes and ensuring stakeholder needs are represented in backlog priorities.
- Works with Project Managers to expose scope changes, dependencies, and requirement-related risks.
- Clarifies acceptance criteria with Developers and QA/Testing and helps resolve requirement interpretations.
- Acts as a liaison between business stakeholders and the delivery team.

---

## Release Manager / DevOps Lead

### Role Summary
Release Managers or DevOps Leads coordinate the technical readiness, deployment, verification, and rollback of releases across environments.

### Responsibilities
- Plan release windows and deployment sequencing
- Maintain release checklists, automation, and environment readiness
- Coordinate smoke tests and post-deployment verification
- Document rollback and mitigation steps
- Monitor release health and communicate release status

### Goals
- Deliver reliable, repeatable releases
- Reduce deployment risk and recovery time
- Increase visibility into release readiness and production health

### Typical Communication
- Release plans and go/no-go reviews
- Deployment notifications and post-release summaries
- Incident and rollback coordination

### Interactions with Existing Roles
- Coordinates with Project Managers on release timing, stakeholder communication, and delivery risks.
- Works with Developers and QA/Testing to confirm build readiness, smoke tests, rollback steps, and observability.
- Aligns with Product Managers on release scope and customer-impacting changes.
- Uses the escalation paths in the risk and incident process documents when release issues exceed delivery-team authority.

---

## Support / Operations Lead

### Role Summary
Support and Operations Leads prepare the organization to operate and support the delivered solution, then provide production feedback that improves future work.

### Responsibilities
- Define support ownership, runbooks, and escalation procedures
- Prepare knowledge articles and operational training
- Monitor support demand and production issues
- Coordinate incident follow-up and operational readiness reviews
- Feed customer and reliability insights back into planning

### Goals
- Make releases supportable and observable
- Reduce mean time to resolution
- Improve long-term service reliability and customer experience

### Typical Communication
- Operational readiness reviews
- Incident summaries and support trend reports
- Handoff and escalation plans

### Interactions with Existing Roles
- Partners with Product Managers to prioritize recurring customer issues and operational improvements.
- Provides Project Managers with operational risks, capacity needs, and release-readiness concerns.
- Collaborates with Developers on runbooks, diagnostics, fixes, and incident resolution.
- Works with QA/Testing on support scenarios, regression areas, and operational acceptance checks.

---

## Security / Compliance Lead

### Role Summary
Security and Compliance Leads ensure that delivery work meets applicable security, privacy, regulatory, and organizational requirements.

### Responsibilities
- Identify relevant security and compliance obligations
- Review designs, implementation risks, evidence, and exceptions
- Define mitigations and verify that required controls are implemented
- Support incident response and audit activities
- Coordinate security findings and unresolved risks

### Goals
- Prevent avoidable security and compliance exposure
- Improve confidence in production readiness
- Make risk decisions and evidence visible

### Typical Communication
- Threat and compliance reviews
- Risk assessments and control evidence
- Security findings and remediation plans

### Interactions with Existing Roles
- Advises Product Managers on security and compliance constraints that affect scope or prioritization.
- Works with Project Managers to track required reviews, approvals, and risk owners.
- Partners with Developers on secure implementation and remediation.
- Coordinates with QA/Testing on security testing, evidence, and acceptance validation.

---

## Stakeholder Liaison / Business Owner

### Role Summary
Stakeholder Liaisons or Business Owners represent affected business areas and ensure decisions, constraints, and outcome feedback reach the project team.

### Responsibilities
- Communicate stakeholder priorities, constraints, and decisions
- Validate expected business outcomes and proposed trade-offs
- Secure approvals and commitments required for delivery
- Share feedback and adoption information after release
- Escalate unresolved cross-organizational dependencies

### Goals
- Maintain alignment across affected stakeholder groups
- Improve decisions by representing business context
- Confirm that delivered outcomes create measurable value

### Typical Communication
- Milestone and stakeholder updates
- Decision and approval records
- Feedback, adoption, and outcome reviews

### Interactions with Existing Roles
- Works with Product Managers to confirm priorities and validate outcomes with the affected business areas.
- Provides Project Managers with stakeholder expectations, decision-makers, and cross-team dependencies.
- Gives Developers and QA/Testing context on real-world workflows and approved trade-offs when needed.
- Raises unresolved decisions or resource commitments through established project escalation paths.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


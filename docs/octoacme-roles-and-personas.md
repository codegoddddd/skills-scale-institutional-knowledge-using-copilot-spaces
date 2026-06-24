# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Core Personas

### Developers

#### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

#### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

#### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

#### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

#### Key Interactions
- **With Product Manager**: Clarify acceptance criteria and priorities
- **With Project Manager**: Report progress and blockers
- **With QA/Testing**: Define test coverage and acceptance validation
- **With Observability Engineer**: Instrument code for monitoring
- **With Release Manager**: Support deployment and verification

---

### Product Managers

#### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

#### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics
- Ensure acceptance criteria align with business goals

#### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

#### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

#### Key Interactions
- **With Project Manager**: Align on delivery timeline and scope
- **With Developers**: Define acceptance criteria and design trade-offs
- **With UX Researcher**: Validate user needs and design decisions
- **With Business Analyst**: Ensure requirements capture all business needs
- **With Stakeholders**: Report on metrics and product direction

---

### Project Managers

#### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

#### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication
- Track progress against milestones and escalate blockers

#### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

#### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

#### Key Interactions
- **With Product Manager**: Align on scope, priorities, and timelines
- **With Delivery Lead**: Monitor day-to-day progress and remove impediments
- **With All Roles**: Facilitate communication and escalate risks
- **With Stakeholders**: Provide status updates and manage expectations

---

## Additional Personas

### Release Manager

#### Role Summary
Release Managers coordinate release windows, manage deployment processes, and ensure smooth transitions to production. They work with development, QA, and operational teams to minimize release risk and ensure quality verification.

#### Responsibilities
- Plan and schedule release windows
- Coordinate release communications and stakeholder notification
- Maintain release notes and deployment runbooks
- Execute or oversee deployment processes
- Verify post-deployment health and run smoke tests
- Document and communicate rollback procedures
- Track and communicate known issues

#### Goals
- Execute zero-impact releases
- Minimize deployment risk and incidents
- Ensure smooth communication during release cycles
- Enable rapid rollback if issues are detected

#### Decision Authority
- Go/no-go for production deployment (in coordination with QA and PM)
- Release timing and batching decisions
- Rollback authorization

#### Typical Communication
- Release planning meetings and pre-release checklists
- Release notes and deployment announcements
- Post-deployment verification reports
- Incident communication and rollback decisions

#### Key Interactions
- **With Developers**: Collect deployment artifacts and coordinate deployment timing
- **With QA/Testing**: Verify acceptance criteria and run smoke tests
- **With Observability Engineer**: Monitor system health during and after deployment
- **With Compliance/Security Owner**: Ensure security sign-off before release
- **With Support/Operations**: Communicate release details and known issues

---

### Observability & Platform Engineer

#### Role Summary
Observability and Platform Engineers ensure systems are instrumented for visibility, with clear monitoring, alerting, and service-level objectives. They enable teams to detect and respond to issues quickly.

#### Responsibilities
- Define and maintain Service Level Objectives (SLOs) for features
- Instrument code and infrastructure for monitoring and observability
- Design dashboards and alerting strategies
- Troubleshoot production issues and performance anomalies
- Document runbooks for common issues
- Ensure logging and tracing standards are met
- Collaborate on capacity planning and scalability

#### Goals
- Achieve defined SLOs and reliability targets
- Enable rapid detection and response to production issues
- Provide visibility into system behavior and performance
- Support incident response with clear observability data

#### Decision Authority
- SLO definitions and thresholds
- Alerting policies and escalation criteria
- Infrastructure and tooling choices for observability

#### Typical Communication
- Design reviews with developers (pre-implementation)
- SLO reviews and performance retrospectives
- Incident post-mortems and runbook updates
- Dashboards and metric discussions

#### Key Interactions
- **With Developers**: Co-design monitoring and instrumentation requirements
- **With Release Manager**: Monitor system health during deployment
- **With Operations/SRE**: Maintain infrastructure and alerting systems
- **With Project Manager**: Report on reliability metrics and service health

---

### UX Researcher & Designer

#### Role Summary
UX Researchers and Designers conduct user research, validate design decisions, and ensure features are usable and accessible. They bridge the gap between user needs and technical implementation.

#### Responsibilities
- Conduct user research and usability testing
- Create design prototypes and specifications
- Validate design decisions with users and stakeholders
- Ensure accessibility standards are met (WCAG, etc.)
- Provide design system guidance and component specifications
- Review implementations for fidelity to design
- Iterate on designs based on feedback and metrics

#### Goals
- Create user-centric, intuitive experiences
- Reduce rework due to design misalignment
- Ensure accessibility and inclusivity
- Gather evidence to inform design trade-offs

#### Decision Authority
- Design direction and visual/interaction decisions
- User research scope and methodology
- Accessibility acceptance criteria

#### Typical Communication
- Design review presentations
- User research findings and insights
- Accessibility audit reports
- Feedback on implementation fidelity

#### Key Interactions
- **With Product Manager**: Validate user needs and priorities
- **With Developers**: Review implementation and provide design feedback
- **With Stakeholders**: Present user research findings and design rationale
- **With QA/Testing**: Define usability acceptance criteria

---

### Business Analyst & Product Operations

#### Role Summary
Business Analysts and Product Operations professionals translate business requirements into actionable acceptance criteria, maintain requirement traceability, and ensure non-functional requirements are captured and validated.

#### Responsibilities
- Gather and document business requirements
- Translate requirements into detailed acceptance criteria
- Maintain requirements traceability matrix
- Define non-functional requirements (performance, scalability, security, compliance)
- Conduct gap analysis and impact assessments
- Validate solutions against business requirements
- Support change management and scope discussions

#### Goals
- Ensure requirements are clear, complete, and testable
- Minimize scope creep and rework
- Ensure business needs are fully captured
- Enable data-driven decision making

#### Decision Authority
- Acceptance criteria and Definition of Done
- Scope and trade-off recommendations
- Requirements prioritization

#### Typical Communication
- Requirements documentation and walkthroughs
- Acceptance criteria reviews
- Impact analysis and scope discussions
- Quality assurance and validation sign-off

#### Key Interactions
- **With Product Manager**: Validate and refine requirements
- **With Developers**: Clarify ambiguous requirements and acceptance criteria
- **With QA/Testing**: Define test cases and acceptance validation approach
- **With Project Manager**: Support scope management and change control
- **With Compliance/Security**: Ensure regulatory and security requirements are captured

---

### Compliance & Security Owner

#### Role Summary
Compliance and Security Owners ensure features meet regulatory, legal, and security requirements. They conduct reviews, provide guidance, and sign off on releases to mitigate compliance and security risks.

#### Responsibilities
- Identify compliance and regulatory requirements
- Conduct security and compliance reviews of designs and implementations
- Perform threat modeling and risk assessments
- Define security acceptance criteria and testing approaches
- Review code and architecture for security vulnerabilities
- Sign off on releases for compliance and security readiness
- Support incident response for security issues
- Maintain audit trails and compliance documentation

#### Goals
- Prevent compliance violations and security breaches
- Embed security early in the development process
- Maintain regulatory compliance and audit readiness
- Enable confident, secure releases

#### Decision Authority
- Security and compliance requirements
- Go/no-go on release (from security perspective)
- Security incident escalation and response

#### Typical Communication
- Security review meetings and threat modeling sessions
- Compliance requirement documentation
- Security audit reports and findings
- Pre-release security sign-off

#### Key Interactions
- **With Product Manager**: Identify compliance and security requirements early
- **With Developers**: Provide security guidance and review code for vulnerabilities
- **With Release Manager**: Conduct pre-release security verification
- **With Project Manager**: Report on security and compliance risks
- **With Observability Engineer**: Monitor security events and anomalies

---

### Delivery Lead (Technical Project Lead)

#### Role Summary
Delivery Leads provide day-to-day coordination of delivery activities, remove impediments, manage cross-team dependencies, and ensure the team stays on track. They are often senior technical contributors who bridge development and project management.

#### Responsibilities
- Coordinate daily standups and team synchronization
- Identify and remove impediments blocking progress
- Manage cross-team dependencies and escalate blockers
- Mentor team members and provide technical guidance
- Support sprint planning and estimation
- Track metrics and provide visibility into progress
- Facilitate design reviews and technical decisions
- Support retrospectives and process improvements

#### Goals
- Keep delivery team focused and unblocked
- Reduce time spent on impediment resolution
- Improve team velocity and quality
- Enable effective cross-team collaboration

#### Decision Authority
- Technical design trade-offs (in collaboration with team)
- Sprint scope and reprioritization
- Cross-team dependency coordination

#### Typical Communication
- Daily standups and check-ins
- Sprint planning and retrospectives
- Cross-team coordination meetings
- Progress metrics and trend reports

#### Key Interactions
- **With Project Manager**: Report on progress, risks, and impediments
- **With Developers**: Provide technical guidance and support
- **With Product Manager**: Support planning and scope discussions
- **With Other Teams**: Manage dependencies and coordinate work
- **With QA/Testing**: Coordinate testing plans and quality gates

---

## Role Interaction Matrix

| Role | Interacts Daily With | Key Coordination Points |
|------|----------------------|------------------------|
| **Developer** | Delivery Lead, QA | Code review, testing, design decisions |
| **Product Manager** | Project Manager, Stakeholders | Prioritization, acceptance criteria |
| **Project Manager** | All roles | Status, risks, communications |
| **Release Manager** | Developers, QA, Observability Eng | Deployment, verification, rollback |
| **Observability Eng** | Developers, Release Manager, Ops | Monitoring, SLOs, incident response |
| **UX Researcher** | Product Manager, Developers | Design validation, implementation review |
| **Business Analyst** | Product Manager, QA, Developers | Requirements, acceptance criteria |
| **Compliance/Security** | Developers, Release Manager, PM | Security reviews, compliance sign-off |
| **Delivery Lead** | Developers, Project Manager | Day-to-day coordination, blockers |

---

## How to Use These Personas

### During Project Initiation
- Use the **Role Identification Checklist** (in role-identification-template.md) to determine which personas are needed
- Clarify decision authority and responsibilities for each assigned role
- Document interactions and communication cadence

### During Project Execution
- Refer to the persona's responsibilities and communication guidelines
- Use the interaction matrix to coordinate across roles
- Update roles and responsibilities if project scope changes

### In Copilot Spaces
- Use persona definitions as context prompts (e.g., "Respond as a Project Manager would...")
- Reference interaction patterns when designing workflows
- Each persona can be used as a persona prompt to shape role-specific guidance

---

## Role Identification Checklist for Project Initiation

Use this checklist during project initiation to determine which roles are needed:

- [ ] **Developers** – Required for all technical projects
- [ ] **Product Manager** – Required; defines what to build and success metrics
- [ ] **Project Manager** – Required; coordinates delivery and tracks progress
- [ ] **Release Manager** – Include if: feature requires coordinated deployment, multiple systems, or has regulatory requirements
- [ ] **Observability Engineer** – Include if: feature is customer-facing, affects SLAs, or requires monitoring
- [ ] **UX Researcher/Designer** – Include if: feature has user-facing components or impacts user experience
- [ ] **Business Analyst** – Include if: complex business rules, cross-functional requirements, or regulatory compliance needed
- [ ] **Compliance/Security Owner** – Include if: handles sensitive data, has regulatory requirements, or is security-related
- [ ] **Delivery Lead** – Include if: multiple teams, complex dependencies, or distributed delivery team
- [ ] **QA/Testing** – Include for all projects; validates acceptance criteria and quality
- [ ] **Operations/SRE** – Include if: infrastructure, deployment, or operational concerns exist

---

## Communication Protocol by Role

### Synchronous (Real-time)
- Daily standups: Delivery Lead, Developers, QA
- Sprint planning: Product Manager, Project Manager, Delivery Lead, Developers, QA
- Design reviews: Developers, UX Researcher, Technical Leads
- Release coordination: Release Manager, Developers, QA, Observability Engineer

### Asynchronous
- Requirements documentation: Business Analyst, Product Manager
- Design specifications: UX Researcher/Designer
- Code reviews: Developers, Architects
- Status updates: Project Manager to stakeholders
- Security/Compliance sign-off: Compliance/Security Owner

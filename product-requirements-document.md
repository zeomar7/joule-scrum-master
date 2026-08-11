# Product Requirements Document (PRD)

**Title:** Experienced Scrum Master AI Agent
**Date:** 2026-08-11
**Owner:** Product Owner / Agile Leadership
**Solution Category:** AI Agent

---

## Product Purpose & Value Proposition

**Elevator Pitch:**
Agile teams lose productivity every sprint due to inconsistent ceremony facilitation, unresolved blockers, and manual leadership reporting. This AI agent acts as an always-on, experienced Scrum Master — running ceremonies, tracking impediments, coaching teams, and delivering executive summaries to leadership, all grounded in real data from Jira, GitHub, Aha!, and SAP project tools.

**Business Need:**
Teams across Development, Product Ownership, and Project Management/Leadership lack consistent Scrum Master support. Ceremonies are poorly facilitated, blockers linger unresolved, Agile practices are unevenly adopted, and leadership must chase teams for status updates. An AI agent removes this friction by providing on-demand facilitation and automated reporting.

**Expected Value:**
- Reduced time spent on manual status reporting and ceremony preparation
- Faster blocker resolution through systematic tracking and escalation
- More consistent adoption of Agile/Scrum practices across teams
- Leadership stays informed without burdening the delivery team

**Product Objectives (Prioritized):**
1. Facilitate all sprint ceremonies (planning, standup, retrospective) with contextual data from Jira, GitHub, and Aha!
2. Track, escalate, and resolve team impediments systematically
3. Generate leadership status reports, delivery risk summaries, and executive briefings automatically
4. Coach teams on Agile best practices based on real sprint metrics
5. Integrate seamlessly with Jira, GitHub, Aha!, and SAP Project and Resource Management

---

## User Profiles & Personas

### Primary Persona: Alex — Software Engineer

Alex is a 32-year-old backend engineer on a 7-person Agile squad. He attends daily standups, sprint planning, and retrospectives but finds them often unfocused and overlong. He tracks his work in Jira and GitHub but rarely updates tickets consistently. He's frustrated when blockers go unnoticed for days and when he has to repeat the same status updates across tools and meetings. He wants ceremonies to be short, purposeful, and data-driven, and he wants someone (or something) to chase down blockers so he can focus on writing code.

### Secondary Persona: Maya — Product Owner

Maya is a 38-year-old Product Owner managing a feature roadmap in Aha! while working with two development squads. She spends significant time preparing sprint planning sessions — pulling together backlog items, aligning priorities with roadmap releases, and chasing engineers for status. She needs the sprint planning ceremony to connect Aha! roadmap features with the Jira backlog automatically, and she needs clear, current feature status updates she can share with leadership without compiling them manually.

### Tertiary Persona: David — Project Manager / Leadership

David is a 45-year-old delivery manager overseeing three Agile squads. He attends sprint reviews but rarely has visibility into day-to-day progress or emerging risks until they become critical. He needs concise, reliable status reports — showing feature progress, blockers, delivery risks, and a short executive summary — without having to request them from each team individually.

### Other User Types
- Scrum team members contributing retrospective feedback
- Release train engineers coordinating across squads

---

## User Goals & Tasks

### For Alex (Software Engineer):
**Goals:**
- Attend focused, efficient ceremonies that don't waste engineering time
- Have blockers identified and escalated without manual follow-up

**Key Tasks:**
- Receive standup prompts and share updates conversationally
- View a summary of open impediments after each standup
- Participate in structured retrospectives with pre-populated data

### For Maya (Product Owner):
**Goals:**
- Run sprint planning sessions that align Jira backlog items with Aha! roadmap features
- Share feature progress updates with leadership without manual effort

**Key Tasks:**
- Request a sprint planning prep summary from the agent
- Review and confirm the agent's proposed sprint goal and scope
- Access auto-generated feature status narratives for leadership updates

### For David (Project Manager / Leadership):
**Goals:**
- Stay informed on delivery progress, risks, and feature status without chasing teams
- Receive concise executive summaries ready for stakeholder communications

**Key Tasks:**
- Request a leadership status report at any time
- Review identified delivery risks and their mitigations
- Share executive summaries with senior stakeholders

---

## Product Principles

1. **Data before opinion:** Every ceremony, report, and coaching recommendation is grounded in live data from Jira, GitHub, Aha!, and SAP tools — never generic or fabricated.
2. **Human-in-the-loop for decisions:** The agent facilitates and recommends; humans make commitments, prioritize backlog items, and approve reports.
3. **Leadership-ready by default:** Every status report and executive summary is written for a non-technical audience without requiring additional editing.
4. **One agent, all roles:** The same agent serves engineers, Product Owners, and leadership — adapting its language and depth to the audience.
5. **Ceremony discipline:** The agent enforces Scrum structure (timeboxes, roles, artefacts) consistently, regardless of team habits.

---

## Business Context

**Current State:**
Teams run ceremonies ad hoc, often without pulling the latest sprint data. Blockers are informally communicated and frequently forgotten. Leadership receives status updates only through manual reports assembled by Project Managers, creating delays and information gaps. Aha! roadmap features are rarely visible during Jira-based sprint planning, leading to misalignment between delivery and product strategy.

**Strategic Alignment:**
This agent supports the organization's Agile transformation goals — accelerating delivery, improving team autonomy, and increasing leadership visibility across squads.

**Success Criteria:**
- Sprint ceremonies completed with agent facilitation in under the agreed timebox
- All active impediments tracked and assigned an owner within 24 hours of identification
- Leadership status reports available on demand without manual team input
- Feature status in Aha! updated at least once per sprint cycle

---

## Goals and Non-Goals

### Goals (In Scope)
- Facilitate sprint planning, daily standups, and retrospectives using live data
- Track and escalate team impediments until resolved
- Coach teams on Agile metrics (velocity, burn-down, cycle time)
- Generate leadership status reports including feature progress, delivery risks, and executive summaries
- Integrate with Jira, GitHub, Aha! (https://ariba.aha.io/products/SISGW/), and SAP Project and Resource Management
- Update Aha! features with current progress narratives

### Non-Goals (Out of Scope)
- Replacing human Scrum Masters for coaching sensitive team dynamics or conflict resolution
- Direct modification of Jira sprint commitments or GitHub code
- Financial project reporting or budget tracking
- Managing multiple programmes or SAFe-level ceremonies
- Building a custom UI — the agent operates conversationally

---

## Requirements

### Must-Have Requirements

**R01: Sprint Planning Facilitation**
- **Problem to Solve:** Product Owners and teams spend excessive time preparing and running sprint planning without a consolidated view of backlog, roadmap, and capacity.
- **User Story:** As a Product Owner, I need the agent to prepare and facilitate sprint planning by pulling data from Jira and Aha! so that the team can commit to a sprint goal efficiently.
- **Acceptance Criteria:**
  - Given a sprint start date, when planning is initiated, then the agent presents the top-priority Jira backlog items aligned with active Aha! features.
  - Given team capacity data, when sprint scope is being discussed, the agent flags over-commitment risks.
- **Maps to Objective:** 1, 5
- **Priority Rank:** 1

**R02: Daily Standup Facilitation**
- **Problem to Solve:** Daily standups are unfocused, run long, and blockers raised verbally are not formally tracked.
- **User Story:** As a team member, I need the agent to run the standup, collect updates, and log any blockers so that nothing falls through the cracks.
- **Acceptance Criteria:**
  - Given a standup session, the agent prompts each team member for yesterday's progress, today's plan, and blockers.
  - Given a reported blocker, the agent logs it as an impediment with an owner and due date.
  - The agent produces a standup summary accessible to the full team and leadership.
- **Maps to Objective:** 1, 2
- **Priority Rank:** 2

**R03: Retrospective Facilitation**
- **Problem to Solve:** Retrospectives lack structure, produce vague action items, and have no follow-through between sprints.
- **User Story:** As a Scrum team, we need the agent to facilitate a structured retrospective and generate actionable outcomes so that we continuously improve.
- **Acceptance Criteria:**
  - The agent presents sprint metrics (velocity, burn-down, unresolved blockers) as input to the retrospective.
  - The agent guides the team through a standard retrospective format (e.g., Start/Stop/Continue or 4Ls).
  - The agent generates a retrospective summary with named action items and owners.
- **Maps to Objective:** 1, 4
- **Priority Rank:** 3

**R04: Impediment Tracking and Escalation**
- **Problem to Solve:** Blockers raised in standups are not systematically tracked and frequently remain unresolved across multiple sprints.
- **User Story:** As a Scrum team member, I need the agent to track all impediments and escalate unresolved ones so that delivery is not blocked.
- **Acceptance Criteria:**
  - All impediments are logged with description, owner, date raised, and status.
  - Impediments unresolved after a configurable threshold (default: 2 business days) are escalated to the Product Owner or Project Manager.
  - The agent provides a live impediment log on request.
- **Maps to Objective:** 2
- **Priority Rank:** 4

**R05: Leadership Status Reports**
- **Problem to Solve:** Project Managers manually compile status reports from multiple tools, creating delays and inconsistencies.
- **User Story:** As a Project Manager, I need the agent to generate a status report on demand so that I can inform leadership without manual effort.
- **Acceptance Criteria:**
  - Given a request for a status report, the agent produces a document covering: features in progress, completed features, open impediments, delivery risks, and an executive summary.
  - The report is written in non-technical language suitable for senior stakeholders.
  - The report references data pulled from Jira, GitHub, and Aha! at the time of generation.
- **Maps to Objective:** 3
- **Priority Rank:** 5

**R06: Delivery Risk Identification**
- **Problem to Solve:** Delivery risks are identified too late, often only when deadlines are missed.
- **User Story:** As a Project Manager, I need the agent to proactively surface delivery risks so that I can act before they impact the release.
- **Acceptance Criteria:**
  - The agent identifies risks from sprint data: incomplete stories near sprint end, unresolved blockers, velocity drops, or Aha! features at risk of missing release milestones.
  - Each risk includes a description, severity (High/Medium/Low), and a suggested mitigation.
- **Maps to Objective:** 3
- **Priority Rank:** 6

**R07: Feature Status Updates in Aha!**
- **Problem to Solve:** Aha! features are rarely updated with current delivery progress, leaving the roadmap out of sync with reality.
- **User Story:** As a Product Owner, I need the agent to update Aha! features with the latest delivery status so that the roadmap reflects what the team is actually building.
- **Acceptance Criteria:**
  - The agent writes a progress narrative for each active Aha! feature based on Jira story completion.
  - Updates are proposed to the Product Owner for review before being written to Aha!.
- **Maps to Objective:** 3, 5
- **Priority Rank:** 7

**R08: Agile Coaching**
- **Problem to Solve:** Teams lack consistent guidance on Agile best practices, leading to process erosion over time.
- **User Story:** As a team member, I need the agent to coach me on Agile practices based on our actual metrics so that we improve as a team.
- **Acceptance Criteria:**
  - The agent surfaces coaching tips and observations based on real metrics (e.g., low velocity, high carry-over, missing Definition of Done).
  - Coaching is offered proactively at ceremonies and on request.
- **Maps to Objective:** 4
- **Priority Rank:** 8

---

## Non-Functional Requirements

### Performance
- **Latency:** Agent responses during ceremonies: under 5 seconds for 95th percentile
- **Throughput:** Supports concurrent sessions for up to 5 squads

### Reliability
- **Availability:** 99% uptime during business hours
- **Fallback:** If a tool integration (Jira, GitHub, Aha!) is unavailable, the agent notifies the user and continues with available data

### Explainability
- **Traceability:** All report data cites the source tool and timestamp
- **Decision Logging:** Agent actions (impediment creation, Aha! updates) are logged with user confirmation records
- **Uncertainty Communication:** When data is incomplete, the agent explicitly states what is missing and what assumptions it made

---

## Solution Architecture

**Architecture Overview:**
A pro-code Python AI agent built on the A2A (Agent-to-Agent) protocol, deployed on SAP AI Core. The agent integrates with four external systems via REST APIs and exposes a conversational interface to all team roles.

**Key Components:**
- **Scrum Master Agent Core:** Python-based agent with embedded Scrum expertise, persona, and reasoning capabilities
- **Jira Connector:** Reads sprint data, backlog items, and issues; creates impediment tickets
- **GitHub Connector:** Reads PR status, commit activity, and open issues for sprint context
- **Aha! Connector:** Reads roadmap features and releases; writes feature progress updates (with approval)
- **SAP Project and Resource Management Connector:** Reads project issues and resource schedules
- **Report Generator:** Structures leadership status reports and executive summaries from aggregated tool data

**Integration Points:**
- Jira REST API: read/write (sprints, issues, impediments)
- GitHub REST API ([REDACTED] read-only (PRs, commits, issues)
- Aha! REST API (https://ariba.aha.io/products/SISGW/): read/write with human approval gate
- SAP Project and Resource Management API: read-only

**Deployment Environments:**
- Dev: isolated sandbox with mocked tool responses
- QA: connected to Jira/GitHub test projects and Aha! sandbox
- Prod: connected to live team tools with role-based access

### Agent Extensibility & Instrumentation

**Agent Extensibility:**
- The agent is designed with modular tool connectors — new integrations (e.g., Confluence, Slack) can be added as independent tools without modifying the core agent logic.
- Ceremony types (standup, planning, retrospective) are implemented as pluggable workflow templates, allowing teams to customize formats.
- Coaching rules and risk thresholds are configurable per team.

**Business Step Instrumentation:**
- All key business steps emit structured log statements for observability and monitoring.
- Log pattern: `[MILESTONE_ID].[achieved|missed]: [description]`
- Enables production monitoring, debugging, and audit trails for agent behaviour.

### Automation & Agent Behaviour

**Automation Level:** Autonomous agent with human-approval gates for write actions

**Actions the system performs without human approval:**
- Pulling sprint data from Jira, GitHub, and Aha!
- Generating standup summaries, retrospective notes, and impediment logs
- Surfacing delivery risks and coaching recommendations
- Drafting leadership status reports and executive summaries

**Actions that require human review or approval:**
- Writing feature progress updates back to Aha!
- Creating or updating impediment tickets in Jira
- Sending leadership reports to distribution lists

**Model or engine used:** LLM via SAP Generative AI Hub (GPT-4o or equivalent)

**Knowledge & data sources accessed:**
- Jira: sprint boards, backlog, issues, impediment tickets
- GitHub ([REDACTED] pull requests, commits, open issues
- Aha! (https://ariba.aha.io/products/SISGW/): features, releases, roadmap items
- SAP Project and Resource Management: project issues, resource schedules

**Tools or connectors invoked:**
- `jira_get_sprint`: reads current sprint data — read-only
- `jira_create_issue`: creates impediment tickets — write, requires approval
- `github_get_prs`: reads pull request status — read-only
- `github_get_issues`: reads open issues — read-only
- `aha_get_features`: reads roadmap features — read-only
- `aha_update_feature`: writes feature progress updates — write, requires approval
- `sap_prm_get_issues`: reads project issues — read-only

**Guardrails & fail-safes:**
- The agent never modifies sprint commitments or moves Jira stories between sprints without explicit user instruction.
- Write actions to Aha! and Jira require explicit human confirmation before execution.
- If confidence in a risk assessment is low, the agent flags it as "indicative" and recommends human validation.
- All tool calls are logged with timestamps and user context for audit purposes.

---

## Milestones

### M1: Sprint Planning Facilitation Complete
- **Description:** The agent has successfully prepared and facilitated a sprint planning session.
- **Achieved when:** Sprint goal confirmed by Product Owner and sprint scope committed by the team.
- **Log on achievement:** `M1.achieved: sprint planning facilitated — sprint goal confirmed and scope committed`
- **Log on miss:** `M1.missed: sprint planning facilitation did not complete — no sprint goal confirmed`

### M2: Daily Standup Summary Produced
- **Description:** The agent has collected team updates and produced a standup summary.
- **Achieved when:** All available team members have provided updates and the summary is generated.
- **Log on achievement:** `M2.achieved: standup summary produced — updates collected from [N] team members`
- **Log on miss:** `M2.missed: standup summary not produced — insufficient team responses`

### M3: Impediment Logged
- **Description:** A blocker raised during a ceremony has been formally logged as an impediment.
- **Achieved when:** Impediment record created with owner, date, and description.
- **Log on achievement:** `M3.achieved: impediment logged — [impediment ID] assigned to [owner]`
- **Log on miss:** `M3.missed: impediment not logged — missing owner or description`

### M4: Retrospective Facilitation Complete
- **Description:** The agent has guided the team through a full retrospective and produced action items.
- **Achieved when:** Retrospective summary with named action items and owners is generated.
- **Log on achievement:** `M4.achieved: retrospective complete — [N] action items generated`
- **Log on miss:** `M4.missed: retrospective did not complete — no action items produced`

### M5: Leadership Status Report Generated
- **Description:** The agent has produced a full leadership status report including feature progress, risks, and executive summary.
- **Achieved when:** Report is generated and presented to the requester for review.
- **Log on achievement:** `M5.achieved: leadership status report generated — [N] features, [N] risks, executive summary included`
- **Log on miss:** `M5.missed: status report not generated — insufficient data from connected tools`

### M6: Aha! Feature Updated
- **Description:** The agent has proposed and (after approval) written a progress update to an Aha! feature.
- **Achieved when:** Feature update confirmed by Product Owner and written to Aha!.
- **Log on achievement:** `M6.achieved: Aha! feature [feature ID] updated with progress narrative`
- **Log on miss:** `M6.missed: Aha! feature update not applied — approval not received or API unavailable`

---

## Risks, Assumptions, and Dependencies

### Risks
- **API access:** Jira, GitHub, and Aha! each require API tokens and appropriate permissions. Delayed provisioning could block development and testing.
- **Data quality:** The agent's recommendations are only as reliable as the data teams maintain in Jira and Aha!. Stale or inconsistently updated tickets will reduce output quality.
- **Adoption:** Teams accustomed to informal ceremonies may resist agent-led facilitation. Change management is required alongside deployment.

### Assumptions
- Teams are actively using Jira for sprint management and GitHub for code delivery.
- Aha! at https://ariba.aha.io/products/SISGW/ has a REST API accessible with appropriate credentials.
- SAP AI Core is available as the LLM runtime in the deployment environment.
- Product Owners will review and approve Aha! updates before they are written.

### Dependencies
- Jira REST API access with read/write permissions for target projects
- GitHub API access ([REDACTED] with read permissions
- Aha! REST API access with feature read/write permissions
- SAP Project and Resource Management API availability
- SAP AI Core / Generative AI Hub with a supported LLM model

---

## Open Questions

- What Jira project keys and boards should the agent have access to at launch?
- Should the agent support multiple retrospective formats, or start with a single format (e.g., Start/Stop/Continue)?
- Is there a preferred frequency for leadership status reports (on demand only, or also on a schedule)?
- Should the agent post standup summaries to a specific Slack or Teams channel?

---

## Appendix

### References
- Aha! product workspace: https://ariba.aha.io/products/SISGW/
- SAP Project and Resource Management: https://help.sap.com/docs/SAP_PROJECT_AND_RESOURCE_MANAGEMENT
- SAP AI Core: https://help.sap.com/docs/sap-ai-core
- Scrum Guide: https://scrumguides.org/

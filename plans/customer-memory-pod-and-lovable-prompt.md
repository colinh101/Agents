# Series-A Customer Memory Pod Model and Lovable Build Prompt

## Part 1. Customer Memory Pod Model

### Core principle
Each customer gets their own isolated memory pod.

That pod is the shared state layer for every agent working on that customer.

So instead of each agent carrying its own fragmented memory, they all read from and write to one customer-specific source of truth.

---

## 1. Pod identity

### Customer
The top-level tenant record.

Fields:
- `customer_id`
- `customer_name`
- `workspace_slug`
- `status` (prospect / active / dormant / closed)
- `owner` (internal Series-A owner)
- `primary_agent` (default lead agent for this customer)
- `created_at`
- `updated_at`

---

## 2. Company profile

This is the stable commercial context for the customer.

Fields:
- `company_name`
- `website`
- `industry`
- `business_model`
- `stage`
- `size`
- `hq_location`
- `core_offer`
- `icp_summary`
- `key_pains`
- `growth_objectives`
- `commercial_priorities`
- `current_tools`
- `notes`

Use this for fast orientation when any agent enters the workspace.

---

## 3. People

Every customer pod should contain a people layer.

### Contact fields
- `person_id`
- `full_name`
- `email`
- `phone`
- `role`
- `seniority`
- `linkedin_url`
- `relationship_type` (buyer / user / influencer / partner / internal)
- `importance_score`
- `last_contacted_at`
- `personal_notes`
- `communication_preferences`

This allows agents to know who matters, who is involved, and how to communicate.

---

## 4. Opportunities / deals

This is the commercial engine room.

### Opportunity fields
- `opportunity_id`
- `title`
- `stage`
- `value`
- `probability`
- `fit_score`
- `intent_score`
- `readiness_score`
- `priority_score`
- `risk_flag`
- `close_target_date`
- `next_step`
- `next_step_due`
- `decision_status`
- `blockers`
- `linked_contacts`
- `linked_documents`
- `linked_meetings`

This is where scoring, prioritisation, and workflow logic live.

---

## 5. Meetings and call intelligence

Every meaningful conversation should become structured memory.

### Meeting fields
- `meeting_id`
- `title`
- `date`
- `participants`
- `recording_url`
- `transcript_url`
- `summary`
- `key_pains`
- `key_goals`
- `objections`
- `buying_signals`
- `follow_up_actions`
- `linked_opportunity`

This is crucial because this is where agents derive tone, urgency, objections, and commercial truth.

---

## 6. Documents

Every customer needs a document layer.

### Document fields
- `document_id`
- `title`
- `document_type` (proposal / email draft / strategy note / one-pager / brief / contract / deck)
- `status` (draft / review / approved / sent / archived)
- `owner_agent`
- `linked_contacts`
- `linked_opportunity`
- `version`
- `created_at`
- `updated_at`
- `content`
- `delivery_status`

This makes the pod a working environment, not just a CRM wrapper.

---

## 7. Tasks and workflow

Agents need a shared operational queue.

### Task fields
- `task_id`
- `title`
- `description`
- `assigned_to` (human or agent)
- `priority`
- `status`
- `due_at`
- `linked_customer`
- `linked_contact`
- `linked_opportunity`
- `linked_document`
- `completion_notes`

This is where handoffs become reliable.

---

## 8. Agent notes

Agents should be able to leave short structured notes for one another.

### Agent note fields
- `note_id`
- `agent_name`
- `timestamp`
- `note_type` (observation / warning / recommendation / handoff)
- `content`
- `linked_entity_type`
- `linked_entity_id`

This allows a proposal agent, CRM agent, and Alex to collaborate without losing nuance.

---

## 9. Timeline

Every pod needs a clean timeline view.

### Timeline item fields
- `event_id`
- `timestamp`
- `event_type` (meeting / email / document / task / score_change / note / stage_change)
- `title`
- `summary`
- `actor`
- `linked_entity`

This is the audit trail and the narrative memory of the account.

---

## 10. Memory layers inside the pod

I would split memory into three layers.

### A. Structured memory
The database fields listed above.

### B. Narrative memory
A rolling customer narrative summarising:
- what has happened
- what matters now
- what the risks are
- what the next likely move should be

### C. Working memory
Short-lived context for active agent runs.

This gives you both precision and usable judgement.

---

## 11. Permissions model

Important rule: not every agent gets full write access.

Recommended levels:
- `read_only`
- `suggest_write`
- `approved_write`
- `full_write`

For example:
- research agent = suggest_write
- scoring agent = approved_write on score fields
- Alex = approved_write broadly
- human owner = full_write

---

## 12. Minimum viable pod for v1

If we want to start lean, build just this:

- Customer
- Company profile
- People
- Opportunities
- Meetings
- Documents
- Tasks
- Timeline

That is enough to support a useful multi-agent system.

---

## Part 2. Lovable Build Prompt

Use the following prompt as the starting point inside Lovable.

---

**PROMPT START**

Build a premium internal web application called **Series-A Mission Control**.

This is not a generic CRM. It is the front-end control layer for a network of AI agents serving Series-A customers.

## Product goal
Create a beautiful, calm, high-trust workspace where a human operator can:
- chat with the main AI agent, Alex
- view and manage customer memory pods
- see pipeline and next actions
- review drafts, proposals, and emails
- approve or reject agent-generated work
- switch between customer workspaces
- inspect timelines, meetings, documents, and tasks

The design should feel like a blend of:
- Linear
- Superhuman
- Notion
- a premium private wealth or strategy platform

The tone should be elegant, commercially sharp, and uncluttered.

## Visual direction
- dark mode first
- deep navy, slate, off-white, muted gold accents
- clean typography
- spacious layout
- soft borders and subtle shadows
- premium enterprise feel, not startup toy
- minimal visual noise

## Navigation structure
Create a left sidebar with:
- Home
- Chat with Alex
- Customers
- Pipeline
- Tasks
- Documents
- Approvals
- Agents
- Settings

## Core concept
Each customer has their own isolated **Memory Pod**.
This is the shared state layer that all agents read from and write to.

## Customer Memory Pod pages
For each customer workspace, create tabs or sections for:
- Overview
- People
- Opportunities
- Meetings
- Documents
- Tasks
- Timeline
- Agent Notes

## Customer Overview page
Show:
- company name
- status
- owner
- stage
- commercial priorities
- key pains
- current opportunities
- next actions
- recent activity
- active agents on this customer

## Chat with Alex page
Create a premium chat interface with:
- conversation thread
- message composer
- suggested quick actions
- right-hand context panel showing active customer, linked opportunity, recent docs, and memory summary
- ability to attach a document or open a proposal alongside the chat

This should feel much nicer than a normal chatbot UI.
It should feel like a command desk.

## Pipeline page
Show opportunities in both:
- board view
- table view

Include fields:
- title
- customer
- stage
- fit score
- intent score
- readiness score
- priority score
- risk flag
- next step
- due date

## Documents page
Show draft proposals, one-pagers, follow-up emails, and briefs.
Each document card should show:
- status
- owner agent
- customer
- linked opportunity
- last updated
- approval state

## Approvals page
Create a clean approval queue where a human can:
- review an email or proposal
- compare versions
- approve
- reject
- send back with comments

## Agents page
Show a list of agents with:
- name
- role
- status
- current customer
- current task
- recent output

Examples:
- Alex
- Proposal Agent
- Research Agent
- CRM Scoring Agent
- Inbox Agent
- Content Agent

## Data model to reflect in the UI
Use these entities in the design:

### Customer
- customer_id
- customer_name
- workspace_slug
- status
- owner
- primary_agent

### Company Profile
- company_name
- website
- industry
- business_model
- stage
- size
- core_offer
- icp_summary
- key_pains
- growth_objectives
- commercial_priorities

### Person
- full_name
- role
- email
- phone
- relationship_type
- importance_score

### Opportunity
- title
- stage
- value
- fit_score
- intent_score
- readiness_score
- priority_score
- risk_flag
- next_step
- next_step_due

### Meeting
- title
- date
- participants
- summary
- key_pains
- objections
- buying_signals
- follow_up_actions

### Document
- title
- document_type
- status
- owner_agent
- version
- linked_opportunity

### Task
- title
- assigned_to
- priority
- status
- due_at

### Agent Note
- agent_name
- note_type
- content
- timestamp

### Timeline Event
- event_type
- title
- summary
- actor
- timestamp

## UX priorities
- fast orientation when switching customers
- premium chat experience
- very clear next actions
- very clear approval flow
- easy movement between chat, documents, and pipeline
- no clutter
- no generic SaaS filler

## Output requested
Generate:
1. the main dashboard
2. the customer memory pod workspace
3. the premium Alex chat screen
4. the approvals queue
5. the pipeline board and table views
6. a coherent design system for the whole app

**PROMPT END**

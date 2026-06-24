# Series-A Mission Control
## Lovable Build Prompt

Prepared for Colin  
Date: 18 April 2026

This is the standalone prompt to paste into Lovable to begin designing the Series-A interface layer.

---

## Prompt

Build a premium internal web application called **Series-A Mission Control**.

This is not a generic CRM. It is the front-end control layer for a network of AI agents serving Series-A customers.

### Product goal
Create a beautiful, calm, high-trust workspace where a human operator can:
- chat with the main AI agent, Alex
- view and manage customer memory pods
- see pipeline and next actions
- review drafts, proposals, and emails
- approve or reject agent-generated work
- switch between customer workspaces
- inspect timelines, meetings, documents, and tasks

### Design references
The design should feel like a blend of:
- Linear
- Superhuman
- Notion
- a premium private wealth or strategy platform

The tone should be elegant, commercially sharp, and uncluttered.

### Visual direction
- dark mode first
- deep navy, slate, off-white, muted gold accents
- clean typography
- spacious layout
- soft borders and subtle shadows
- premium enterprise feel, not startup toy
- minimal visual noise

### Navigation structure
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

### Core concept
Each customer has their own isolated **Memory Pod**.
This is the shared state layer that all agents read from and write to.

### Customer Memory Pod pages
For each customer workspace, create tabs or sections for:
- Overview
- People
- Opportunities
- Meetings
- Documents
- Tasks
- Timeline
- Agent Notes

### Customer Overview page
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

### Chat with Alex page
Create a premium chat interface with:
- conversation thread
- message composer
- suggested quick actions
- right-hand context panel showing active customer, linked opportunity, recent docs, and memory summary
- ability to attach a document or open a proposal alongside the chat

This should feel much nicer than a normal chatbot UI.
It should feel like a command desk.

### Pipeline page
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

### Documents page
Show draft proposals, one-pagers, follow-up emails, and briefs.
Each document card should show:
- status
- owner agent
- customer
- linked opportunity
- last updated
- approval state

### Approvals page
Create a clean approval queue where a human can:
- review an email or proposal
- compare versions
- approve
- reject
- send back with comments

### Agents page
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

### Data model to reflect in the UI
Use these entities in the design:

#### Customer
- customer_id
- customer_name
- workspace_slug
- status
- owner
- primary_agent

#### Company Profile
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

#### Person
- full_name
- role
- email
- phone
- relationship_type
- importance_score

#### Opportunity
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

#### Meeting
- title
- date
- participants
- summary
- key_pains
- objections
- buying_signals
- follow_up_actions

#### Document
- title
- document_type
- status
- owner_agent
- version
- linked_opportunity

#### Task
- title
- assigned_to
- priority
- status
- due_at

#### Agent Note
- agent_name
- note_type
- content
- timestamp

#### Timeline Event
- event_type
- title
- summary
- actor
- timestamp

### UX priorities
- fast orientation when switching customers
- premium chat experience
- very clear next actions
- very clear approval flow
- easy movement between chat, documents, and pipeline
- no clutter
- no generic SaaS filler

### Output requested
Generate:
1. the main dashboard
2. the customer memory pod workspace
3. the premium Alex chat screen
4. the approvals queue
5. the pipeline board and table views
6. a coherent design system for the whole app

# HeyReach to AdvisorOS Implementation Spec, Series-A Track A

## Objective
Systemise LinkedIn outreach operations using HeyReach CLI as the temporary execution rail, while keeping the commercial logic, queueing, approvals, and reporting inside AdvisorOS.

This is a transitional operating system, not a permanent HeyReach build.

## Strategic principle
- **AdvisorOS** owns decision-making, state, rules, and reporting
- **HeyReach CLI** owns message transport, campaign reads, and approved sends
- **HubSpot** owns CRM truth, deal visibility, and human reporting

The goal is to avoid building business logic directly into HeyReach so the delivery rail can later be replaced by native LinkedIn outreach inside AdvisorOS.

---

## Why now
The current bottleneck is not campaign volume. It is reply handling and operational discipline.

Recent live audit signals already show the need for structure:
- 2 commercially relevant live campaigns: `Existing Advisors` and `Exec Transitions`
- 188 unread inbox conversations
- 20 positive replied conversations with no booked meeting yet
- 23 conversations that appear booked in HeyReach but have no clear HubSpot deal match

This means warm signal is already present. The immediate commercial job is to capture, classify, and route it properly.

---

## Scope
This spec covers Track A only:
- Existing advisors, coaches, consultants
- Transitioning executives

It does not cover:
- Founder outreach
- Legacy expert-insights or feature-your-work campaigns
- Full autonomous outbound sending
- Deep HubSpot UI extension work

---

## Operating model
Every LinkedIn conversation must move through the same operating flow:

1. Ingest conversation or campaign event
2. Normalise into AdvisorOS state
3. Classify queue and intent
4. Determine next best action
5. Draft reply or create task
6. Get Colin approval before any external send
7. Send via HeyReach CLI
8. Log state change and CRM linkage

---

## Canonical queue model
Every conversation must sit in exactly one queue at a time.

### 1. Hot
Definition: clear buying signal, meeting request, active commercial interest, or meaningful next-step intent.

Examples:
- booked a call
- asked for times
- asked to continue by email
- engaged in concrete commercial discussion

Default next action:
- route to Colin review immediately
- verify HubSpot contact and deal state
- draft reply or booking follow-up

### 2. Warm
Definition: positive and relevant, but not yet at booking or strong commercial intent.

Examples:
- interested to learn more
- open to chat in coming weeks
- positive engagement without calendar action

Default next action:
- prepare follow-up
- keep under active review
- move toward booking or clearer qualification

### 3. Nurture
Definition: relevant person, positive signal, but timing is not right or follow-up should be softer.

Examples:
- not now
- revisit later
- in transition
- busy but interested

Default next action:
- place into timed nurture logic
- no aggressive follow-up
- resurface with value, not pressure

### 4. Not fit
Definition: explicit no, poor fit, irrelevant persona, or wrong commercial profile.

Default next action:
- suppress follow-up
- optionally close politely if needed

### 5. Supplier / noise
Definition: agencies, vendors, recruiters, service sellers, spam, or low-value noise.

Default next action:
- archive or suppress
- no sales attention

---

## Intent taxonomy
Queue alone is not enough. Each conversation also needs an intent label.

Recommended intent set:
- confirmed_booked
- booking_intent
- positive_no_meeting
- timing_not_right
- objection_or_friction
- referral_or_partner
- question_or_information_request
- not_interested
- supplier_pitch
- noise

This intent model should be stable across HeyReach today and native AdvisorOS later.

---

## Minimum AdvisorOS data model
Each conversation record should store:
- `conversation_id`
- `heyreach_thread_id`
- `campaign_name`
- `campaign_track`
- `linkedin_account_id`
- `lead_name`
- `lead_company`
- `linkedin_profile_url`
- `queue`
- `intent`
- `last_inbound_at`
- `last_outbound_at`
- `last_message_excerpt`
- `needs_human_review`
- `approval_status`
- `next_best_action`
- `next_action_due_at`
- `hubspot_contact_id` if matched
- `hubspot_deal_id` if matched
- `crm_match_status`
- `owner`
- `source_campaign_state`
- `tags`

This is the minimum viable state layer.

---

## Required HeyReach tags
Standardise tags so live operations are consistent even before deeper automation.

### Track tags
- Track A - Existing Advisors
- Track A - Exec Transitions

### Queue tags
- Queue - Hot
- Queue - Warm
- Queue - Nurture
- Queue - Not Fit
- Queue - Supplier Noise

### Intent tags
- Intent - Confirmed Booked
- Intent - Booking Intent
- Intent - Positive No Meeting
- Intent - Timing Not Right
- Intent - Objection
- Intent - Question
- Intent - Not Interested

### Control tags
- Needs Review
- Approved to Send
- Sent via Alex Workflow
- CRM Match Missing
- CRM Match Confirmed
- Do Not Contact

---

## Core jobs to build first
These jobs should be implemented in AdvisorOS around HeyReach CLI.

## Job 1. Campaign snapshot
Purpose: create a clean daily snapshot of live campaign health.

Inputs:
- campaign list
- campaign status
- lead counts by state
- failures
- reply counts

Outputs:
- one daily health record per live campaign
- one summary view for Colin

Questions answered:
- which campaigns are live
- where replies are stacking up
- where failures are occurring
- where we need commercial attention

---

## Job 2. Inbox sync and normalisation
Purpose: pull unread and active conversations from HeyReach and normalise them into AdvisorOS records.

Inputs:
- unread inbox threads
- latest message
- lead profile
- campaign association
- account identity
- existing tags

Outputs:
- canonical conversation objects
- deduplicated by thread
- last-message-first queue

Rules:
- exclude legacy non-Track-A campaigns where instructed
- preserve thread history or at least latest few messages
- do not rely on HeyReach tags as the sole source of truth

---

## Job 3. Conversation classifier
Purpose: classify each conversation into queue + intent.

Inputs:
- latest inbound message
- prior thread context
- campaign type
- existing tags
- known CRM context if available

Outputs:
- queue
- intent
- confidence score
- recommended next action

Rules:
- supplier messages should be filtered aggressively
- any booking language should escalate above normal warm handling
- explicit no or unsubscribe should suppress future messaging

---

## Job 4. CRM cross-reference
Purpose: match each relevant conversation to HubSpot contact and deal state.

Inputs:
- lead name
- company
- email if available
- LinkedIn profile URL where useful

Outputs:
- matched contact
- matched open deal if one exists
- CRM gap flag if no clear match exists

Priority use case:
- recover the already surfaced booked-but-no-clear-HubSpot cases

---

## Job 5. Approval queue generator
Purpose: create a review queue for Colin before any external reply is sent.

Inputs:
- classified conversation
- recommended next action
- draft reply
- CRM context

Outputs:
- compact approval card containing:
  - lead
  - campaign
  - queue
  - intent
  - reason for recommendation
  - exact outbound draft

Rule:
- no external send without Colin sign-off

---

## Job 6. Approved reply sender
Purpose: dispatch only approved responses through HeyReach CLI.

Inputs:
- approved draft
- thread id
- send instruction

Outputs:
- sent message confirmation
- updated last outbound timestamp
- tag and state update

Rules:
- halt automation if thread changed since approval
- log what was sent
- stop any nurture logic on inbound reply

---

## Job 7. Nurture router
Purpose: move relevant non-hot leads into the right nurture path.

Three nurture lanes should exist:
- Booking Intent Recovery
- Positive No Meeting
- Timing Not Right

Entry and exit rules should match the existing nurture plan already written on 2026-04-23.

---

## Job 8. Daily commercial summary
Purpose: give Colin one concise operating summary.

Include:
- unread count
- new Hot conversations
- new Warm conversations
- new Nurture candidates
- booked-but-missing-CRM cases
- messages awaiting approval
- campaign issues or account warnings

---

## Decision rules
### Escalate to Hot when:
- lead confirms meeting booked
- lead asks for times
- lead provides email for follow-up
- lead asks a serious buying question
- lead references existing problem that our offer solves directly

### Route to Warm when:
- lead is engaged but vague
- lead is curious but not calendar-ready
- lead responds positively without a concrete next step

### Route to Nurture when:
- timing is delayed
- they are in transition
- they are open later but not now

### Route to Not fit when:
- clear opt-out
- no interest
- unsuitable persona

### Route to Supplier / noise when:
- agency pitch
- software pitch
- outsourced service seller
- irrelevant promotional outreach

---

## Daily operating cadence
### Morning
- refresh campaign snapshot
- sync unread inbox
- classify new conversations
- surface Hot queue first
- surface CRM gaps second
- surface Warm follow-up opportunities third

### Midday
- prepare approval drafts
- reconcile HubSpot for newly booked or high-intent cases

### End of day
- update queue state
- ensure every unread relevant thread has a next action
- produce daily summary

---

## Weekly operating cadence
- review queue volumes by type
- review conversion from reply to meeting
- review nurture performance
- review supplier/noise percentage
- review CRM gap count
- tighten playbooks and prompts based on real outcomes

---

## Suggested rollout
## Phase 1. Control and visibility, immediate
Goal: know what is happening.

Build:
- campaign snapshot
- inbox sync
- manual queue review screen or report
- queue and intent taxonomy
- tag standardisation

Success condition:
- every relevant unread thread lands in a known queue

## Phase 2. Semi-automation, next
Goal: reduce manual triage load.

Build:
- classifier
- CRM cross-reference
- approval queue
- draft reply generation

Success condition:
- Colin sees only commercially important replies and approved drafts

## Phase 3. Managed execution
Goal: make the system operationally reliable.

Build:
- approved send job
- nurture routing
- daily summary automation
- account/campaign alerts

Success condition:
- reply handling becomes a disciplined operating rhythm, not a manual chase

## Phase 4. Rail replacement readiness
Goal: prepare for native AdvisorOS outreach.

Build:
- abstract channel adapter interface
- keep queue, intent, approval, and CRM logic channel-agnostic

Success condition:
- HeyReach can be swapped without rethinking the commercial logic

---

## What not to build yet
Do not start with:
- heavy HubSpot app extensions
- full autonomy for outbound replies
- complex lead scoring models inside HeyReach
- perfect reporting across every historical campaign
- broad founder or Track B expansion

The fast win is disciplined reply operations.

---

## Immediate execution priorities
Based on the current audit, the first practical priorities are:

1. Build the unread reply triage layer
2. Recover the 23 booked-but-no-clear-HubSpot conversations
3. Work the 20 positive-no-meeting conversations into structured follow-up or nurture
4. Separate supplier noise from real commercial replies
5. Produce a daily operating dashboard for the two live Track A campaigns

---

## Success metrics
Track these weekly:
- unread relevant conversations
- Hot queue response time
- reply-to-meeting conversion
- booking-intent-to-booked conversion
- nurture reactivation rate
- booked-but-no-CRM gap count
- supplier/noise filtering accuracy
- number of drafts awaiting approval

---

## Recommendation
Proceed by building the control layer around HeyReach now, not by custom-building directly inside HubSpot.

The commercially right sequence is:
- stabilise LinkedIn reply operations
- capture warm signal consistently
- log CRM truth cleanly
- keep the logic in AdvisorOS
- replace the HeyReach rail later when native LinkedIn outreach is ready

That gives Series-A immediate operating leverage without creating future migration pain.

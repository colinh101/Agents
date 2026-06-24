# Series-A Customer Success Playbook v1

Date: 30 April 2026
Owner: Colin
Status: v1 live, revised with HubSpot touchpoint map

## 1. Purpose

The purpose of Customer Success at Series-A is to move a client from Delivery to first visible commercial win with speed, clarity, and control.

This is not a support function. It is an onboarding and activation function.

The standard is simple. Once a client has paid, they should immediately feel that we know exactly what happens next, who owns it, and where progress lives.

## 2. Operating Principle

HubSpot is the control tower.

It holds stage, status, dates, risk, actions, ownership, and key meeting intelligence.

Fractional Cloud, Business Build, Fireflies, and the customer-facing assets hold the richer execution layer.

We should not try to make HubSpot the build environment itself.

## 3. Start Trigger

Customer Success begins the moment a deal is moved to Delivery.

Closed Won remains the commercial and reporting marker. Delivery is the operational trigger for onboarding.

## 4. Ownership

Each customer has one named owner.

For v1, the owner is Colin.

Alex runs orchestration: workflow logic, reminders, documentation, summaries, risk tracking, and internal follow-up discipline.

## 5. Preconditions to Start Build

Build does not begin until the following are received:

- Client CV
- Client LinkedIn profile

These are the minimum raw materials required to run Business Build before the first kickoff.

## 6. First Customer Outcome

The first visible win is this:

Within 7 to 14 days, the client should have website and messaging direction in place, with Business Build basically complete.

The emotional standard matters just as much as the artefacts.

The client should never be left wondering what is happening, who is doing what, or what they need to do next.

## 7. System of Record by Layer

### HubSpot
HubSpot holds:
- deal stage
- customer success stage
- LAUNCH phase
- onboarding dates
- input-received flags
- kickoff status
- risk flags
- next customer action
- next Series-A action
- key meeting summary and next steps
- links out to Business Build, customer brain, and client dashboard

### Fractional Cloud
Fractional Cloud should hold:
- meeting booking routes
- phase progression experience
- customer-facing navigation
- client dashboard layer

### Business Build
Business Build should hold:
- editable strategic build output
- positioning
- offer design
- messaging
- authority structure
- customer-specific working draft

### Fireflies / transcript engine
This layer should hold and process:
- meeting transcripts
- summaries
- decisions
- next steps
- refinements that need writing back to Business Build and HubSpot

## 8. Customer Success Motion, with HubSpot touchpoints

### Touchpoint 1. Deal moves to Delivery
This is the entry point into Customer Success.

**HubSpot location**
- Sales Pipeline
- Deal stage: `1812219068` (`Delivery`)

**HubSpot workflow**
- `CS | Delivery -> onboarding start`
- Workflow ID: `4173026526`
- Status: Live and enabled

**HubSpot fields updated automatically**
- `customer_success_stage` = `welcome_sent`
- `launch_phase` = `liberate`
- `onboarding_risk_flag` = `none`
- `next_customer_action` = `Send CV, LinkedIn profile, and complete intake form`
- `next_series_a_action` = `Prepare Business Build and send kickoff booking route`

**Internal touchpoint created in HubSpot**
- Task for Colin to review the client in Delivery and start onboarding

### Touchpoint 2. Welcome and input request
This is the first client-facing post-sale touch.

**HubSpot location**
- Same deal record
- `customer_success_stage` should remain `welcome_sent` until inputs are missing or kickoff gets booked
- `next_customer_action` and `next_series_a_action` are the live control fields

**Current status**
- Control fields are live in HubSpot
- Email templates exist in the Google Sheet
- Email sending is not yet wired directly into HubSpot workflows

### Touchpoint 3. CV, LinkedIn, and intake collection
This is the build-readiness gate.

**HubSpot location**
- Deal properties:
  - `cv_received`
  - `linkedin_received`
  - `intake_form_received`

**Meaning**
- These three booleans are the operational readiness check for build start

**Current status**
- Fields are live in HubSpot
- Team can update them manually now
- Missing-input workflows watch these fields automatically

### Touchpoint 4. Inputs missing after 48 hours
If core onboarding inputs are still missing 48 hours after the deal entered Delivery, the deal is pushed into an awaiting-inputs state.

**HubSpot workflow**
- `CS | Missing inputs chase after 48h`
- Workflow ID: `4173074659`
- Status: Live and enabled

**HubSpot logic**
- Enrols when the client is still in the early onboarding state and one or more of the three core inputs remain false 48 hours after the deal entered Delivery

**HubSpot fields updated automatically**
- `customer_success_stage` = `awaiting_inputs`
- `onboarding_risk_flag` = `amber`
- `onboarding_risk_reason` = `Core onboarding inputs still missing after 48 hours`
- `next_customer_action` = `Send outstanding onboarding inputs`
- `next_series_a_action` = `Follow up personally if no response`

**Internal touchpoint created in HubSpot**
- Colin follow-up task to chase missing inputs

### Touchpoint 5. Inputs still missing after 96 hours
If inputs are still missing 96 hours after the deal entered Delivery, the build is blocked and the deal must be treated as operationally at risk.

**HubSpot workflow**
- `CS | Missing inputs escalation after 96h`
- Workflow ID: `4173026538`
- Status: Live and enabled

**HubSpot fields updated automatically**
- `onboarding_risk_flag` = `red`
- `onboarding_risk_reason` = `Build blocked because onboarding inputs are still missing after 96 hours`
- `next_customer_action` = `Send all outstanding onboarding inputs immediately`
- `next_series_a_action` = `Urgently chase missing onboarding inputs and unblock build`

**Internal touchpoint created in HubSpot**
- Urgent Colin task

### Touchpoint 6. Business Build starts
This is the point where the internal build work is underway.

**HubSpot location**
- Deal property: `business_build_started`

**Current status**
- Property exists in HubSpot
- Not yet automated
- Should be turned on manually when the internal build begins

### Touchpoint 7. Business Build ready for review
This is when the client has something real to review before kickoff.

**HubSpot location**
- Deal property: `business_build_ready_for_review`
- Deal property: `business_build_link`

**Current status**
- Fields exist in HubSpot
- Workflow is not yet live

**Intended behaviour**
- Move `customer_success_stage` to `awaiting_client_review`
- send review note
- create follow-up task to lock kickoff timing

### Touchpoint 8. Kickoff booked
This is the commitment point into the first live session.

**HubSpot location**
- Deal property: `kickoff_booked`
- Deal property: `kickoff_date`

**HubSpot workflow**
- `CS | Kickoff booked`
- Workflow ID: `4172822762`
- Status: Live and enabled

**HubSpot fields updated automatically**
- `customer_success_stage` = `kickoff_booked`
- `next_customer_action` = `Attend kickoff and review Business Build`
- `next_series_a_action` = `Prepare kickoff agenda and review draft Business Build`

**Internal touchpoint created in HubSpot**
- Kickoff prep task for Colin

**Important note**
- The workflow reacts to `kickoff_booked = true`
- `kickoff_date` still needs to be written by the booking process or by the team manually

### Touchpoint 9. Kickoff completed
This is the handover from onboarding setup into active delivery.

**HubSpot location**
- Deal property: `kickoff_completed`

**HubSpot workflow**
- `CS | Kickoff completed`
- Workflow ID: `4172759234`
- Status: Live and enabled

**HubSpot fields updated automatically**
- `customer_success_stage` = `kickoff_complete`
- `onboarding_risk_flag` = `none`
- `onboarding_risk_reason` = blank
- `next_customer_action` = `Review kickoff summary and complete agreed actions`
- `next_series_a_action` = `Execute agreed post-kickoff actions`

**Internal touchpoint created in HubSpot**
- Follow-up task to move into the next delivery phase

### Touchpoint 10. Post-kickoff meeting intelligence
This is where the system becomes progressively smarter.

**HubSpot location**
- `last_meeting_summary`
- `last_meeting_next_steps`
- `next_customer_action`
- `next_series_a_action`
- `fireflies_notes_synced`

**Current status**
- Fields exist in HubSpot
- Transcript sync is not yet implemented

**Intended behaviour**
- Fireflies transcript engine writes meeting summary, decisions, and next steps back into the deal record
- key insights also feed back into Business Build

## 9. LAUNCH phase mapping inside HubSpot

The onboarding and delivery journey should also be visible through `launch_phase`.

Current v1 approach:
- `liberate` is set automatically at onboarding start
- later phases should be advanced as the engagement moves through the LAUNCH model

Recommended phase progression:
- `liberate` when onboarding starts
- `architect` once Business Build is underway
- `uncover` once ICP, offer, and pricing logic are locked
- `navigate` once stack, workflows, and infrastructure are set
- `catalyse` once content and outreach foundations are live
- `harness` once leverage and operating rhythm are established

### Live LAUNCH phase booking routes

Verified live on 2 May 2026:
- `liberate` / Lay the Foundation: `https://meetings.series-a.co/meetings/series-a/launch-lay-the-foundation-session-1`
- `architect` / Acquire First Clients: `https://meetings.series-a.co/meetings/series-a/launch-acquirefirstclients`
- `uncover` / Unlock Repeatability: `https://meetings.series-a.co/meetings/series-a/launch-unlockrepeatability`
- `navigate` / Niche Down: `https://meetings.series-a.co/meetings/series-a/launch-nichedown`
- `catalyse` / Compound Authority: `https://meetings.series-a.co/meetings/series-a/launch-compoundauthority`
- `harness` / Hand Off & Scale: `https://meetings.series-a.co/meetings/series-a/launch-handoffandscale`

## 10. Recommended kickoff structure

The kickoff should happen after the client has something concrete to react to.

Recommended structure:

### Part 1. Commercial reset
- reconfirm commercial outcome
- reconfirm ICP
- reconfirm offer and promise
- reconfirm revenue priorities

### Part 2. Review of Business Build
- positioning
- offer design
- messaging
- authority themes
- what is right
- what needs tightening

### Part 3. Operating decisions
- immediate build priorities
- access requirements
- meeting cadence
- phase one build priorities

### Part 4. Locked next steps
- client actions
- Series-A actions
- next meeting date
- definition of the first visible win

## 11. What is already implemented in HubSpot

### Live property architecture
The `customer_success` property group is live on deals and contacts.

Key live deal properties include:
- `customer_success_stage`
- `launch_phase`
- `onboarding_start_date`
- `first_visible_win_target_date`
- `cv_received`
- `linkedin_received`
- `intake_form_received`
- `business_build_started`
- `business_build_ready_for_review`
- `business_build_reviewed`
- `kickoff_booked`
- `kickoff_date`
- `kickoff_completed`
- `fireflies_notes_synced`
- `last_meeting_summary`
- `last_meeting_next_steps`
- `next_customer_action`
- `next_series_a_action`
- `onboarding_risk_flag`
- `onboarding_risk_reason`
- `business_build_link`
- `customer_brain_link`
- `client_dashboard_link`

### Live workflow layer
The following workflows are live and enabled:
- `4173026526` `CS | Delivery -> onboarding start`
- `4173074659` `CS | Missing inputs chase after 48h`
- `4173026538` `CS | Missing inputs escalation after 96h`
- `4172822762` `CS | Kickoff booked`
- `4172759234` `CS | Kickoff completed`

## 12. What still needs implementing

The core control tower is now in place, but the operating system is not complete yet.

### A. Welcome and chase emails need wiring into the motion
Currently the templates exist, but they are not yet being sent automatically from the workflow layer.

Still needed:
- welcome email dispatch
- input request email dispatch
- missing-input chase email dispatch
- Business Build review email dispatch
- kickoff confirmation email dispatch
- kickoff summary email dispatch
- week-one progress email dispatch

### B. Date automation is still incomplete
The workflows currently manage stage, risk, and tasks, but not all date fields are being stamped automatically.

Still needed:
- auto-write `onboarding_start_date`
- auto-write `first_visible_win_target_date`
- reliable capture of `kickoff_date`

### C. Business Build review workflow is not live yet
This is the obvious next workflow gap.

Still needed:
- trigger on `business_build_ready_for_review = true`
- set `customer_success_stage` to awaiting client review
- create review follow-up task
- point the client to `business_build_link`

### D. Fireflies transcript sync is not live yet
This is the key intelligence loop still missing.

Still needed:
- transcript ingestion route
- write-back to HubSpot notes fields
- refresh `next_customer_action` and `next_series_a_action`
- feed summary and refinements back into Business Build

### E. Client links need to be populated operationally
The properties exist, but the linked assets still need their production route.

Still needed:
- `business_build_link`
- `customer_brain_link`
- `client_dashboard_link`

### F. Phase progression rules need formalising
Only the opening `liberate` state is currently set automatically.

Still needed:
- agreed rules for when `launch_phase` advances from one phase to the next
- matching internal tasks or alerts when phase changes happen

### G. Internal operating checklist and test pass
The workflows are live, but the human operating layer still needs one clean pass.

Still needed:
- one internal dummy deal walkthrough end to end
- checklist for who flips which fields when
- confirmation of what Josh, Francis, Colin, and Alex each own at each step

## 13. Immediate implementation order from here

Recommended next build order:

1. Wire the welcome and input request emails into the onboarding start motion
2. Add the Business Build ready-for-review workflow
3. Define how `kickoff_date` is written into HubSpot from the booking layer
4. Build the Fireflies write-back route into HubSpot and Business Build
5. Decide phase-change rules for `launch_phase`
6. Run one full internal test on a dummy or controlled live deal

## 14. Working rule for v1

Do not create a separate Customer Success agent yet.

Alex should continue running the orchestration layer until we have enough live onboarding volume to justify a dedicated split.

Right now the priority is not more structure. It is disciplined execution.

## 15. Summary

The good news is that the HubSpot control tower is now real.

We have live fields, live workflows, live risk logic, and live internal task creation for the most important opening touchpoints.

What remains is the outer communication layer, the Business Build review step, and the transcript intelligence loop.

Once those are in place, Customer Success stops being a loose handoff and becomes a proper post-sale operating system.

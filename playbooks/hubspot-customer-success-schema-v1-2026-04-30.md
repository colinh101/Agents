# HubSpot Customer Success Schema v1

Date: 30 April 2026
Owner: Colin
Status: Drafted for implementation

## Purpose

Use HubSpot as the control tower for post-sale onboarding, while Business Build, the editable customer brain, and transcript processing remain in Fractional Cloud and related systems.

## Recommended v1 model

Keep the existing sales deal in the current sales pipeline.
Do not create a second onboarding pipeline yet.
Use custom deal properties plus workflows first.

## Deal properties

| Object | Group | Label | Internal name | Type | Options / format | Purpose |
|---|---|---|---|---|---|---|
| Deal | Customer Success | Customer Success Stage | customer_success_stage | Enumeration | Not Started; Welcome Sent; Awaiting Inputs; Business Build In Progress; Awaiting Client Review; Kickoff Booked; Kickoff Complete; Build Active; Awaiting Client Action; At Risk; Operational | Main post-sale operating stage |
| Deal | Customer Success | LAUNCH Phase | launch_phase | Enumeration | L Liberate; A Architect; U Uncover; N Navigate; C Catalyse; H Harness | Phase tracking |
| Deal | Customer Success | Onboarding Start Date | onboarding_start_date | Date picker | YYYY-MM-DD | Date Delivery workflow starts |
| Deal | Customer Success | First Visible Win Target Date | first_visible_win_target_date | Date picker | YYYY-MM-DD | 7 to 14 day target |
| Deal | Customer Success | First Visible Win Achieved | first_visible_win_achieved | Boolean checkbox | Yes / No | Milestone check |
| Deal | Customer Success | CV Received | cv_received | Boolean checkbox | Yes / No | Build precondition |
| Deal | Customer Success | LinkedIn Received | linkedin_received | Boolean checkbox | Yes / No | Build precondition |
| Deal | Customer Success | Intake Form Received | intake_form_received | Boolean checkbox | Yes / No | Build precondition |
| Deal | Customer Success | Business Build Started | business_build_started | Boolean checkbox | Yes / No | Internal progress |
| Deal | Customer Success | Business Build Ready for Review | business_build_ready_for_review | Boolean checkbox | Yes / No | Client review trigger |
| Deal | Customer Success | Business Build Reviewed | business_build_reviewed | Boolean checkbox | Yes / No | Kickoff readiness |
| Deal | Customer Success | Kickoff Booked | kickoff_booked | Boolean checkbox | Yes / No | Scheduling status |
| Deal | Customer Success | Kickoff Date | kickoff_date | Date picker | YYYY-MM-DD | First live meeting date |
| Deal | Customer Success | Kickoff Completed | kickoff_completed | Boolean checkbox | Yes / No | Meeting completion |
| Deal | Customer Success | Fireflies Notes Synced | fireflies_notes_synced | Boolean checkbox | Yes / No | Transcript sync status |
| Deal | Customer Success | Last Meeting Summary | last_meeting_summary | Multi-line text | Free text | Meeting intelligence |
| Deal | Customer Success | Last Meeting Next Steps | last_meeting_next_steps | Multi-line text | Free text | Action record |
| Deal | Customer Success | Next Customer Action | next_customer_action | Multi-line text | Free text | What client owes |
| Deal | Customer Success | Next Series-A Action | next_series_a_action | Multi-line text | Free text | What team owes |
| Deal | Customer Success | Onboarding Risk Flag | onboarding_risk_flag | Enumeration | None; Amber; Red | Escalation signal |
| Deal | Customer Success | Onboarding Risk Reason | onboarding_risk_reason | Multi-line text | Free text | Why flagged |
| Deal | Customer Success | Business Build Link | business_build_link | Single-line text | URL | Link to editable Business Build |
| Deal | Customer Success | Customer Brain Link | customer_brain_link | Single-line text | URL | Link to customer brain |
| Deal | Customer Success | Client Dashboard Link | client_dashboard_link | Single-line text | URL | Link to customer-facing view |

## Contact properties

| Object | Group | Label | Internal name | Type | Options / format | Purpose |
|---|---|---|---|---|---|---|
| Contact | Customer Success | Client LinkedIn URL | client_linkedin_url | Single-line text | URL | Primary LinkedIn profile |
| Contact | Customer Success | Client CV URL | client_cv_url | Single-line text | URL | Uploaded CV link |
| Contact | Customer Success | Primary Delivery Contact | primary_delivery_contact | Boolean checkbox | Yes / No | Delivery owner on client side |

## Workflow logic

### Workflow 1. Delivery trigger
Trigger: Deal moves to Delivery.

Actions:
1. Set onboarding_start_date to today.
2. Set customer_success_stage to Welcome Sent.
3. Set launch_phase to L Liberate.
4. Set first_visible_win_target_date to Delivery date plus 10 days.
5. Create task for Colin.
6. Send Welcome Email.
7. Send Intake / CV / LinkedIn request.
8. If kickoff link is available, send booking CTA.

### Workflow 2. Missing inputs chase
Trigger: 48 hours after the deal enters Delivery.
Condition: CV Received = No or LinkedIn Received = No or Intake Form Received = No.

Actions:
1. Set customer_success_stage to Awaiting Inputs.
2. Create follow-up task.
3. Send Inputs Chase Email.
4. If still missing after further delay, set onboarding_risk_flag to Amber.

### Workflow 3. Business Build ready for review
Trigger: Business Build Ready for Review = Yes.

Actions:
1. Set customer_success_stage to Awaiting Client Review.
2. Send Business Build Review Email.
3. Create task to confirm kickoff date.

### Workflow 4. Kickoff booked
Trigger: Kickoff Booked = Yes.

Actions:
1. Set customer_success_stage to Kickoff Booked.
2. Write kickoff_date.
3. Create prep task.
4. Send Kickoff Confirmation / prep reminder if needed.

### Workflow 5. Kickoff completed
Trigger: Kickoff Completed = Yes.

Actions:
1. Set customer_success_stage to Kickoff Complete.
2. Set next_customer_action and next_series_a_action.
3. Send Kickoff Summary Email.
4. Create next phase task.

### Workflow 6. Weekly risk check
Trigger: Daily or weekday scheduled workflow.

Conditions for Amber or Red:
- No kickoff booked within 48 hours
- No CV or LinkedIn received
- Business Build not reviewed
- No next steps captured after meeting
- Client unclear on what happens next

Actions:
1. Update onboarding_risk_flag.
2. Create internal task.
3. Escalate to Colin if Red.

### Workflow 7. Fireflies sync
Trigger: New transcript available.

Actions:
1. Parse transcript summary.
2. Write last_meeting_summary.
3. Write last_meeting_next_steps.
4. Update fireflies_notes_synced to Yes.
5. Refresh next_customer_action and next_series_a_action.

## Email set for v1

### Email 1. Welcome and next steps
Trigger: Closed Won / Paid same day.
Goal: Welcome, reassure, request CV and LinkedIn, ask for kickoff booking and intake completion.

### Email 2. Inputs chase
Trigger: Missing inputs after 48 hours.
Goal: Remove friction, get CV, LinkedIn, intake, maintain momentum.

### Email 3. Business Build ready for review
Trigger: Business Build draft prepared.
Goal: Ask client to review and refine before kickoff.

### Email 4. Kickoff summary and locked actions
Trigger: Kickoff completed.
Goal: Confirm what was agreed, what happens next, and who owns what.

### Email 5. Week one progress update
Trigger: Around day 7.
Goal: Show visible momentum and reduce uncertainty.

## Implementation note

v1 should be implemented first as schema plus workflow spec.
Do not try to turn HubSpot into the editable Business Build itself.
HubSpot should track status, risk, dates, actions, and meeting intelligence, while the richer operational artefacts remain in Fractional Cloud and sync back in.

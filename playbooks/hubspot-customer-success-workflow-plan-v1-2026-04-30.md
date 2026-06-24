# HubSpot Customer Success Workflow Plan v1

Date: 30 April 2026
Owner: Colin
Prepared by: Alex Mercer
Status: Implemented live on 1 May 2026, revised to use Delivery as the onboarding trigger

## What is already live

The `customer_success` property group is already live on both deals and contacts.
The full v1 field set is already created in HubSpot.

## Live status

The HubSpot workflow API is now reachable and the core v1 workflow layer is live.

On 1 May 2026 I updated the onboarding chain so Customer Success starts when the deal moves to Delivery, while Closed Won remains the commercial reporting stage.

Live workflow IDs:
- `4173026526` `CS | Delivery -> onboarding start`
- `4173074659` `CS | Missing inputs chase after 48h`
- `4173026538` `CS | Missing inputs escalation after 96h`
- `4172822762` `CS | Kickoff booked`
- `4172759234` `CS | Kickoff completed`

The 48-hour and 96-hour chase workflows are now anchored to the HubSpot system property `hs_v2_date_entered_1812219068`, which is the Delivery stage entry date.

## Live workflow logic

### 1) CS | Delivery -> onboarding start

Enrollment:
- Deal stage becomes `1812219068` (`Delivery`)

Immediate actions:
- Set `customer_success_stage` = `welcome_sent`
- Set `launch_phase` = `liberate`
- Set `onboarding_risk_flag` = `none`
- Set `next_customer_action` = `Send CV, LinkedIn profile, and complete intake form`
- Set `next_series_a_action` = `Prepare Business Build and send kickoff booking route`
- Create internal task for Colin: review the client in Delivery and start onboarding

Recommended email and operational layer:
- Welcome email
- Input request email
- Kickoff booking CTA

### 2) CS | Missing inputs chase

Enrollment:
- 48 hours after the deal enters Delivery
- AND any of these remain false: `cv_received`, `linkedin_received`, `intake_form_received`

Actions:
- Set `customer_success_stage` = `awaiting_inputs`
- Set `onboarding_risk_flag` = `amber`
- Set `onboarding_risk_reason` = `Core onboarding inputs still missing after 48 hours`
- Set `next_customer_action` = `Send outstanding onboarding inputs`
- Set `next_series_a_action` = `Follow up personally if no response`
- Create Colin task to chase inputs

Second branch after a further 48 hours if still missing:
- Keep `customer_success_stage` = `awaiting_inputs`
- Escalate `onboarding_risk_flag` = `red`
- Update `onboarding_risk_reason` = `Build blocked because onboarding inputs are still missing after 96 hours`
- Create Colin escalation task

### 3) CS | Kickoff booked / completed

Part A, booked

Enrollment:
- `kickoff_booked` becomes true

Actions:
- Set `customer_success_stage` = `kickoff_booked`
- Set `next_customer_action` = `Attend kickoff and review Business Build`
- Set `next_series_a_action` = `Prepare kickoff agenda and review draft Business Build`
- Create prep task for Colin

Part B, completed

Enrollment:
- `kickoff_completed` becomes true

Actions:
- Set `customer_success_stage` = `kickoff_complete`
- Clear `onboarding_risk_flag` back to `none`
- Clear `onboarding_risk_reason`
- Set `next_customer_action` = `Review kickoff summary and complete agreed actions`
- Set `next_series_a_action` = `Execute agreed post-kickoff actions`
- Create follow-up task for next phase

## Layer to add after the first three

### 4) CS | Business Build ready for review
- Trigger on `business_build_ready_for_review = true`
- Move stage to `Awaiting Client Review`
- Create review follow-up task

### 5) CS | Fireflies meeting sync
- Best handled once transcript ingestion route exists
- Write back into:
  - `last_meeting_summary`
  - `last_meeting_next_steps`
  - `next_customer_action`
  - `next_series_a_action`
  - `fireflies_notes_synced`

## Recommended next implementation order

1. Test the Delivery trigger on one internal dummy deal
2. Add Business Build review workflow
3. Add Fireflies sync once transcript route is defined

## Operational note

HubSpot should remain the control tower, not the full onboarding machine.
The richer execution layer should stay in Fractional Cloud / Business Build / Fireflies and sync key state back into CRM.

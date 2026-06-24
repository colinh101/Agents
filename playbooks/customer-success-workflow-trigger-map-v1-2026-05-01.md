# Series-A Customer Success Workflow Trigger Map v1

Date: 1 May 2026
Owner: David
Status: Live-verified against the active HubSpot workflow layer on 2 May 2026

## Purpose

This document maps each customer-success interaction to the HubSpot trigger, workflow, property state, owner, and intended operational outcome.

## Working note

This map has now been re-checked against the live HubSpot workflow layer after HubSpot access was restored on 2 May 2026. The workflow IDs, names, stage anchor, and key trigger logic below were confirmed live.

## Trigger map

| Interaction | Trigger type | HubSpot trigger | Workflow / property anchor | Workflow ID | Primary owner | Intended result |
|---|---|---|---|---|---|---|
| Delivery entered | Stage change | Deal stage becomes `Delivery` | `dealstage = 1812219068` | `4173026526` | David | Start onboarding immediately |
| Welcome and next steps | Workflow-driven | Same moment as Delivery entry | `customer_success_stage = welcome_sent` | `4173026526` | David | Confirm ownership, request CV, LinkedIn, intake |
| Input collection tracking | Property-driven | Client sends materials | `cv_received`, `linkedin_received`, `intake_form_received` | n/a | David | Show whether build can begin |
| 48-hour inputs chase | Time + condition | 48 hours after Delivery entry and any required input still missing | `hs_v2_date_entered_1812219068` plus missing-input booleans | `4173074659` | David | Move to `awaiting_inputs`, flag amber risk, chase politely |
| 96-hour escalation | Time + condition | 96 hours after Delivery entry and inputs still missing | Same Delivery-entry anchor plus missing-input booleans | `4173026538` | David, escalate to Colin if needed | Flag red risk and unblock immediately |
| Business Build starts | Property-driven | Internal build begins | `business_build_started = true` | n/a | David | Mark active internal production |
| Business Build ready for review | Property-driven | Draft is ready for client review | `business_build_ready_for_review = true` | To be added | David | Move client into review state and prep kickoff |
| Business Build review note | Message driven by property | Sent when review-ready property flips true | `business_build_ready_for_review`, `business_build_link` | To be added | David | Get client aligned before kickoff |
| Kickoff booked | Property-driven | Booking confirmed | `kickoff_booked = true` and `kickoff_date` | `4172822762` | David | Confirm session and prepare properly |
| Kickoff confirmation | Workflow or manual send | Same moment as kickoff booked | `kickoff_booked`, `kickoff_date` | `4172822762` | David | Reduce ambiguity before meeting |
| Kickoff completed | Property-driven | Meeting completed | `kickoff_completed = true` | `4172759234` | David | Move into active delivery with clear next steps |
| Same-day kickoff summary | Workflow or manual send | Same day as kickoff completion | `kickoff_completed`, `last_meeting_summary`, `last_meeting_next_steps` | `4172759234` plus transcript writeback | David | Confirm decisions and ownership |
| Weekly progress update | Cadence-driven | Weekly account review cadence | `customer_success_stage`, `launch_phase`, `next_customer_action`, `next_series_a_action`, `onboarding_risk_flag` | Recommended next layer | David | Maintain confidence and visible momentum |
| Phase-complete summary | Milestone-driven | LAUNCH phase changes materially | `launch_phase` progression | Recommended next layer | David | Mark progress and frame next phase |
| Risk reset note | Risk-driven | Account health turns amber or red, or momentum stalls | `onboarding_risk_flag`, `onboarding_risk_reason` | Existing risk properties, future workflow layer | David first, Colin if strategic | Recover momentum before trust drops |
| Sprint-close review invitation | Milestone-driven | Approaching end of sprint | sprint timing plus account progress review | Recommended next layer | David with Colin | Prepare renewal, expansion, or next phase decision |

## Property spine for customer success

These are the key properties that should drive the model:

- `customer_success_stage`
- `launch_phase`
- `onboarding_start_date`
- `first_visible_win_target_date`
- `first_visible_win_achieved`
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

## What is already live

Live-verified workflow layer as of 2 May 2026:

- `4173026526` `CS | Delivery -> onboarding start`
- `4173074659` `CS | Missing inputs chase after 48h`
- `4173026538` `CS | Missing inputs escalation after 96h`
- `4172822762` `CS | Kickoff booked`
- `4172759234` `CS | Kickoff completed`

## Live verification notes

Fresh live HubSpot check confirmed the following:

- `4173026526` is enabled and still triggers from deal stage `1812219068` (`Delivery`)
- `4173074659` is enabled and still uses `hs_v2_date_entered_1812219068` as the 48-hour timing anchor
- `4173026538` is enabled and still uses `hs_v2_date_entered_1812219068` as the 96-hour timing anchor
- `4172822762` is enabled and still triggers from `kickoff_booked = true`
- `4172759234` is enabled and still triggers from `kickoff_completed = true`

## Next workflow to add

The next missing automation layer should be:

### `CS | Business Build ready for review`

Recommended trigger:
- `business_build_ready_for_review = true`

Recommended actions:
- set `customer_success_stage = awaiting_client_review`
- set `next_customer_action = Review Business Build and send comments`
- set `next_series_a_action = Confirm review feedback and lock kickoff`
- send review note
- create follow-up task if no response

## Recommended operating rule

The customer should not experience HubSpot.
The customer should experience clarity.

HubSpot should quietly hold the state and triggers behind the scenes while David owns the relationship and the visible rhythm of communication.

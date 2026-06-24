# Customer Success Dashboard v1

Date: 3 May 2026
Owner: Alex Mercer
Status: Built

## What this is

A live v1 Customer Success control-tower snapshot for the deals currently sitting in HubSpot `Delivery`.

Primary operating home remains HubSpot.
This dashboard is the mirror layer that makes the current state visible immediately while HubSpot dashboard creation itself remains a manual UI step.

## Current live snapshot

- Delivery deals: 7
- Red risk: 5
- Amber risk: 2
- No risk: 0
- Awaiting inputs: 7
- Kickoff booked: 0
- Kickoff complete: 0
- Deals missing any core inputs: 7
- HubSpot backfill updates applied in this run: 0

## Backfill logic used

For every deal currently in `Delivery`, if the Customer Success fields were blank, the script inferred and wrote the same operating state the live workflow layer would be expected to produce:

- `launch_phase` defaults to `liberate`
- `onboarding_start_date` is backfilled from `hs_v2_date_entered_1812219068`
- `first_visible_win_target_date` is set to 10 days after Delivery entry
- `customer_success_stage`, `onboarding_risk_flag`, `onboarding_risk_reason`, `next_customer_action`, and `next_series_a_action` are inferred from age-in-stage plus missing onboarding inputs

## Files

- Workspace data snapshot: `artifacts/customer-success-dashboard-v1/data.json`
- Hosted dashboard: `/__openclaw__/canvas/documents/customer-success-dashboard-v1/index.html`
- Script: `scripts/customer_success_dashboard_v1.py`

## Note

The HubSpot data model is now carrying the dashboard spine directly on the deal record.
If you want the same view reproduced inside native HubSpot dashboards, the remaining step is a manual report/dashboard assembly pass in the HubSpot UI, because the public API route for dashboard creation was not exposed from this session.

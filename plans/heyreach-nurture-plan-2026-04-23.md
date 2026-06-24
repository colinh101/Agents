# HeyReach Nurture Plan for Series-A

## Purpose
Build a dedicated nurture layer inside HeyReach for LinkedIn prospects who have replied positively but have not booked a meeting, or who showed intent but timing slipped.

This sits between cold outbound and active deal pursuit. The goal is to protect warm signal, recover value from replied conversations, and create a softer commercial path for Track A leads who are interested but not yet ready.

## Why this matters
Series-A already has positive reply signal inside LinkedIn. The issue is not simply top-of-funnel volume. The issue is that a meaningful number of replied conversations are neither moving cleanly into meetings nor being handled through a structured nurture sequence.

Without a nurture layer, warm replies decay. With one, we create a systematic recovery loop.

## Core lead states
We should classify LinkedIn replies into five operational states.

### 1. Confirmed booked
The lead says they have booked, rebooked, or scheduled a call.

### 2. Booking intent
The lead says they will book, wants times, or asks for availability, but has not clearly confirmed a meeting.

### 3. Positive, no meeting yet
The lead is warm and engaged, but has not moved to booking language.

### 4. Timing not right
The lead is positive but explicitly says now is not the right time.

### 5. Soft positive / polite connect
The lead is socially warm but commercially unqualified.

## Recommended tagging structure in HeyReach
Create or standardise the following tags.

- Track A - Existing Advisors
- Track A - Exec Transitions
- Replied - Confirmed Booked
- Replied - Booking Intent
- Replied - Positive No Meeting
- Replied - Timing Not Right
- Replied - Soft Positive
- Nurture - Active
- Nurture - Paused
- Nurture - Booked
- Nurture - Do Not Contact
- Nurture - Supplier Noise

## Entry rules
A lead enters nurture only if all of the following are true.

- They have replied positively or semi-positively
- They have not booked, or they booked historically but the opportunity has gone stale
- They are not already in live deal progression that makes nurture redundant
- They are not a supplier, recruiter, or irrelevant respondent

## Exit rules
A lead exits nurture immediately if any of the following happen.

- They reply with booking intent
- They book a call
- They move into active CRM deal progression
- They explicitly decline further follow-up
- They are classified as noise or not a fit

## Campaign architecture
Build three separate nurture tracks rather than one blended campaign.

### Campaign A. Booking Intent Recovery
Audience: people who said they would book, wanted times, or asked for availability.

Tone: light, commercially direct, low friction.

Objective: convert warm intent into a booked meeting.

### Campaign B. Positive but No Meeting
Audience: people who replied positively but never moved to calendar language.

Tone: helpful, confident, useful.

Objective: maintain momentum and surface a clear reason to speak.

### Campaign C. Timing Not Right
Audience: people who showed interest but explicitly said not now.

Tone: patient, respectful, insight-led.

Objective: stay relevant without pressure and reopen the conversation later.

## Suggested cadence
### Booking Intent Recovery
- Day 0: short nudge with booking link
- Day 7: light reminder and friction removal
- Day 21: final soft nudge

### Positive but No Meeting
- Day 0: follow-up with simple CTA
- Day 14: useful insight or market observation
- Day 30: short proof point or case-study style note
- Day 60: soft final check-in

### Timing Not Right
- Day 14: value-led follow-up only
- Day 30: relevant market point
- Day 60: soft check-in
- Day 90: final respectful reopen

## Messaging principles
All nurture messaging should follow the same commercial rules.

- Give value before asking for time
- Stay brief
- Sound human, not automated
- Use low-pressure language
- Stop immediately if the lead replies
- Avoid putting replied leads back into normal cold outbound logic

## Suggested message direction
### Booking Intent Recovery
"Just resurfacing this in case timing slipped. If it still makes sense, here is the easiest way to get something in the diary."

### Positive but No Meeting
"Thought I would bring this back to the top of your inbox, as I suspect the underlying challenge has not gone away."

### Timing Not Right
"No pressure at all. I just wanted to send over one useful thought that may help when the timing is better."

## Operating process
### Step 1. Triage replies
Every HeyReach reply should be classified into one of the five states above.

### Step 2. Apply tags
Tag in HeyReach immediately so the lead is routed correctly.

### Step 3. Cross-reference with HubSpot
Check whether a matching contact or deal already exists. Where there is no clean CRM match, flag it.

### Step 4. Route appropriately
- Confirmed booked -> CRM verification and meeting recovery
- Booking intent -> Booking Intent Recovery campaign
- Positive no meeting -> Positive but No Meeting campaign
- Timing not right -> Timing Not Right campaign
- Soft positive -> monitor, do not over-message

### Step 5. Stop on reply
As soon as someone replies, the nurture sequence halts and the conversation returns to manual handling.

## Immediate work already surfaced
The recent live review of the two active HeyReach campaigns suggests the following practical need.

- A confirmed-booked recovery queue for people who said they booked but do not cleanly appear in HubSpot
- A booking-intent queue for people who wanted times but never converted
- A positive-no-meeting queue for warm replies that require gentle follow-up

## Recommended build order
### Phase 1. This week
- Finalise lead-state definitions
- Standardise tags
- Clean the current reply pool
- Build the three nurture lists
- Write approved copy for each sequence

### Phase 2. Next
- Launch the three nurture campaigns in HeyReach
- Add a manual review checkpoint before sends
- Create a weekly review rhythm for replies, bookings, and CRM mismatches

### Phase 3. Later
- Add webhook-based alerts
- Sync reply state with HubSpot
- Build a live dashboard for campaigns, replies, bookings, nurture status, and CRM gaps

## Governance
Because replied leads are warm, any outbound copy should be treated more carefully than cold outreach.

Operational rule: Alex must show Colin the exact outbound content and get sign-off before anything external is sent.

## Recommendation
Proceed with a dedicated HeyReach nurture system built around three campaigns, disciplined tagging, and clean entry and exit rules.

This gives Series-A a middle lane between cold outreach and active pipeline, protects warm signal, and creates a repeatable process for recovering replied conversations that would otherwise decay.

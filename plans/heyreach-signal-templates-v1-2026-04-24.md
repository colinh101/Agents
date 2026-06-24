# HeyReach Signal Templates v1, 2026-04-24

## Purpose
Create a first working library of signal-triggered outreach templates for Series-A Track A.

These templates are designed to sit inside the Campaign Factory model:
- signal appears
- AdvisorOS interprets it
- content pack is generated
- target list is assembled
- HeyReach campaign template is populated
- replies flow back into AdvisorOS and HubSpot

---

## Template 1. Redundancy Shock
### Best example
Meta redundancies, Google layoffs, Amazon cuts, consulting layoffs, restructuring waves.

### ICP
Transitioning executives.

### Trigger
A major employer announces layoffs, restructuring, or material role consolidation affecting senior leaders.

### Commercial thesis
Senior leaders who thought they had platform security are suddenly forced to confront the fragility of the executive ladder. They are more likely to be receptive to a serious point of view on building independent commercial leverage.

### Audience rules
- current or recent senior leaders from the affected company
- Directors, Senior Directors, VPs, Heads, GMs, C-level where relevant
- functions: commercial, revenue, sales, growth, strategy, operations, product, marketing
- geography filtered by relevance and outreach capacity

### Content pack
- blog: what the restructuring really signals about executive risk
- LinkedIn post: the old career ladder is gone
- short video: why elite operators need a commercial engine, not just a CV
- outreach sequence: insight-led, empathetic, authority-based

### Message angle
You are not selling panic. You are naming a structural change in the market and offering a more durable model.

### CTA
Soft discovery conversation or reply-based engagement.

### Queue routing
- active transition -> Hot
- curious but not ready -> Warm
- emotionally overloaded / later -> Nurture
- not interested -> Not fit

### Campaign shell name pattern
`Signal - [Company] Redundancy - Exec Transitions - [Month Year]`

### First live candidate
`Signal - Meta Redundancy - Exec Transitions - Apr 2026`

---

## Template 2. Advisory Platform Friction
### Best example
Connectd frustration, weak placement rates, poor ROI from paid advisory networks, platform dissatisfaction.

### ICP
Existing advisors, coaches, consultants, NEDs.

### Trigger
A cluster of conversations, posts, comments, or signals shows dissatisfaction with existing advisor platforms or low conversion from network-based advisory channels.

### Commercial thesis
Many advisors are not failing because they lack expertise. They are failing because they are renting demand from weak platforms instead of building their own commercial engine.

### Audience rules
- existing advisors, mentors, coaches, NEDs
- people visibly active on Connectd or similar networks
- people who mention low traction, poor outcomes, or stalled advisory growth

### Content pack
- blog: why platform dependency is not a business model
- LinkedIn post: the difference between being listed and being chosen
- short video: how to build a demand engine around your expertise
- outreach sequence: give-before-you-ask, commercially direct

### Message angle
You are not mocking the platform. You are reframing the commercial problem and giving them a smarter route.

### CTA
Short conversation on building a repeatable advisory acquisition engine.

### Queue routing
- fed up and actively looking -> Hot
- agrees with thesis -> Warm
- interested but stuck in current setup -> Nurture
- supplier / agency noise -> Supplier

### Campaign shell name pattern
`Signal - Advisory Friction - Existing Advisors - [Month Year]`

### First live candidate
`Signal - Connectd Friction - Existing Advisors - May 2026`

---

## Template 3. Leadership Exit / Portfolio Pivot
### Best example
Senior executive departure, semi-retirement, board transition, fractional shift, public announcement of stepping down.

### ICP
Transitioning executives and high-calibre operators considering a portfolio career.

### Trigger
A senior leader leaves an executive role, announces consulting or advisory work, or signals a move into portfolio life.

### Commercial thesis
The moment after exit is when identity is fluid. That is exactly when the strongest executives either drift into random consulting, or deliberately architect an advisory business with real commercial foundations.

### Audience rules
- recent role leavers
- newly independent consultants
- portfolio / fractional / advisor language in headline or updates
- commercial, strategy, operations, GTM, revenue, and transformation leaders

### Content pack
- blog: how senior executives should think about the first 90 days after leaving corporate life
- LinkedIn post: the difference between going independent and building an advisory business
- short video: from operator to enterprise-of-one
- outreach sequence: thoughtful, specific, strategically reassuring

### Message angle
This is not a job-search message. It is a founder transition message for senior operators.

### CTA
Conversation around shaping the first commercial engine, proposition, and go-to-market.

### Queue routing
- exploring immediately -> Hot
- interested in model -> Warm
- wants to settle first -> Nurture
- staying employed / not relevant -> Not fit

### Campaign shell name pattern
`Signal - Leadership Exit - Exec Transitions - [Month Year]`

### First live candidate
`Signal - Senior Operator Exit - Exec Transitions - May 2026`

---

## Recommended first build order
1. Meta Redundancy
2. Connectd Friction
3. Leadership Exit / Portfolio Pivot

This sequence is right because:
- Meta Redundancy is highly legible and signal-rich
- Connectd Friction already matches live pain we have seen in replies
- Leadership Exit is evergreen and highly aligned to the LAUNCH framework

---

## Operational note
Until HeyReach exposes direct `campaigns create` cleanly in the installed CLI, these should be implemented as reusable campaign shells with dynamic lists, tags, content packs, and reply routing managed by AdvisorOS.

---

## Recommendation
Proceed with Meta Redundancy as the first worked Campaign Factory example.
It is concrete, timely, highly personalised, and easy to explain internally.

# HubSpot Lead Scoring Implementation Spec, Series-A Track A

## Objective
Implement a practical scoring system in HubSpot that helps Colin prioritise the right Track A opportunities.

This is for:
- existing advisors, coaches, consultants
- transitioning senior executives

This is not a generic marketing lead score. It is a **commercial priority model**.

---

## Master Model
Use four numeric deal properties:

1. `fit_score`
2. `intent_score`
3. `readiness_score`
4. `priority_score`

Use two supporting properties:

5. `priority_band`
6. `risk_flag`

### Formula
`priority_score = (fit_score x 0.40) + (intent_score x 0.35) + (readiness_score x 0.25)`

Round to nearest whole number.

---

## Exact HubSpot Properties to Create

## Contact Properties

### 1. track_segment
**Type:** Dropdown select  
**Options:**
- Existing Advisor / Coach
- Transitioning Executive
- Other

### 2. commercial_seniority
**Type:** Dropdown select  
**Options:**
- Mid-Level
- Senior
- Executive
- C-Suite

### 3. core_function
**Type:** Dropdown select  
**Options:**
- Sales
- Commercial
- Revenue
- Marketing
- Strategy
- Operations
- Other

### 4. sector_focus
**Type:** Dropdown select  
**Options:**
- Healthcare
- Medtech
- ESG
- SaaS
- B2B Services
- Other

### 5. linkedin_strength
**Type:** Dropdown select  
**Options:**
- Weak
- Average
- Strong

### 6. market_clarity
**Type:** Dropdown select  
**Options:**
- Low
- Medium
- High

### 7. monetisable_expertise
**Type:** Dropdown select  
**Options:**
- Low
- Medium
- High

### 8. business_build_commitment
**Type:** Dropdown select  
**Options:**
- Low
- Medium
- High

### 9. budget_posture
**Type:** Dropdown select  
**Options:**
- Resistant
- Neutral
- Comfortable

### 10. time_horizon
**Type:** Dropdown select  
**Options:**
- Immediate
- 30-90 Days
- 3-6 Months
- 6+ Months

### 11. employment_pull
**Type:** Dropdown select  
**Options:**
- Low
- Medium
- High

### 12. paid_vs_pro_bono_posture
**Type:** Dropdown select  
**Options:**
- Paid Focused
- Mixed
- Pro Bono Leaning

### 13. transcript_pain_summary
**Type:** Single-line text

---

## Deal Properties

### 1. fit_score
**Type:** Number

### 2. intent_score
**Type:** Number

### 3. readiness_score
**Type:** Number

### 4. priority_score
**Type:** Number

### 5. priority_band
**Type:** Dropdown select  
**Options:**
- P1
- P2
- P3
- Nurture

### 6. risk_flag
**Type:** Dropdown select  
**Options:**
- Low
- Medium
- High

### 7. next_action_sla
**Type:** Dropdown select  
**Options:**
- 24 Hours
- 72 Hours
- 7 Days
- Nurture

### 8. proposal_sent
**Type:** Checkbox

### 9. meeting_attended
**Type:** Checkbox

### 10. pricing_discussed
**Type:** Checkbox

### 11. specific_outcome_defined
**Type:** Checkbox

### 12. track_a_subsegment
**Type:** Dropdown select  
**Options:**
- Existing Advisor / Coach
- Transitioning Executive

---

## Scoring Rules

## A. Fit Score, 0-100

### Persona Fit, max 25
- Existing Advisor / Coach = 25
- Transitioning Executive = 20
- Other = 5

### Commercial Credibility, max 20
- C-Suite = 20
- Executive = 16
- Senior = 12
- Mid-Level = 6

### Sector Fit, max 15
- Healthcare / Medtech / ESG / B2B Services = 15
- SaaS = 10
- Other = 5

### Monetisable Expertise, max 20
- High = 20
- Medium = 12
- Low = 5

### Marketability, max 20
- Strong LinkedIn = 20
- Average = 12
- Weak = 5

### Negative modifiers
- market_clarity = Low -> minus 10
- market_clarity = Medium -> minus 5

**Cap score between 0 and 100**

---

## B. Intent Score, 0-100

### Engagement, max 30
- meeting_attended = true -> 20
- meeting booked but not attended -> 10
- no meeting -> 0

### Proposal / Pricing, max 25
- proposal_sent = true -> 15
- pricing_discussed = true -> 10

### Defined Outcome, max 20
- specific_outcome_defined = true -> 20
- false -> 5

### Manual urgency / follow-through input, max 25
This can come from a simple internal dropdown if desired later. For now use task cadence and manual judgement.
- Hot = 25
- Warm = 15
- Mild = 5

If no urgency property exists yet, set this manually during qualification.

---

## C. Readiness Score, 0-100

### Time Horizon, max 25
- Immediate = 25
- 30-90 Days = 18
- 3-6 Months = 8
- 6+ Months = 0

### Business Build Commitment, max 20
- High = 20
- Medium = 10
- Low = 0

### Paid Orientation, max 20
- Paid Focused = 20
- Mixed = 10
- Pro Bono Leaning = 0

### Budget Posture, max 20
- Comfortable = 20
- Neutral = 12
- Resistant = 4

### Proposition Clarity Proxy, max 15
- market_clarity = High -> 15
- market_clarity = Medium -> 8
- market_clarity = Low -> 3

### Negative modifiers
- employment_pull = High -> minus 15
- employment_pull = Medium -> minus 7

**Cap score between 0 and 100**

---

## D. Priority Score

Use calculation property or workflow formula:

`priority_score = round((fit_score * 0.40) + (intent_score * 0.35) + (readiness_score * 0.25))`

---

## Banding Rules

### P1
**Rule:** priority_score >= 80  
**Action SLA:** 24 Hours  
**Risk default:** if not otherwise set, Medium

### P2
**Rule:** priority_score 65-79  
**Action SLA:** 72 Hours

### P3
**Rule:** priority_score 50-64  
**Action SLA:** 7 Days

### Nurture
**Rule:** priority_score < 50  
**Action SLA:** Nurture

---

## Risk Flag Rules

### High Risk
If any of these are true:
- employment_pull = High
- paid_vs_pro_bono_posture = Pro Bono Leaning
- budget_posture = Resistant
- time_horizon = 6+ Months

### Medium Risk
If any of these are true:
- employment_pull = Medium
- budget_posture = Neutral
- market_clarity = Low

### Low Risk
If none of the above are true and market_clarity is Medium or High

---

## Workflow Build Order

## Workflow 1. Set Track A Subsegment on Deal
**Trigger:** deal created or associated contact updated  
**Logic:** copy `track_segment` from primary associated contact into `track_a_subsegment`

---

## Workflow 2. Calculate Fit Score
**Trigger:** any of the following contact properties changes
- track_segment
- commercial_seniority
- sector_focus
- linkedin_strength
- monetisable_expertise
- market_clarity

**Action:** calculate and write `fit_score` to associated open deal

---

## Workflow 3. Calculate Intent Score
**Trigger:** any of the following deal properties changes
- meeting_attended
- proposal_sent
- pricing_discussed
- specific_outcome_defined

**Action:** calculate and write `intent_score`

If you add an urgency dropdown later, include that too.

---

## Workflow 4. Calculate Readiness Score
**Trigger:** any of the following contact properties changes
- time_horizon
- business_build_commitment
- paid_vs_pro_bono_posture
- budget_posture
- market_clarity
- employment_pull

**Action:** calculate and write `readiness_score` to associated open deal

---

## Workflow 5. Calculate Master Priority Score
**Trigger:** fit_score OR intent_score OR readiness_score changes  
**Action:** update `priority_score`

---

## Workflow 6. Set Band, Risk, SLA
**Trigger:** priority_score or readiness inputs change  
**Actions:**
- set `priority_band`
- set `risk_flag`
- set `next_action_sla`

---

## Workflow 7. Create Follow-up Task

### If priority_band = P1
- create task due in 1 day
- title: `P1 follow-up: [Deal Name]`

### If priority_band = P2
- create task due in 3 days
- title: `P2 follow-up: [Deal Name]`

### If priority_band = P3
- create task due in 7 days
- title: `P3 nurture check: [Deal Name]`

### If priority_band = Nurture
- no urgent task
- optional nurture queue assignment

---

## Recommended Views in HubSpot

## 1. Track A Priority Board
Columns:
- Deal Name
- Deal Stage
- Track A Subsegment
- Fit Score
- Intent Score
- Readiness Score
- Priority Score
- Priority Band
- Risk Flag
- Next Action SLA
- Last Activity Date

## 2. P1 and P2 Action View
Filter:
- priority_band is any of P1, P2
- deal stage is not Closed Won / Closed Lost

Sort by:
- priority_score descending
- last activity ascending

## 3. Risky but Valuable View
Filter:
- priority_score >= 65
- risk_flag = High OR Medium

This will catch commercially interesting deals with friction.

---

## Manual Qualification Rules for Colin or Alex

After each serious conversation, update these six things first:
- track_segment
- market_clarity
- monetisable_expertise
- budget_posture
- time_horizon
- paid_vs_pro_bono_posture

That alone will make the model usable very quickly.

---

## Phase 1 Recommendation
Start manually, not fully automated.

### Week 1
- create all properties
- score current open Track A deals manually
- test whether the ranking feels commercially right

### Week 2
- automate score calculation
- automate SLA task creation
- create filtered views

### Week 3 onward
- tune weights based on real movement and close rates

---

## Final Recommendation
The fastest win is not fancy AI.

The fastest win is a clean, rules-based system that tells you:
- who is a strong fit
- who is actually moving
- who is ready to buy
- who needs nurture instead of attention

That is the model we should implement.

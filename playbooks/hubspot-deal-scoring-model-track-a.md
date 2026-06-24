# Series-A HubSpot Deal Scoring Model, Track A

## Purpose
This model is designed to answer one commercial question clearly:

**Which opportunities deserve Colin's time now, which should be nurtured, and which should be deprioritised?**

It is built for **Track A only**, with separate logic for:
1. **Existing advisors / coaches / consultants**
2. **Transitioning senior executives**

It is designed to be transparent, rules-based, and easy to tune over time.

---

## Core Principle
Do **not** rely on one generic score.

Use four properties:

1. **Fit Score** (0-100)
2. **Intent Score** (0-100)
3. **Readiness Score** (0-100)
4. **Priority Score** (0-100, weighted master score)

Optional fifth property:
5. **Risk Flag** (Low / Medium / High)

Stage is process. Score is quality and likely commercial value. They should inform each other, but not replace each other.

---

## Recommended HubSpot Properties

### Contact-level properties
- `track_segment`
  - Existing Advisor / Coach
  - Transitioning Executive
- `commercial_seniority`
  - Mid
  - Senior
  - Exec
  - C-Suite
- `core_function`
  - Commercial / Sales / Revenue / Marketing / Strategy / Ops / Other
- `sector_focus`
  - Healthcare / Medtech / ESG / SaaS / Services / Other
- `linkedin_strength`
  - Weak / Average / Strong
- `market_clarity`
  - Low / Medium / High
- `business_build_commitment`
  - Low / Medium / High
- `budget_posture`
  - Resistant / Neutral / Comfortable
- `time_horizon`
  - Immediate
  - 30-90 Days
  - 3-6 Months
  - 6+ Months
- `employment_pull`
  - Low / Medium / High
- `paid_vs_pro_bono_posture`
  - Paid Focused / Mixed / Pro Bono Leaning
- `transcript_pain_summary`
  - Single-line internal summary

### Deal-level properties
- `fit_score` (number)
- `intent_score` (number)
- `readiness_score` (number)
- `priority_score` (number)
- `risk_flag` (dropdown: Low / Medium / High)
- `priority_band` (dropdown: P1 / P2 / P3 / Nurture)
- `next_action_sla` (dropdown: 24h / 72h / 7d / Nurture)
- `proposal_sent` (yes/no)
- `meeting_attended` (yes/no)
- `pricing_discussed` (yes/no)
- `specific_outcome_defined` (yes/no)
- `track_a_subsegment`
  - Existing Advisor / Coach
  - Transitioning Executive

---

## Score 1: Fit Score (0-100)

### Objective
How naturally does this person fit the Series-A Track A model?

### Weighting Logic

#### A. Persona Fit, max 25
- Existing advisor / coach / consultant = 25
- Transitioning senior executive with clear advisory potential = 20
- Senior operator but unclear transition intent = 10
- Junior or non-credible profile = 0

#### B. Commercial Credibility, max 20
- C-Suite / divisional commercial leader / clear revenue ownership = 20
- Senior commercial operator with strong go-to-market depth = 15
- Relevant but partial commercial background = 8
- Weak or unrelated = 0

#### C. Sector / Market Fit, max 15
- Strong fit with healthcare, medtech, ESG, B2B growth = 15
- Adjacent sectors with clear relevance = 10
- Broad but usable = 5
- Poor fit = 0

#### D. Monetisable Expertise, max 20
- Clear problem they can solve, easy to package = 20
- Strong experience but proposition needs work = 12
- Hard to package or too broad = 5
- No clear buyer value = 0

#### E. Marketability, max 20
- Strong LinkedIn presence, credible story, visible authority = 20
- Good story but low current visibility = 12
- Average profile, little authority signal = 6
- Hard to position = 0

### Fit Score Interpretation
- **80-100** = Ideal Track A fit
- **65-79** = Good fit, needs sharpening
- **50-64** = Possible, but work required
- **Below 50** = Weak fit, avoid heavy manual effort

---

## Score 2: Intent Score (0-100)

### Objective
How much real buying energy is present right now?

### Weighting Logic

#### A. Engagement Behaviour, max 30
- Replied thoughtfully to outreach = 10
- Booked meeting = 10
- Attended meeting = 10
- No-show / weak engagement = 0

#### B. Commercial Conversation Depth, max 25
- Asked for proposal = 25
- Discussed pricing / payment terms = 20
- Asked detailed implementation questions = 15
- Only exploratory chat = 5
- Passive / vague = 0

#### C. Response Velocity, max 15
- Responds quickly and keeps momentum = 15
- Reasonably responsive = 10
- Slow / inconsistent = 5
- Ghosting = 0

#### D. Demonstrated Pain / Need, max 20
- Explicitly describes live problem and urgency = 20
- Clear pain but moderate urgency = 12
- General interest only = 5
- No real pain = 0

#### E. Self-initiated Next Steps, max 10
- Suggests call / asks for next step / reviews materials promptly = 10
- Agrees to next steps but does not drive = 5
- Avoids commitment = 0

### Intent Score Interpretation
- **80-100** = Active buying energy
- **65-79** = Warm and commercially relevant
- **50-64** = Interested but not yet moving decisively
- **Below 50** = Curiosity more than intent

---

## Score 3: Readiness Score (0-100)

### Objective
How ready are they to convert into revenue rather than drift?

### Weighting Logic

#### A. Timing, max 25
- Immediate action window = 25
- 30-90 days = 18
- 3-6 months = 8
- 6+ months = 0

#### B. Commitment to Business Build, max 20
- Clear commitment to building advisory business now = 20
- Interested but still hedging = 10
- Mostly exploring = 5
- No real commitment = 0

#### C. Paid Orientation, max 20
- Explicitly wants paid traction now = 20
- Mixed paid / pro bono posture = 10
- Pro bono leaning = 0

#### D. Budget Posture, max 20
- Comfortable with investment and sees value = 20
- Open but cautious = 12
- Resistant / price-led = 4
- No budget appetite = 0

#### E. Proposition Clarity, max 15
- Clear niche and outcome = 15
- Some clarity, still broad = 8
- Blurred proposition = 3
- No usable offer = 0

### Readiness Score Interpretation
- **80-100** = Ready to move now
- **65-79** = Commercially promising, manageable friction
- **50-64** = Needs nurturing and de-risking
- **Below 50** = Too early for high-touch sales effort

---

## Score 4: Priority Score (Master Score)

### Formula
Use weighted average:

`Priority Score = (Fit x 0.40) + (Intent x 0.35) + (Readiness x 0.25)`

Round to nearest whole number.

### Why this mix
For Series-A, **fit matters most**, because the wrong prospect burns time even if they are enthusiastic. Intent is next, because movement matters. Readiness matters too, but some friction can still be overcome if fit and intent are strong.

---

## Risk Flag Logic

### High Risk
Any of the following:
- Strong employment pull
- Wants to stay mainly in pro bono territory
- No clear willingness to invest
- Proposition highly diluted
- Timeline beyond 6 months
- Repeated delay after proposal

### Medium Risk
- Interested but commercially cautious
- Budget hesitation
- Split focus between job search and business build
- Weak visibility / low confidence

### Low Risk
- Clear business-build commitment
- Paid orientation
- Good pace and responsiveness
- Strong fit and clear use case

---

## Priority Bands and Action Rules

### P1, 80+
**Meaning:** Highest-value active opportunities  
**Action:** Colin touch within 24 hours  
**Workflow:** Create immediate follow-up task, notify Slack/DM, enforce no lead goes beyond 48h without touch

### P2, 65-79
**Meaning:** Good opportunities, needs structured follow-up  
**Action:** Follow-up within 72 hours  
**Workflow:** Send relevant asset, set task, check for movement within 7 days

### P3, 50-64
**Meaning:** Possible but needs de-risking  
**Action:** Nurture rather than chase  
**Workflow:** Add to nurture sequence, assign softer follow-up, re-score on new engagement

### Nurture, below 50
**Meaning:** Not worth high-touch manual effort now  
**Action:** Low-touch nurture only  
**Workflow:** No Colin-heavy involvement unless behaviour changes

---

## Negative Scoring Rules

These are critical. Without them, the system over-rates polite but non-commercial prospects.

### Recommended deductions
- `employment_pull = High` -> minus 15 from readiness
- `paid_vs_pro_bono_posture = Pro Bono Leaning` -> minus 15 from readiness
- `time_horizon = 6+ Months` -> minus 20 from readiness
- `market_clarity = Low` -> minus 10 from fit
- `budget_posture = Resistant` -> minus 10 from readiness
- No reply for 14 days after proposal -> minus 20 from intent
- Two reschedules or no-show -> minus 15 from intent

---

## Track A Segment Tuning

## A. Existing Advisors / Coaches / Consultants
Optimise for:
- Existing monetised expertise
- Need for positioning and pipeline scale
- Readiness to invest quickly
- Ease of packaging into a sharper offer

For this segment, increase weighting on:
- Monetisable Expertise
- Budget Posture
- Intent

## B. Transitioning Executives
Optimise for:
- Seniority and credibility
- Strength of career story
- Commitment to founder identity shift
- Pace of transition from employee mindset to market-facing offer

For this segment, increase scrutiny on:
- Business Build Commitment
- Employment Pull
- Proposition Clarity

---

## Example: Sam George

### Provisional scoring

**Fit Score: 78**  
Strong commercial credibility, strong story, good sector fit, good monetisation potential. Slight drag because the offer is still broad and market authority is not yet fully built.

**Intent Score: 82**  
Attended meetings, engaged thoughtfully, discussed pricing, requested formal proposal, clear commercial conversation.

**Readiness Score: 63**  
Good urgency and desire for paid traction, but some hesitation around investment, novelty of the platform, and possible pull back towards employment.

**Priority Score:** 76  
Calculated as `(78 x 0.40) + (82 x 0.35) + (63 x 0.25) = 75.75`, rounded to **76**.

**Priority Band:** P2  
**Risk Flag:** Medium

### Interpretation
Sam is a commercially serious opportunity and worth active pursuit. He should not be treated as a generic nurture lead. Equally, he is not a frictionless close. The right move is structured follow-up, explicit de-risking, and tight framing around defined outcomes and accountability.

---

## Workflow Design in HubSpot

## Workflow 1: Auto-calculate Fit Score
Trigger on contact create or relevant property update.

Logic:
- Read segment, seniority, function, sector, monetisable expertise, LinkedIn strength
- Set numeric `fit_score`

## Workflow 2: Auto-calculate Intent Score
Trigger on meeting booked, meeting outcome, proposal sent, pricing discussed, email reply, task completion.

Logic:
- Add points for engagement and commercial movement
- Deduct for ghosting or reschedules

## Workflow 3: Auto-calculate Readiness Score
Trigger on transcript review, manual qualification, proposal conversation, or property updates.

Logic:
- Score timing, budget posture, paid orientation, employment pull, proposition clarity

## Workflow 4: Master Priority Score
Trigger whenever fit, intent, or readiness changes.

Logic:
- Calculate weighted average into `priority_score`
- Set `priority_band`
- Set `risk_flag`
- Set `next_action_sla`

## Workflow 5: Operational Routing
If `priority_band = P1`
- Create follow-up task due in 24h
- Notify Colin
- Flag as no-touch-risk if untouched for 48h

If `priority_band = P2`
- Create task due in 72h
- Recommend relevant KB asset or proposal step

If `priority_band = P3`
- Move into nurture queue
- Schedule next review in 7-14 days

If `priority_band = Nurture`
- Suppress heavy manual follow-up
- Keep in low-touch drip only

---

## Transcript Signals to Capture Explicitly

These should become structured internal fields or note tags because they are repeatedly predictive.

### Positive signals
- Wants paid traction now
- Asked for proposal
- Explicit timing pressure
- Strong commercial/operator background
- Clear target sector
- Comfortable being visible in market

### Negative signals
- Wants to stay mostly pro bono
- Concerned but cannot define desired outcome
- Wants job security more than business build
- Very broad proposition
- Slow follow-through after strong initial enthusiasm

---

## Reporting Layer

Create one filtered HubSpot view for Track A deals with these columns:
- Deal Name
- Track A Segment
- Deal Stage
- Fit Score
- Intent Score
- Readiness Score
- Priority Score
- Risk Flag
- Next Action SLA
- Last Activity Date
- Proposal Sent

This gives Colin a real weekly operating view instead of a messy stage-only pipeline.

---

## Best Optimisation Sequence

### Phase 1, Fast win
- Create the properties
- Set manual scoring rules
- Apply to current open Track A deals
- Create P1 / P2 / P3 views

### Phase 2, Automation
- Build HubSpot workflows
- Auto-create tasks by priority band
- Add negative scoring decay for inactivity

### Phase 3, Intelligence layer
- Pull transcript cues from Fireflies notes into structured fields
- Compare score vs actual close rate
- Tune weights monthly

---

## Final Recommendation
Do not try to make HubSpot magically predict everything.

Build a scoring system that reflects the real Series-A commercial motion:
- Who fits
- Who is moving
- Who is ready
- Who is risky

That will give you a much better operating system for Colin's time, proposal effort, and nurture discipline.

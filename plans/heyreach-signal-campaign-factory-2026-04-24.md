# HeyReach Signal Campaign Factory, 2026-04-24

## Core idea
Yes, this is powerful.

The right model is not generic outreach. It is **signal-triggered campaign creation**.

A market signal appears.
AdvisorOS interprets it.
A tailored content pack is generated.
A targeted LinkedIn campaign is assembled.
HeyReach distributes it.
Replies flow back into the flywheel.

That is a real top-of-funnel engine.

---

## What the live CLI currently supports
Confirmed live on this host:
- authenticated and working
- campaign list/get/pause/resume/add-leads/get-leads/get-for-lead
- inbox list/get/send/set-seen
- lists create/list/get/add-leads/delete-leads
- lead tags create/add/replace
- webhook create/list/update/delete
- stats overview
- account reads

Confirmed limitation in the current installed build:
- **no `campaigns create` command is exposed yet**

So today we can build around campaign management and lead injection, but not full native campaign creation from the CLI alone in this installed version.

---

## Important live findings
- only one active sending account is live: `colinh@series-a.co.uk` (`accountId: 129459`)
- active Track A campaigns remain:
  - `Existing Advisors` (`354008`)
  - `Exec Transitions` (`354007`)
- there are already active HeyReach reply webhooks pointing at Supabase for reply handling

This is useful because the reply side of the flywheel is already partially wired.

---

## Strategic recommendation
Build a **Signal Campaign Factory** in AdvisorOS.

AdvisorOS should decide:
- when a signal matters
- who should be targeted
- what angle to use
- what assets to generate
- which campaign template to use
- how replies are handled

HeyReach should do:
- hold the audience list
- deliver the messages
- surface replies
- trigger webhook events back into AdvisorOS

HubSpot should do:
- receive contacts and deals where commercial signal is real
- hold pipeline truth
- support reporting and follow-up discipline

---

## Flywheel integration model
### Stage 1. Signal detection
Detect an external trigger such as:
- Meta redundancies
- Google layoffs
- large consultancy restructuring
- funding rounds
- leadership exits
- M&A events
- Connectd dissatisfaction themes

### Stage 2. Signal interpretation
AdvisorOS converts the raw event into a commercial thesis:
- who is affected
- what pain is likely active
- which Track A segment it maps to
- what message angle will feel relevant rather than generic

### Stage 3. Asset generation
Generate a matched content pack around the signal:
- one short blog or article
- one LinkedIn post
- one video script or short video asset
- one outreach message sequence
- optional one-page briefing

### Stage 4. Audience assembly
Build the audience for the signal:
- exact company or talent pool
- seniority band
- function band
- geography if needed
- exclusions and suppressions

### Stage 5. Campaign assembly
Ideal future state:
- create a fresh campaign directly from CLI/API

Practical current state:
- create a new HeyReach list via CLI
- add leads to that list via CLI
- attach the leads to a relevant campaign shell or prebuilt template
- use naming, tagging, and routing conventions so the campaign is effectively signal-specific

### Stage 6. Execution
Launch via HeyReach and track:
- sends
- replies
- booking intent
- not-fit responses
- supplier noise

### Stage 7. Reply ingestion
Webhooks send reply events back into AdvisorOS.
AdvisorOS then:
- classifies reply intent
- drafts next response
- routes for Colin approval
- creates or updates HubSpot records where needed

### Stage 8. Learning loop
The signal campaign then improves the flywheel by producing:
- reply patterns
- objections
- new content ideas
- higher-performing angles
- reusable campaign templates

---

## Best operating model
Do **not** build every campaign from a blank sheet.

Instead, create a small library of campaign templates.

### Recommended template library
1. Executive transition / redundancy shock
2. Existing advisor dissatisfaction / plateau
3. Consultancy restructuring / independence opportunity
4. Funding-triggered advisory opportunity
5. Leadership exit / portfolio career pivot

Each template should contain:
- audience rules
- message structure
- CTA type
- content pack requirements
- nurture path
- qualification logic

The signal then fills in the dynamic pieces.

---

## Example: Meta redundancy campaign
### Trigger
Major Meta restructuring or redundancy wave

### Thesis
Senior Meta leaders affected by restructuring are likely re-evaluating career risk, platform dependence, and independent advisory options.

### Audience
- current or recent Meta directors, VPs, senior operators
- adjacent commercial, revenue, product, and strategy leaders
- optionally alumni from Instagram, WhatsApp, Reality Labs

### Generated assets
- blog: what Meta restructuring signals about executive career risk
- LinkedIn post: the collapse of the old executive security model
- short video: why elite operators need a commercial engine, not just a CV
- outreach copy: tailored to transition risk and enterprise-of-one positioning

### Campaign structure
Name:
`Signal - Meta Redundancy - Exec Transitions - 2026-04`

Tags:
- Signal - Meta Redundancy
- Track A - Exec Transitions
- Theme - Executive Risk

List:
`Meta Redundancy Execs - Apr 2026`

CTA:
light discovery conversation or insight-led reply, not hard sell

### Reply routing
- curiosity -> Warm
- active transition -> Hot
- not now -> Nurture
- vendor noise -> Supplier

---

## What we can automate now
Using the currently installed CLI, we can automate most of this flow now:

1. create a list
2. populate the list with leads
3. tag the leads
4. add leads into an existing campaign shell
5. monitor campaign stats
6. capture replies through webhooks
7. classify replies and queue approvals
8. sync meaningful signal into HubSpot

---

## What still needs a workaround today
Because `campaigns create` is not exposed in the current installed CLI build, we need one of two temporary approaches.

### Option A. Campaign template shells in HeyReach
Create a small number of reusable draft campaigns manually in HeyReach UI.
Then let AdvisorOS:
- create the list
- add the correct leads
- map the signal to the correct shell
- inject the operational naming and tags
- manage replies and downstream logic

This is the best immediate path.

### Option B. Wait for campaign-create support in CLI/API
If HeyReach exposes campaign creation in a future CLI/API version, we promote the factory from semi-automated to fully automated.

---

## Recommended build order
### Phase 1. Signal-driven semi-automation
- define 3 to 5 campaign templates
- standardise naming and tags
- use CLI to create lists and populate audiences
- use template campaigns as launch shells
- wire reply webhooks back to AdvisorOS

### Phase 2. Content-linked campaign factory
- detect signals automatically
- generate tailored blog, post, and video assets
- generate campaign brief and copy pack
- create approval queue for launch

### Phase 3. Full campaign factory
Once campaign creation is exposed cleanly:
- create campaign directly from AdvisorOS
- bind list, sender, and exclusions automatically
- attach reply webhooks automatically
- launch after approval

---

## Naming convention
Use a strict naming system so campaigns are legible.

`Signal - [Company/Event] - [Persona] - [Month Year]`

Examples:
- `Signal - Meta Redundancy - Exec Transitions - Apr 2026`
- `Signal - McKinsey Restructure - Existing Advisors - May 2026`
- `Signal - Series B Funding Wave - Fractional CCO Targets - Jun 2026`

---

## Why this matters commercially
This is where the flywheel gets serious.

Instead of generic campaigns, each signal produces:
- a sharper audience
- a stronger reason for outreach
- more relevant give-before-you-ask content
- better reply rates
- better narrative control
- faster learning loops

This is exactly how AdvisorOS should behave.

---

## Recommendation
Yes, we should absolutely integrate HeyReach into the flywheel this way.

But the right model is:
- **signal-driven campaign factory**
- **template-based execution now**
- **full campaign creation later when CLI supports it cleanly**

That gives us power now without building brittle automation around a capability that is not yet exposed in the installed CLI.

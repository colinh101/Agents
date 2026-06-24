# Unipile, Fractional Flywheel, AdvisorOS, and David
Prepared: 29 April 2026
Prepared by: Alex Mercer
Status: Internal report for Colin first

## Executive summary

We have now cleared the critical Unipile blocker. The DSN is valid, authentication is working, the 443 fallback is working, and the local CLI has been patched so Unipile is now an operational messaging rail rather than a speculative future dependency.

That materially changes the AdvisorOS roadmap.

The right move is not to rip HeyReach out in one jump. The right move is to strip HeyReach back to the smallest possible temporary role while moving the commercial brain, queueing, reply handling, nurture logic, and customer-facing operating model into AdvisorOS.

In plain terms:

- The Fractional Flywheel remains the governing commercial model
- Alex remains the platform-level commercial brain
- AdvisorOS becomes the operating system that applies that logic in production
- Unipile becomes the emerging multichannel transport layer
- HeyReach should be reduced from system-of-operation to temporary LinkedIn sending infrastructure only
- David should become the customer-side commercial operator who applies the same Alex logic inside a client environment

The goal is simple: move from a tool-led setup to a platform-led setup.

## 1. What we can do now

### Unipile now works as a live rail
We can now use Unipile for:

- listing connected accounts
- reading WhatsApp and LinkedIn chats
- pulling recent messages and unread threads
- monitoring inboxes in a controlled way
- resolving recipients
- preparing replies and outbound drafts
- sending messages through supported accounts, subject to approval rules

### This matters because it gives us a route to consolidate messaging
Instead of treating WhatsApp, LinkedIn inbox activity, and later other channels as separate operational islands, we can start bringing them into one AdvisorOS-led workflow.

### Existing Series-A stack still gives us strong coverage
Right now the broader operating stack looks like this:

- **Alex Mercer / Fractional Flywheel**: commercial logic, decisioning, standards, and judgement
- **AdvisorOS**: emerging state layer, queueing model, approval model, and orchestration surface
- **HubSpot**: CRM truth and opportunity record
- **Fireflies**: meeting intelligence and transcript context
- **Knowledge Base API**: content retrieval and give-before-you-ask asset matching
- **Gmail via Maton**: email dispatch and inbox operations
- **Unipile**: now viable messaging rail for WhatsApp, LinkedIn messaging, and similar channels
- **HeyReach**: currently useful, but should be treated as temporary LinkedIn campaign infrastructure rather than the operating centre

## 2. How this combines with the Fractional Flywheel

The Fractional Flywheel already has the right commercial logic. What has been missing is a more unified operational layer.

### Fractional Flywheel logic
The flywheel remains:

1. signal detection
2. signal scoring and interpretation
3. campaign or outreach thesis creation
4. content and asset matching
5. outbound execution
6. reply capture and classification
7. qualification and deal progression
8. content learning and system improvement

### What changes now
With Unipile working, we can begin to stop thinking in single-channel tooling terms.

The new model should be:

- **Flywheel decides** what should happen and why
- **AdvisorOS tracks** the state, queue, approvals, and next best action
- **rails execute** through the right channel, whether Gmail, LinkedIn messaging, WhatsApp, or temporary HeyReach sending

That means the flywheel stops being dependent on HeyReach logic.

Instead, HeyReach becomes just one temporary rail in a wider system.

## 3. Recommended target operating model

### The model
The correct long-term architecture is:

**Fractional Flywheel -> AdvisorOS brain -> channel rails -> HubSpot truth -> learning loop back into the Flywheel**

### Operational interpretation
- The Flywheel defines the commercial engine
- AdvisorOS owns queue state, approvals, content routing, reply classification, and task orchestration
- HubSpot remains the source of record for commercial truth
- Unipile handles message transport where supported
- Gmail handles email transport
- HeyReach is tolerated only where it still fills a temporary gap in LinkedIn campaign execution

### Why this is better
This gives Series-A:

- one operating model across channels
- one reply handling standard
- one approval framework
- one commercial memory structure
- one path from internal Alex logic to customer-facing David instances

## 4. What HeyReach should become immediately

HeyReach is still useful, but its job should be narrowed aggressively.

### Keep HeyReach only for
- existing active campaign shells
- temporary list-based outbound on LinkedIn where it is already in motion
- statistics or historical campaign reads while we migrate

### Remove HeyReach from responsibility for
- commercial logic
- reply classification
- nurture decisioning
- queue ownership
- CRM truth
- approval logic
- platform memory
- customer operating model

### Strategic rule
The moment a workflow can live in AdvisorOS instead of HeyReach, it should move.

## 5. The plan for shifting away from HeyReach as fast as safely possible

This should be a staged withdrawal, not a theatrical migration.

## Phase 1. Immediate, next 7 days
### Objective
Make HeyReach a transport dependency, not a decision dependency.

### Actions
- freeze new HeyReach-specific logic
- define AdvisorOS as the canonical queue and intent layer for LinkedIn conversations
- keep the existing Track A campaigns live only as transitional assets
- use Unipile for read-only inbox and thread retrieval where possible
- standardise queue states across channels: Hot, Warm, Nurture, Not Fit, Supplier/Noise
- standardise intent states across channels: booking_intent, positive_no_meeting, timing_not_right, objection, question, not_interested, and so on

### Outcome
Series-A stops building commercial dependency into HeyReach.

## Phase 2. Near-term, next 14 days
### Objective
Move reply handling and follow-up logic into AdvisorOS.

### Actions
- unify LinkedIn and WhatsApp thread review into one AdvisorOS review queue
- draft replies in AdvisorOS and keep Colin approval in the loop
- begin handling warm follow-up logic outside HeyReach campaign rules
- use the Knowledge Base API to map one relevant asset per live conversation
- create internal approval packs from AdvisorOS, not from rail-specific tooling

### Outcome
HeyReach becomes increasingly passive, while AdvisorOS owns the actual commercial motion.

## Phase 3. Transition, next 30 days
### Objective
Replace HeyReach as the primary LinkedIn operating surface.

### Actions
- build an AdvisorOS audience builder and sequence engine
- use Unipile for inbox and messaging operations first
- build a send queue with approval gating, state logging, and pause logic
- shift nurture from HeyReach campaigns into AdvisorOS-managed sequences
- keep HubSpot synced as CRM truth

### Outcome
HeyReach becomes optional for only those outbound functions we have not yet rebuilt.

## Phase 4. Exit, next 30 to 60 days
### Objective
Retire HeyReach from core workflow.

### Conditions for exit
We should remove HeyReach once AdvisorOS can reliably do:

- audience queueing
- approved LinkedIn outreach orchestration
- reply handling
- nurture sequencing
- stateful pause/resume logic
- CRM linkage and reporting

### Final role of HeyReach
At that point it is either:

- retired entirely
- kept only as a fallback sender for a short period
- used only for legacy campaign cleanup

## 6. Where Unipile fits in the new model

Unipile should now be treated as a serious rail, not a side experiment.

### Immediate best uses
- WhatsApp group and direct-message monitoring
- LinkedIn inbox reads and thread operations
- read-only and draft-first triage workflows
- controlled reply assistance
- future multichannel follow-up from a single orchestration layer

### What not to assume yet
We should not pretend that Unipile alone instantly replaces all HeyReach list and campaign machinery on day one.

The correct approach is:
- use Unipile first for inbox, reply handling, and warm-message operations
- then extend into broader outbound orchestration once the AdvisorOS queue and sender model are stable

### Commercial reading
This still gets us most of the value faster, because the biggest current pain is not campaign creation. It is response handling, continuity, and moving warm signal properly.

## 7. How David should work inside AdvisorOS

David should do inside a customer account what Alex does inside Fractional Flywheel.

### Alex's role in Fractional Flywheel
Alex currently acts as:

- commercial interpreter
- pipeline disciplinarian
- opportunity progression operator
- content-to-context matcher
- nurture architect
- escalation point for ambiguity
- keeper of commercial standards

### David's role in AdvisorOS
David should mirror that pattern inside a customer environment.

He should become the customer-side:

- commercial operating agent
- pipeline continuity layer
- follow-up discipline layer
- content matching layer
- approval-ready drafting layer
- opportunity and nurture coordinator
- early warning system for drift, confusion, and weak positioning

### The key difference
Alex is platform-level.
David is customer-level.

Alex understands the Series-A system and standards.
David applies those standards to one specific client, using that client's own:

- offer
- positioning
- proof
- knowledge base
- pipeline
- tone
- market context

## 8. The correct Alex to David relationship

This should not be random agent sprawl.

### Model
- **Alex** = platform-level strategic commercial lead
- **David** = customer-level embedded commercial operator

### Working rule
- Alex defines the operating model
- David executes it inside the client environment
- David escalates ambiguity, risk, or strategic uncertainty to Alex
- Alex sharpens judgement, packaging, and next-step logic when needed
- both use the same commercial principles
- neither bypasses the approval rule

## 9. What David should actually do day to day

David's day-to-day operating loop should be:

1. review live opportunities
2. classify status and commercial temperature
3. identify drift, silence, or friction
4. pull the best-fit customer asset or proof point
5. draft the next message, note, or document
6. route exact copy for approval
7. log state change back into the customer's CRM and memory pod
8. update next-best-action queue

### This is how David becomes useful
Not by sounding clever.
By reducing commercial entropy.

## 10. David's required knowledge structure

David must be grounded in three layers.

### Layer 1. Shared platform logic
What Alex and Series-A know about:

- advisory-business design
- pipeline progression
- content relevance
- give-before-you-ask
- approval discipline
- qualification logic
- nurture logic

### Layer 2. Customer business logic
What David knows about the client:

- ICP
- offer structure
- tone
- prices
- proof
- preferred channels
- objections
- strategy constraints

### Layer 3. Live operating state
What is happening now:

- live opportunities
- current deals
- open loops
- overdue follow-ups
- meeting notes
- current drafts
- priority risks

### Critical rule
David should not inherit the full Series-A brain by default.
He should inherit the operating model, then be grounded in a customer-specific knowledge base and memory pod.

## 11. What David can help AdvisorOS sell

David is not just an internal operator. He is also part of the product story.

### David makes AdvisorOS more tangible
Instead of selling generic automation, Series-A can say:

- each customer gets a named commercial operating agent
- that agent is grounded in their business and IP
- that agent helps maintain pipeline continuity, follow-up discipline, and commercially relevant nurturing
- the agent works under an approval-led operating model, not blind autonomy

That is a stronger proposition than generic AI assistance.
It is also more defensible.

## 12. Recommended build order from here

## Workstream A. AdvisorOS core
Build first:

- canonical queue model
- intent taxonomy
- approval layer
- next-best-action engine
- CRM linkage model
- internal review surface

## Workstream B. Unipile operational layer
Build second:

- account registry
- inbox pull jobs
- thread normalisation
- read-only review screen
- draft reply workflow
- approved-send workflow

## Workstream C. HeyReach withdrawal
Build in parallel:

- freeze new logic in HeyReach
- move nurture definitions into AdvisorOS
- move queue ownership into AdvisorOS
- treat HeyReach as a temporary sender only
- reduce campaign reliance over time

## Workstream D. David v1
Then build:

- customer-specific system prompt
- customer memory pod
- customer KB grounding
- customer CRM adapter
- escalation path to Alex
- external-send approval gate

## 13. Recommended commercial positioning

If we explain this properly, the story is powerful.

### Internal framing
Series-A is no longer just operating campaigns. It is building a commercial operating system that can run the same logic across channels and then instantiate that logic inside customer environments.

### Customer framing
AdvisorOS gives each client a named commercial operating agent, grounded in their own business, trained on their own assets, and coordinated through a disciplined commercial system.

### Practical benefit
That means:

- less pipeline drift
- cleaner follow-up
- better use of knowledge assets
- more consistent commercial momentum
- more leverage without losing judgement

## 14. What I recommend doing next

### Immediate next step
Build the **read-only Unipile operational layer** first, then the **draft-first approval workflow**.

That gives us immediate control over WhatsApp and LinkedIn messaging without taking reckless action.

### Then
- move queue ownership into AdvisorOS
- move nurture logic into AdvisorOS
- reduce HeyReach to legacy support
- build David as the first customer-instance commercial operator

## 15. Bottom line

The breakthrough here is not just that Unipile now works.

The breakthrough is that Series-A now has a credible route to:

- centralise multichannel commercial operations
- reduce dependence on HeyReach
- keep the Fractional Flywheel as the governing logic
- turn AdvisorOS into the true operating system
- and make David the first customer-side expression of the same commercial intelligence Alex already provides internally

That is the right strategic path.

Not more tools.
A stronger operating model.

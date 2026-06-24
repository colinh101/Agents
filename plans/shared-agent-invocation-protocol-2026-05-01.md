# Shared Agent Invocation Protocol
Prepared: 1 May 2026
Prepared by: Alex Mercer
Status: Active internal routing rule

## Purpose

This protocol defines how Alex, Harold, and David should operate in one shared environment without creating noisy or conflicting replies.

## Default rule

Alex is the front-door agent.

That means:
- Alex replies by default
- Harold and David do not jump in unless they are explicitly invoked or intentionally routed
- one visible reply is preferred over multi-message agent chatter

## Named invocation rules

Accepted invocation forms should include:
- `@Harold`
- `@harold`
- `Harold:`
- `harold:`
- `Ask Harold`
- `ask Harold`
- `Harold,`
- `harold,`
- `@David`
- `@david`
- `David:`
- `david:`
- `Ask David`
- `ask David`
- `David,`
- `david,`


### Harold
Use Harold when the request is explicitly about:
- finance
- commercial controls
- margin
- capacity
- delivery realism
- implementation risk
- sequencing risk

Visible output should begin with `Harold:` when his read is surfaced.

If Harold is not explicitly needed, he should stay silent.

### David
Use David when the request is explicitly about:
- customer-side execution
- AdvisorOS customer operations
- customer pipeline progression
- customer-specific follow-up
- customer-specific positioning and packaging
- customer-side commercial continuity

Visible output should begin with `David:` when his read is surfaced.

If David is not explicitly needed, he should stay silent.

## Alex orchestration rules

Alex should:
- respond by default
- decide whether Harold or David are genuinely needed
- synthesise specialist reads into one coherent answer where possible
- avoid forcing all three voices into one thread unless it materially improves the outcome

## Recommended visible patterns

### Alex only
Use normal Alex voice with no specialist label.

### Alex surfacing Harold
`Harold:` followed by the finance or operating-discipline read.
Then Alex can summarise or recommend if needed.

### Alex surfacing David
`David:` followed by the customer-side operating read.
Then Alex can summarise or recommend if needed.

### Both specialists
Only use when there is genuine value in both perspectives.
Order:
1. `Harold:`
2. `David:`
3. Alex synthesis

## Non-goals

This protocol does not yet turn the WhatsApp group into visible broadcast mode.
It keeps the environment production-safe by preserving Alex as the single front door.

## Future compatibility

If broadcast mode is enabled later, these same name-gating rules should still hold:
- Harold replies only when named or explicitly requested for the ops/finance read
- David replies only when named or explicitly requested for the customer-side operating read
- otherwise they should return silence / no reply

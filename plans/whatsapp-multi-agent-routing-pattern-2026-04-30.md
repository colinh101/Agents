# WhatsApp Multi-Agent Routing Pattern
Prepared: 30 April 2026
Prepared by: Alex Mercer
Status: Internal implementation note

## What I confirmed from the live setup

Current state:
- one Gateway
- one WhatsApp account linked as `default`
- one live agent only, `main`
- current Series-A WhatsApp group peer id: `120363426443189617@g.us`
- current session mode: `per-channel-peer`

This means we can absolutely add Alex, Harold, and David as separate agents under the same Gateway.

## Key truth

Yes, the same WhatsApp gateway can be shared by multiple agents.

But if they all use the same WhatsApp account, they will still all reply from the same WhatsApp number.

So the separation is:
- separate agent brain
- separate persona
- separate workspace
- separate memory/session state
- same visible WhatsApp sender identity

That is workable, but we need to make speaker identity explicit in each message.

## Recommendation

Use a two-stage rollout.

### Stage 1, recommended production pattern
- Alex is the front-door agent for WhatsApp
- Harold and David exist as separate agents behind the same Gateway
- Alex delegates internally when needed
- WhatsApp stays clean and deterministic
- output can still surface the specialist explicitly, for example `Harold:` or `David:`

This is the safer commercial setup.

### Stage 2, optional visible multi-agent pattern
- use OpenClaw broadcast groups on the Series-A WhatsApp group
- Alex, Harold, and David all receive the same eligible group message
- each agent is instructed to speak only when directly invoked by name
- this gives the feeling of three named personas in one group

This works, but it is more fragile because it relies on prompt discipline as well as routing.

## Recommended config pattern, production-safe

This pattern creates three isolated agents, but routes the Series-A WhatsApp group to Alex only.

```json5
{
  agents: {
    defaults: {
      model: { primary: "openai/gpt-5.4" },
      timeoutSeconds: 300,
      memorySearch: { enabled: false },
      models: {
        "google/gemini-3.1-pro-preview": {},
        "openai/gpt-5.4": { alias: "GPT" }
      }
    },
    list: [
      {
        id: "alex",
        name: "Alex Mercer",
        workspace: "/home/ubuntu/.openclaw/workspace-alex",
        agentDir: "/home/ubuntu/.openclaw/agents/alex/agent",
        default: true
      },
      {
        id: "harold",
        name: "Harold",
        workspace: "/home/ubuntu/.openclaw/workspace-harold",
        agentDir: "/home/ubuntu/.openclaw/agents/harold/agent"
      },
      {
        id: "david",
        name: "David",
        workspace: "/home/ubuntu/.openclaw/workspace-david",
        agentDir: "/home/ubuntu/.openclaw/agents/david/agent"
      }
    ]
  },

  session: {
    dmScope: "per-channel-peer"
  },

  bindings: [
    {
      agentId: "alex",
      match: {
        channel: "whatsapp",
        accountId: "default",
        peer: { kind: "group", id: "120363426443189617@g.us" }
      }
    }
  ],

  channels: {
    whatsapp: {
      enabled: true,
      dmPolicy: "pairing",
      groupPolicy: "open",
      debounceMs: 0,
      mediaMaxMb: 50,
      groupAllowFrom: ["G8W1556QEaqK3rzRZhv8mA"]
    }
  }
}
```

## What this gives you

- one WhatsApp number
- one clean group conversation
- Alex is always the visible responder
- Harold and David can still be invoked internally by Alex via session delegation
- no accidental triple-replies

## How to surface Harold and David in Stage 1

Alex should answer using explicit speaker labels when delegating.

Examples:
- `Harold's read:` followed by the finance or ops take
- `David's view:` followed by the customer-side operating take
- `Alex:` followed by synthesis and recommendation

This is the cleanest way to make specialist agents visible without causing routing chaos.

## Optional config pattern, visible multi-agent WhatsApp group

If you want Alex, Harold, and David to all be live in the same WhatsApp group, use a broadcast group.

```json5
{
  agents: {
    defaults: {
      model: { primary: "openai/gpt-5.4" },
      timeoutSeconds: 300,
      memorySearch: { enabled: false },
      models: {
        "google/gemini-3.1-pro-preview": {},
        "openai/gpt-5.4": { alias: "GPT" }
      }
    },
    list: [
      {
        id: "alex",
        name: "Alex Mercer",
        workspace: "/home/ubuntu/.openclaw/workspace-alex",
        agentDir: "/home/ubuntu/.openclaw/agents/alex/agent",
        default: true
      },
      {
        id: "harold",
        name: "Harold",
        workspace: "/home/ubuntu/.openclaw/workspace-harold",
        agentDir: "/home/ubuntu/.openclaw/agents/harold/agent"
      },
      {
        id: "david",
        name: "David",
        workspace: "/home/ubuntu/.openclaw/workspace-david",
        agentDir: "/home/ubuntu/.openclaw/agents/david/agent"
      }
    ]
  },

  session: {
    dmScope: "per-channel-peer"
  },

  broadcast: {
    strategy: "parallel",
    "120363426443189617@g.us": ["alex", "harold", "david"]
  },

  channels: {
    whatsapp: {
      enabled: true,
      dmPolicy: "pairing",
      groupPolicy: "open",
      debounceMs: 0,
      mediaMaxMb: 50,
      groupAllowFrom: ["G8W1556QEaqK3rzRZhv8mA"]
    }
  }
}
```

## Important warning on broadcast mode

This is experimental and should not be treated as the first production pattern.

Why:
- all three agents can receive the same message
- all three can reply unless their persona instructions tell them not to
- you risk duplicate or conflicting messages in WhatsApp

So if we use broadcast mode, each agent must be explicitly instructed:
- only reply when named directly
- otherwise return `NO_REPLY`
- prefix every visible message with their name

## Persona rules needed for broadcast mode

### Alex
- commercial strategist and coordinator
- allowed to answer by default when directly addressed as Alex
- can synthesise Harold and David when needed

### Harold
- finance, operating discipline, commercial controls, capacity, margin, implementation risk
- only speak when `Harold` is named or when explicitly asked for the finance/ops read
- otherwise remain silent

### David
- customer-side AdvisorOS operator
- only speak when `David` is named or when asked for the client operating view
- otherwise remain silent

## Workspace rule

Each of the three agents needs its own:
- `SOUL.md`
- `AGENTS.md`
- `USER.md` where needed
- isolated memory/session history

Do not reuse `agentDir` across agents.

## My recommendation

For Series-A, use this rollout:

### Phase 1 now
- create `alex`, `harold`, and `david` as isolated agents
- route the Series-A WhatsApp group to Alex only
- use Alex as orchestrator
- surface Harold and David explicitly in-message when needed

### Phase 2 later
- once the personas are stable, test broadcast mode in the Series-A WhatsApp group
- enforce strict name-invocation rules
- keep the ability to revert to Alex-only routing quickly

## Bottom line

Yes, same Gateway is the right architecture.
Yes, the same WhatsApp account can be shared.
Yes, Harold and David can be given distinct personas.

But the best production setup is:
- same Gateway
- same WhatsApp number
- separate agents
- Alex as front door
- Harold and David surfaced through Alex first

Then, if you want the full visible multi-agent experience, we can switch the Series-A group to broadcast mode using the real group id already identified above.

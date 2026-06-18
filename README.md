# Customer Support Assistant — Copilot Studio Agent

> A conversational AI agent built on Microsoft Copilot Studio that handles return policies, answers general customer service questions via platform-managed knowledge indexing, and demonstrates Power Automate workflow integration for order status retrieval.

![Agent Overview](screenshots/01-agent-overview.png)

## Problem

Customer support teams spend significant time answering repetitive questions — return policies, exchange windows, order status — that don't require human judgment. These queries follow predictable patterns but still consume agent bandwidth and create inconsistent response quality.

## Solution

Built a no-code AI agent on Microsoft Copilot Studio (Claude Sonnet 4.6) that handles three core support scenarios:

- **Policy questions** — return and exchange policy answered directly from agent instructions
- **General knowledge** — customer service questions answered via Copilot Studio's built-in knowledge indexing (RAG abstraction over an indexed public website)
- **Order tracking** — simulated order status returned via a connected Power Automate workflow (production implementation would replace the Compose step with a live CRM or OMS API call)

The agent understands natural language variations without rigid trigger phrases, and cites its sources when drawing from the knowledge base. The Wikipedia knowledge source demonstrates the indexing mechanism — a production deployment would replace it with domain-specific documentation such as product manuals, return policy PDFs, or a company FAQ page.

## Architecture

```
User message
  → Copilot Studio (Claude Sonnet 4.6)
    ├── Policy question  → answer from instructions
    ├── Knowledge query  → Copilot Studio knowledge indexing (Wikipedia, platform-managed RAG)
    └── Order status     → Power Automate: Track Order Status flow
                            → Compose → Respond to agent
  → Response to user
```

See [ARCHITECTURE.md](./ARCHITECTURE.md) for full component breakdown and design decisions.

## Demo

### Return policy query
![Return Policy Response](screenshots/02-test-return-policy.png)

### RAG — knowledge source query
![Knowledge Source Response](screenshots/03-test-knowledge.png)

### Order tracking via Power Automate
![Order Tracking Response](screenshots/04-test-order-tracking.png)

### Power Automate flow — all nodes successful
![Power Automate Flow](screenshots/05-power-automate-flow.png)

### Track Order Status tool connected to agent
![Tool Connected](screenshots/06-tool-connected.png)

> Live Loom walkthrough in progress — screenshots above cover all three capabilities end-to-end.

## Tech Stack

![Copilot Studio](https://img.shields.io/badge/Copilot_Studio-Microsoft-0078d4?style=flat-square&logo=microsoftazure)
![Claude Sonnet](https://img.shields.io/badge/Claude-Sonnet_4.6-orange?style=flat-square)
![Power Automate](https://img.shields.io/badge/Power_Automate-Microsoft-0066ff?style=flat-square&logo=microsoftazure)
![Power Platform](https://img.shields.io/badge/Power_Platform-Developer_Environment-742774?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-green?style=flat-square)

## Features

- Natural language understanding — no rigid trigger phrases required
- RAG-style responses with source citations via Copilot Studio's built-in knowledge indexing (no control over embedding model, chunking, or retrieval threshold — managed by the platform)
- Power Automate workflow integration (currently returns a simulated order status — production implementation would replace the Compose step with a live CRM or OMS API call)
- Instruction-based system prompt controls tone, scope, and tool usage
- Tested end-to-end in Copilot Studio test panel

## Getting Started

See [SETUP.md](./SETUP.md) for complete step-by-step instructions to build this from scratch, including the environment alignment requirement and the critical note on creating flows from within Copilot Studio (not externally).

### Prerequisites

- Microsoft account with Copilot Studio access
- Power Platform **Developer** environment (with Dataverse)
- Note: the free/developer tier does not support publishing to a public URL — the Copilot Studio test panel is used for demo purposes

> ⚠️ The flow must be created from inside Copilot Studio → Tools → Agent flow. Flows created directly in Power Automate will not sync to the agent's Workflows tab in the new agent interface.

## Key Decisions & Tradeoffs

**Instructions over Topics:** The legacy Topics approach uses rigid conversation flows triggered by exact phrases. The instruction-based approach gives the agent natural language understanding — it handles varied phrasing without explicit mapping. Topics are de-emphasised in the newer Copilot Studio Agent interface, which defaults to instruction-based orchestration.

**Agent Flow created from within Copilot Studio:** After extensive troubleshooting, discovered that Power Automate flows created externally (even in the same environment, with the correct trigger) do not reliably appear in the Copilot Studio agent's Workflows tab. The only reliable path is creating the flow from inside the Tools section of the agent.

**Environment alignment is non-negotiable:** Copilot Studio agents and their connected flows must live in the same Power Platform environment. The Default environment and Developer environment are separate — even when they share the same display name.

**No live public URL without paid license:** Copilot Studio's free/developer tier supports the test panel and Microsoft Teams channel but requires a paid license (~$200/month) to publish to a public Demo website or custom web embed.

## Lessons Learned

Power Automate flow sync to Copilot Studio Workflows tab is environment-sensitive and interface-sensitive. The new Agent interface only reliably surfaces flows created from within the agent's Tools section — not flows linked from My Flows. Debug by checking: (1) environment ID match, (2) flow trigger type, (3) flow publish status (Draft vs On), (4) creation path.

The Power Platform has two distinct "interfaces" — the new Agent interface (`/agents`) and the classic Copilot interface (`/bots`). Both can coexist in the same environment. The classic interface has a Topics nav item and exposes Power Automate flows differently.

## Status

Active — v1.0 complete. Test panel demo working across all three capabilities. Loom demo pending.

## Development Tools

Built using [Claude Code](https://claude.ai/code) (Anthropic) for agentic development assistance.

## Author

Anurodh Upadhyay · [LinkedIn](https://www.linkedin.com/in/anurodhupadhyay) · upadhyayanurodh@gmail.com

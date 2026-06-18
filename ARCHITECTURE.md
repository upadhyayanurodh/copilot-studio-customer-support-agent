# Architecture

## System Overview

Three-component system: a Copilot Studio agent handles conversation and reasoning; a knowledge source provides RAG retrieval; a Power Automate workflow handles external data retrieval. All components run in the same Power Platform environment.

## Components

| Component | Role | Technology |
|-----------|------|------------|
| Copilot Studio Agent | Conversation orchestration, intent understanding, response generation | Microsoft Copilot Studio (Claude Sonnet 4.6) |
| Knowledge Source | Platform-managed RAG abstraction — retrieves relevant context from indexed web content; embedding model, chunking, and retrieval threshold are controlled by Copilot Studio, not the developer | Copilot Studio Knowledge (public website indexing) |
| Track Order Status | Returns order status when agent calls the tool | Power Automate Agent Flow |

## Data Flow

```
User message
  → Copilot Studio agent (Claude Sonnet 4.6)
    → Model reasons over instructions and message context
      ├── Return/exchange question → answer from instructions
      ├── General customer service question → retrieve from Knowledge (platform-managed indexing)
      └── Order status question → call Track Order Status (Power Automate)
          → Compose action returns order status string
          → Respond to agent action passes result back
    → Agent generates final response
  → User
```

## Infrastructure

Runs entirely on Microsoft Power Platform (cloud). No local server or code required.

| Service | Tier | Region |
|---------|------|--------|
| Copilot Studio | Free (Developer environment) | India |
| Power Automate | Free (Developer environment) | India |
| Power Platform Environment | Developer (with Dataverse) | India |

## Key Design Decisions

**Instructions over Topics:** Used the instruction-based agent approach rather than the Topics/conversation flow approach. Instructions give the agent natural language understanding — it handles phrasing variations without requiring exact trigger phrases. Topics are de-emphasised in the newer Copilot Studio Agent interface, which defaults to instruction-based orchestration.

**Agent Flow created inside Copilot Studio:** The Power Automate flow must be created from within the Copilot Studio Tools section (not externally in Power Automate) for the workflow to appear in the agent's tool registry. Flows created externally in Power Automate do not sync to the Workflows tab in the new agent interface.

**Environment alignment:** Copilot Studio and Power Automate must use the same Power Platform environment. The Developer environment (with Dataverse) is required — flows created in the Default environment are not visible to agents in a separate Developer environment.

**Model selection via platform dropdown:** Claude Sonnet 4.6 is selected through Copilot Studio's model dropdown. The underlying API is managed by Microsoft — there is no direct API access, and parameters such as system prompt passthrough, temperature, and token limits are not directly configurable by the developer.

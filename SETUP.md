# Setup Guide — Building This From Scratch

## What you need before starting

- A **work or school Microsoft account** (Microsoft 365 tenant) — personal Outlook/Hotmail accounts do not have Power Platform admin access and cannot create Developer environments
- Access to [Copilot Studio](https://copilotstudio.microsoft.com) — available on most Microsoft 365 plans; verify at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) that you can sign in
- A **Developer** Power Platform environment (with Dataverse) — the Default environment will not work
- No code, no local dependencies

---

## Step 1 — Verify your Power Platform environment

1. Go to [admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com) → **Environments**
2. Confirm you have a **Developer** environment (Type: Developer, Dataverse: Yes)
3. If not, create one: **+ New** → Type: **Developer** → name it → Create. Note: creating a Developer environment requires the **System Administrator** or **Environment Maker** role in your Microsoft 365 tenant. If the option is greyed out or unavailable, contact your tenant admin. Not all M365 plans include this capability — Microsoft 365 Business Basic does not; Microsoft 365 Business Premium and E3/E5 plans typically do.
4. Note the environment **ID** — you will need this to construct the Copilot Studio URL in Step 2. Found in: Admin Center → click the environment → **Details** → **Environment ID**. It is a GUID in the format `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. Do not confuse this with the environment name — they are different values.

> ⚠️ **Critical:** If you create the Power Automate flow in the Default environment and the Copilot Studio agent in the Developer environment, the flow will NOT appear in the agent's Tools/Workflows list. Both must be in the same environment.

---

## Step 2 — Create the agent in Copilot Studio

> ⚠️ You must use the **classic Copilot Studio interface** (`/bots`), not the new Agent interface (`/agents`). The new interface has a known issue where Agent Flows created externally do not sync to the Workflows tab. The classic interface exposes the **Agent flow** option directly inside Tools and connects it reliably.

1. Navigate to: `https://copilotstudio.microsoft.com/environments/[your-developer-environment-id]/bots`
2. Confirm the environment name in the top right matches your **Developer environment** (not Default)
3. Click **"Create blank agent"**
4. Name: `Customer Support Assistant` → click **Create**
5. Wait for **"Setting up..."** to complete (~1-2 minutes)
6. Select model: **Claude Sonnet 4.6** — model availability varies by region; this build used Claude Sonnet 4.6 in the India region

---

## Step 3 — Add instructions

1. On the Overview page, click **Edit** next to **Instructions**
2. Paste:

```
You are a friendly customer support agent for an electronics retailer. You help customers with:
- Return policy: returns are allowed within 30 days of purchase with original receipt
- Exchanges: allowed within 15 days for items in original condition
- Order tracking: use the Track Order Status tool when asked about order status

Always be concise and ask clarifying questions if the customer's issue is unclear.
```

3. Click **Save**

![Agent overview showing instructions panel](./screenshots/01-agent-overview.png)
*Agent overview after adding instructions — your classic `/bots` interface will look similar; the right panel shows Skills, Tools, Knowledge, and Connected agents.*

---

## Step 4 — Add a knowledge source

1. Click **Knowledge** in the top nav → **+ Add knowledge**
2. Select **Public websites**
3. Enter URL: `https://en.wikipedia.org/wiki/Customer_service`
4. Click **Add** → wait for status to show **Ready** (~1-2 minutes)

> This enables Copilot Studio's built-in knowledge indexing (a platform-managed RAG abstraction). The Wikipedia URL demonstrates the mechanism — a production deployment would replace this with domain-specific documentation such as product manuals, return policy PDFs, or a company FAQ page. You have no direct control over the embedding model, chunking strategy, or retrieval threshold; these are managed by the platform.

---

## Step 5 — Create the Track Order Status tool

> ⚠️ **Do NOT create this flow in Power Automate directly.** You must create it from inside Copilot Studio for it to appear in the agent's tool registry.

> ⚠️ **New designer:** When Power Automate opens, check the top right for a **"New designer"** toggle. If it is **On**, turn it **Off** — the steps below assume the classic canvas with visible "+" buttons between nodes. The New designer changes the interaction model and the instructions will not match.

1. Click **Tools** in the top nav
2. Click **Agent flow** (not Connectors, not MCP)
3. You are now on the Power Automate canvas — the trigger **"When an agent calls the flow"** is pre-set
4. Click **"+"** below the trigger → search **Compose** → select it
5. In Compose **Inputs**, type: `Order #12345 is currently in transit. Expected delivery: 3 days.`
6. Click **"+"** below Compose → search **Respond** → select **"Respond to the agent"**. ⚠️ Some tenants show this as **"Return value(s) to Power Virtual Agents"** — this is the same action under an older name; select whichever appears.
7. Click **"+ Add an output"** → select **Text**
   - Name: `OrderStatus`
   - Value: click the lightning bolt → select **Outputs** from Compose
8. Click **Publish** (top right) — do NOT just save as draft
9. Wait for **"Agent flow published successfully"**
10. Click **Back** to return to Copilot Studio

![Power Automate flow with all nodes successful](./screenshots/05-power-automate-flow.png)
*What the completed flow looks like after a successful test run — all three nodes (When an agent calls the flow → Compose → Respond to the agent) showing green checkmarks.*

---

## Step 6 — Connect the tool to the agent

1. Back in Copilot Studio → **Tools** tab
2. Your flow appears automatically — click it. If it does not appear: (1) confirm you are still in the same Developer environment (check the environment name in the top right), (2) confirm you clicked **Publish** not **Save draft** in Step 5, (3) do a hard refresh (Cmd+Shift+R on Mac / Ctrl+Shift+R on Windows) and try again.
3. Update **Description** to: `Use this tool when the user asks about order status, order tracking, or where their order is.`
4. Set **"When this tool may be used"**: Agent may use this tool at any time
5. Click **Save**

![Track Order Status tool connected to agent](./screenshots/06-tool-connected.png)
*Tool configuration after saving — Name, Description, Agent flow link, and "Available to: Customer Support Assistant" all confirmed.*

---

## Step 7 — Test the agent

Click **Test** (top right) and verify all three capabilities:

| Test input | Expected behaviour |
|---|---|
| `What is your return policy` | Returns 30-day return policy from instructions |
| `What is customer service?` | Retrieves answer from Wikipedia knowledge source with citation |
| `Where is my order` | Calls Track Order Status flow and returns order status |

![Return policy response in test panel](./screenshots/02-test-return-policy.png)
*Return policy query — agent answers from instructions with formatted bullet points.*

![Knowledge source response with citation](./screenshots/03-test-knowledge.png)
*Knowledge query — agent retrieves from the indexed Wikipedia page and surfaces the source reference.*

![Order tracking response via Power Automate](./screenshots/04-test-order-tracking.png)
*Order tracking query — agent calls the Track Order Status flow and returns the simulated order status.*

---

## Step 8 — Publish (requires paid license)

Publishing to external channels (Demo website, web embed) requires a paid Copilot Studio license (~$200/month per tenant).

Without a paid license:
- The **Test panel** in Copilot Studio is fully functional for demos
- **Microsoft Teams** channel can be added within your Microsoft 365 tenant at no extra cost if your org has M365 E3/E5

To publish to Teams:
1. Click the **⋯** overflow menu in the top nav (may show as **+2** or similar depending on window width) → **Channels**
2. Select **Microsoft Teams** → **Add channel**

---

## Token / Credential Rotation Reference

This project has no time-limited tokens. The Power Automate flow uses no external API keys. If the agent stops responding correctly:

1. Check the flow status: Power Automate → My flows → Track Order Status → confirm Status is **On**
2. Check the knowledge source: Copilot Studio → Knowledge → confirm status is **Ready** (re-index if needed)
3. Confirm both Copilot Studio and Power Automate are in the same environment

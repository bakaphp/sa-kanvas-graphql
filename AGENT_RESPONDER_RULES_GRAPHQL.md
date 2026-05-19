# Kanvas Agent Responder Rules GraphQL

This guide explains how OpenClaw runtime agents should wire a Kanvas AI Agent to auto-reply to inbound Twilio SMS or Mailgun email messages through Kanvas Ecosystem API, using GraphQL against a running instance.

This is a runtime API guide, not a repository-editing guide. Do not modify application source code. Do not hardcode ids. Always discover the active registry in the target environment.

## Verified Corrections To Common Drafts

Use these corrections when configuring Twilio or Mailgun responder rules:

- `createReceiverWebhook` exists in `graphql/schemas/WorkFlow/receivers.graphql`; use GraphQL to create webhook receivers when available.
- The receiver list query is `receiverWebhooks`, not `receivers`.
- `setAppSetting` and `setCompanySetting` require `input: ModuleConfigInput!`; they do not accept direct `key` and `value` arguments.
- `setCompanySetting` requires the company UUID in `entity_uuid`, not the numeric company id.
- `systems_modules_id` must be discovered with `systemModels`; do not assume `12`.
- `actions(where:)` can filter by `id` or `name`, but not by `model_name`; query likely candidates and filter client-side by `model_name`.
- For Twilio outbound replies, the responder uses company-level Twilio credentials through `Client::getInstanceByCompany()`. Set Twilio responder credentials on the company unless the operator confirms a different deployment convention.
- The workflow action registry is seeded outside GraphQL. If an action is missing, stop and ask the operator to sync/register workflow actions; do not invent a create action mutation.

## When To Use

Use this guide when the operator wants a specific Kanvas Agent to receive incoming SMS or email from a configured phone number/inbox and respond automatically through the matching workflow:

- Twilio inbound SMS to AI Agent response.
- Mailgun inbound email to AI Agent response.
- Creating or updating the workflow rule that fires on `after-adding-message-to-channel`.
- Creating or reusing the webhook receiver URL for the inbound provider.

## Required Inputs

Refuse to proceed if any required field is missing.

| Field | Required | Example | Notes |
| --- | --- | --- | --- |
| `channel` | yes | `twilio` or `mailgun` | Connector to wire. |
| `KANVAS_GRAPHQL_ENDPOINT` | yes | `https://api.example.com/graphql` | Runtime endpoint. |
| `environment` | yes | `local`, `development`, `staging`, `production` | Never infer silently. |
| `KANVAS_ADMIN_KEY` | yes | `****abcd` | Mask in all responses. |
| `KANVAS_COMPANY_BRANCH_ID` | yes | `15` | Header context. |
| `app_id` / `KANVAS_APP_ID` | yes | `42` | App context. |
| `company_id` / `KANVAS_COMPANY_ID` | yes | `7` | Tenant scope. |
| `company_uuid` | yes for company settings | `...` | Query by company id if not provided. |
| `agent_id` | yes | `91` | Default Agent that answers. |
| `twilio_account_sid` | if Twilio | `AC...` | Secret; never print after setting. |
| `twilio_auth_token` | if Twilio | `...` | Secret; never print after setting. |
| `twilio_from_number` | if Twilio | `+18005551234` | E.164 outbound sender. |
| `mailgun_signing_key` | if Mailgun | `...` | Secret; set only if deployment validates it. |
| `inbox_or_number_mapping` | optional | `{ "+18005551234": { "agent_id": 91 } }` | Route specific numbers/inboxes to agents. |
| `business_hours_delay_minutes` | optional | `60` | Off-hours hold time if the deployment uses support-mode delay settings. |

## Required Context Confirmation

Before any GraphQL request, state and confirm:

```text
Active Kanvas GraphQL context to use:
- endpoint: <KANVAS_GRAPHQL_ENDPOINT>
- environment: <local|development|staging|production>
- company id: <KANVAS_COMPANY_ID>
- company uuid: <company_uuid>
- company branch id: <KANVAS_COMPANY_BRANCH_ID>
- app id: <KANVAS_APP_ID>
- user id: <KANVAS_USER_ID if available>
- admin key: ****abcd
```

Before any mutation, require explicit confirmation of endpoint, company/company branch, mutation name, affected entity, and exact variables. In production, require an additional confirmation that live auto-replies may be enabled or changed.

## Runtime Headers

Use these headers unless the target deployment documents different names:

```bash
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-H "X-Kanvas-App: $KANVAS_APP_ID" \
-H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
-H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID"
```

Never print the full value of `KANVAS_ADMIN_KEY`, `TWILIO_AUTH_TOKEN`, or `MAILGUN_WEBHOOK_SIGNING_KEY`.

## Step 0 - Discover Company UUID

`setCompanySetting` requires `entity_uuid`. If the operator only gives `company_id`, query the company first.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query CompanyById($id: Mixed!) { companies(first: 1, where: { column: ID, operator: EQ, value: $id }) { data { id uuid name } } }",
  "variables": { "id": 7 }
}
JSON
```

Confirm the returned company name matches the intended tenant before changing settings or rules.

## Step 1 - Discover Workflow Actions

Always run discovery first. Action ids vary by environment.

### Query Likely Twilio Actions

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListTwilioActions { actions(first: 100, where: { column: NAME, operator: LIKE, value: \"%Twilio%\" }, orderBy: [{ column: NAME, order: ASC }]) { paginatorInfo { total currentPage hasMorePages } data { id name model_name } } }",
  "variables": {}
}
JSON
```

For Twilio, record:

```text
WEBHOOK_ACTION_ID: model_name = Kanvas\Connectors\Twilio\Webhooks\ProcessTwilioWebhookJob
RESPONDER_ACTION_ID: model_name = Kanvas\Connectors\Twilio\Workflows\AgentChannelResponderActivity
```

Important: in this inspected branch, `KanvasWorkflowSynActionCommand` includes `Kanvas\Connectors\Twilio\Workflows\AgentChannelResponderActivity`, but `ProcessTwilioWebhookJob` was not found in the command's registered action list. Some environments may still have it from data seeding or custom deployment. Query first. If the Twilio webhook action is missing, stop and ask the operator to register/sync it for that environment.

### Query Likely Mailgun Actions

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListMailgunActions { actions(first: 100, where: { column: NAME, operator: LIKE, value: \"%Mailgun%\" }, orderBy: [{ column: NAME, order: ASC }]) { paginatorInfo { total currentPage hasMorePages } data { id name model_name } } }",
  "variables": {}
}
JSON
```

For Mailgun, record:

```text
WEBHOOK_ACTION_ID: model_name = Kanvas\Connectors\Mailgun\Webhooks\AgentProcessEmailWebhookJob
RESPONDER_ACTION_ID: model_name = Kanvas\Connectors\Mailgun\Workflows\AgentChannelResponderActivity
```

If either required action is missing, stop. There is no GraphQL `createWorkflowAction` mutation in this schema.

## Step 2 - Discover Lead System Module

Rules for AI responder workflows should target the Lead system module. Do not hardcode `systems_modules_id`.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query LeadSystemModule { systemModels(first: 20, where: { column: MODEL_NAME, operator: EQ, value: \"Kanvas\\\\Guild\\\\Leads\\\\Models\\\\Lead\" }) { data { id uuid name slug model_name } } }",
  "variables": {}
}
JSON
```

Record the returned `id` as `LEAD_SYSTEM_MODULE_ID`. If no record is found, stop and ask the operator to seed system modules for the app.

## Step 3 - Discover Existing Receivers

Reuse an existing active receiver for the same `action.id` and company/app context instead of creating duplicates.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListReceiverWebhooks($first: Int!) { receiverWebhooks(first: $first) { data { id uuid name description url is_active run_async configuration company { id name } action { id name model_name } } paginatorInfo { total hasMorePages } } }",
  "variables": { "first": 50 }
}
JSON
```

The public receiver URL is returned by the `url` field and has this form:

```text
https://<host>/v1/receiver/<uuid>
```

## Step 4 - Discover Existing Responder Rules

Use the discovered `LEAD_SYSTEM_MODULE_ID`.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListResponderRules($moduleId: Mixed!) { rules(first: 50, where: { column: SYSTEMS_MODULES_ID, operator: EQ, value: $moduleId }) { data { id name pattern is_async params conditions { attribute_name operator value } workflowActions { weight activity { action { id name model_name } } } } } }",
  "variables": { "moduleId": 12 }
}
JSON
```

If a rule already targets the desired channel and responder activity, prefer `updateRule` over `createRule`.

## Step 5 - Set Connector Credentials And Settings

These are mutations and require explicit confirmation. Do not echo secret values after execution.

### Twilio Company Settings

The Twilio responder sends replies through company-level credentials:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation SetCompanySetting($input: ModuleConfigInput!) { setCompanySetting(input: $input) }",
  "variables": {
    "input": {
      "entity_uuid": "<company_uuid>",
      "key": "TWILIO_ACCOUNT_SID",
      "value": "<twilio_account_sid>",
      "public": false
    }
  }
}
JSON
```

Repeat for:

```json
{ "entity_uuid": "<company_uuid>", "key": "TWILIO_AUTH_TOKEN", "value": "<twilio_auth_token>", "public": false }
{ "entity_uuid": "<company_uuid>", "key": "twilio_from_phone_number", "value": "+18005551234", "public": false }
```

Optional company settings:

```json
{ "entity_uuid": "<company_uuid>", "key": "twilio_batch_delay_seconds", "value": 3, "public": false }
{ "entity_uuid": "<company_uuid>", "key": "allow_session_hijack", "value": "1", "public": false }
```

Only set `allow_session_hijack` when the operator explicitly needs test-number overriding.

### Mailgun App Setting

The schema and enum expose `MAILGUN_WEBHOOK_SIGNING_KEY`. Set it if the deployment validates Mailgun webhooks with this app setting.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation SetAppSetting($input: ModuleConfigInput!) { setAppSetting(input: $input) }",
  "variables": {
    "input": {
      "key": "MAILGUN_WEBHOOK_SIGNING_KEY",
      "value": "<mailgun_signing_key>",
      "public": false
    }
  }
}
JSON
```

Mailgun outbound replies use Kanvas notification mail configuration and the `agent-email-response` template. Confirm mail delivery configuration separately if replies are not delivered.

## Step 6 - Create Or Reuse Receiver Webhook

Only create a new receiver if Step 3 found no active receiver for the required webhook action.

### Twilio Receiver

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateReceiverWebhook($input: ReceiverWebhookInput!) { createReceiverWebhook(input: $input) { id uuid name url is_active run_async configuration action { id name model_name } } }",
  "variables": {
    "input": {
      "action_id": 123,
      "name": "Twilio AI Responder Receiver",
      "description": "Inbound Twilio SMS receiver for AI responder workflow.",
      "configuration": {},
      "is_active": true,
      "run_async": true
    }
  }
}
JSON
```

Register the returned `url` in Twilio:

```text
Twilio Console -> Phone Numbers -> Active Numbers -> select number -> Messaging -> A MESSAGE COMES IN -> Webhook = <url>, method HTTP POST
```

### Mailgun Receiver

Mailgun may use `configuration.user_id` as the default sender/user when the email does not resolve to a known Kanvas user.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateReceiverWebhook($input: ReceiverWebhookInput!) { createReceiverWebhook(input: $input) { id uuid name url is_active run_async configuration action { id name model_name } } }",
  "variables": {
    "input": {
      "action_id": 456,
      "name": "Mailgun AI Responder Receiver",
      "description": "Inbound Mailgun email receiver for AI responder workflow.",
      "configuration": { "user_id": 10 },
      "is_active": true,
      "run_async": true
    }
  }
}
JSON
```

Register the returned `url` in Mailgun:

```text
Mailgun -> Receiving -> Routes -> Create Route
Expression: match_recipient("^.*@<domain>$")
Actions: forward("<url>") and store()
Priority: 10
```

## Step 7 - Create Or Update Workflow Rule

The rule fires on the channel event `after-adding-message-to-channel` and routes the new message to the responder activity.

### Responder Params

| Key | Type | Twilio | Mailgun | Notes |
| --- | --- | --- | --- | --- |
| `agent_id` | int | yes | yes | Default Agent id when no mapping matches. |
| `channelAgentMapping` | object | yes | yes | `{ "<chat_jid>": { "agent_id": <id> } }`; phone number for SMS, email channel slug/address for Mailgun depending on runtime payload. |
| `channelId` | string[] | yes | accepted but not enforced by Mailgun activity | Twilio allow-list when `filterByChannel` is true. |
| `filterByChannel` | bool | yes | ignored | If true, Twilio drops messages whose `chat_jid` is not in `channelId`. |
| `batchDelaySeconds` | int | indirect | ignored | Twilio batching is handled by the webhook job and company setting `twilio_batch_delay_seconds`; include only when deployment-specific logic expects it. |
| `slowDownApiResponseTime` | int | ignored | yes | Mailgun sleep before sending the reply; default 5 seconds. |

Do not put `message`, `user`, `app`, or `company` in rule params. They are injected by the workflow event.

### Twilio Rule

Use `LEAD_SYSTEM_MODULE_ID` and `RESPONDER_ACTION_ID` discovered earlier. Keep the `lead.ai_mode_enabled = 1` condition unless the operator explicitly opts out.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateTwilioResponderRule($input: CreateRuleInput!) { createRule(input: $input) { id name pattern is_async params conditions { attribute_name operator value } workflowActions { weight activity { action { id name model_name } } } } }",
  "variables": {
    "input": {
      "name": "Twilio AI Responder",
      "description": "Auto-reply inbound SMS with AI agent.",
      "rules_types_id": "1",
      "systems_modules_id": "12",
      "companies_id": "7",
      "pattern": "1 AND 2",
      "is_async": true,
      "params": {
        "agent_id": 91,
        "channelAgentMapping": {
          "+18005551234": { "agent_id": 91 }
        },
        "channelId": ["+18005551234"],
        "filterByChannel": false
      },
      "conditions": [
        { "attribute_name": "message.message_types_id", "operator": "EQUAL", "value": "twilio-sms" },
        { "attribute_name": "lead.ai_mode_enabled", "operator": "EQUAL", "value": "1" }
      ],
      "actions": [
        { "action_id": "789", "weight": 1 }
      ]
    }
  }
}
JSON
```

### Mailgun Rule

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateMailgunResponderRule($input: CreateRuleInput!) { createRule(input: $input) { id name pattern is_async params conditions { attribute_name operator value } workflowActions { weight activity { action { id name model_name } } } } }",
  "variables": {
    "input": {
      "name": "Mailgun AI Responder",
      "description": "Auto-reply inbound emails with AI agent.",
      "rules_types_id": "1",
      "systems_modules_id": "12",
      "companies_id": "7",
      "pattern": "1 AND 2 AND 3",
      "is_async": true,
      "params": {
        "agent_id": 91,
        "channelAgentMapping": {
          "sales@example.com": { "agent_id": 91 }
        },
        "slowDownApiResponseTime": 5
      },
      "conditions": [
        { "attribute_name": "message.message_types_id", "operator": "EQUAL", "value": "mailgun-email" },
        { "attribute_name": "lead.ai_mode_enabled", "operator": "EQUAL", "value": "1" },
        { "attribute_name": "channel.communication_type", "operator": "EQUAL", "value": "email" }
      ],
      "actions": [
        { "action_id": "790", "weight": 1 }
      ]
    }
  }
}
JSON
```

Valid `RuleConditionOperator` enum values:

```text
EQUAL
NOT_EQUAL
GREATER_THAN
GREATER_THAN_OR_EQUAL
LESS_THAN
LESS_THAN_OR_EQUAL
IN
NOT_IN
MATCHES
```

The API stores operators as symbols such as `==` and `!=` in responses.

## Step 8 - Verify Receiver Health

Twilio smoke test:

```bash
curl -sS -o /dev/null -w "%{http_code}\n" \
  -X POST "<receiver_url>" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "From=+15551112222" \
  --data-urlencode "To=+18005551234" \
  --data-urlencode "Body=ping" \
  --data-urlencode "SmsMessageSid=SM_TEST" \
  --data-urlencode "AccountSid=AC_TEST"
```

Mailgun smoke test:

```bash
curl -sS -o /dev/null -w "%{http_code}\n" \
  -X POST "<receiver_url>" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "sender=customer@example.com" \
  --data-urlencode "recipient=sales@example.com" \
  --data-urlencode "subject=Test" \
  --data-urlencode "body-plain=ping"
```

Expect HTTP 200 from the receiver endpoint. If the endpoint returns 500, check receiver history and Laravel logs.

## Step 9 - Verify Workflow Execution

Query receiver history:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ReceiverHistory { workflowReceiverHistory(first: 10, orderBy: [{ column: CREATED_AT, order: DESC }]) { data { id uuid status url created_at receiver { id name action { id name model_name } } } } }",
  "variables": {}
}
JSON
```

The inspected schema defines the `Workflow` type but does not expose a generic `workflows(...)` query. Verify workflow execution through receiver history, resulting Lead/Message records, queue status, failed jobs, and Laravel logs. If a deployment exposes an environment-specific workflow history query, use it only after confirming it exists in that schema.

## Update Or Disable

Update a rule:

```graphql
mutation UpdateRule($id: ID!, $input: UpdateRuleInput!) {
  updateRule(id: $id, input: $input) { id name is_async params }
}
```

Delete a rule only after explicit confirmation:

```graphql
mutation DeleteRule($id: ID!) {
  deleteRule(id: $id)
}
```

Pause a receiver without deleting it:

```graphql
mutation UpdateReceiverWebhook($id: ID!, $input: UpdateReceiverWebhookInput!) {
  updateReceiverWebhook(id: $id, input: { is_active: false }) { id name is_active }
}
```

Do not delete connector credentials to disable the responder. Credentials may be shared by other workflows.

## Failure Modes

- Action discovery returns no required action: registry is not seeded for the environment; ask the operator to run/sync workflow actions.
- `createReceiverWebhook` is unavailable: the target deployment has an older schema; ask for deployment/schema confirmation before falling back to SSH/Tinker.
- `lead.ai_mode_enabled = 0`: AI responder rule should not fire.
- `Message is from the owner of the phone tied to the agent`: inbound message has `from_me = true`; it is treated as operator-owned traffic.
- `No agent ID found for this channel`: no `agent_id` and no matching `channelAgentMapping` entry.
- `Lead turned off AI agent responses`: lead is muted for AI replies.
- Twilio credentials error: company settings `TWILIO_ACCOUNT_SID` or `TWILIO_AUTH_TOKEN` are missing or invalid.
- Twilio from number error: company setting `twilio_from_phone_number` is missing or not a valid configured sender.
- Mailgun reply not delivered: confirm outbound mail configuration and the `agent-email-response` template.
- No response but webhook succeeded: check queue workers, failed jobs, Redis/cache connectivity, and workflow history.
- Rule pattern validation error: `pattern` must reference exactly the provided condition indexes.

## Security Guardrails

- Never print or log `TWILIO_AUTH_TOKEN`, `MAILGUN_WEBHOOK_SIGNING_KEY`, or full `KANVAS_ADMIN_KEY`.
- Never create a responder rule without `lead.ai_mode_enabled = 1` unless the operator explicitly opts out.
- Never hardcode `WEBHOOK_ACTION_ID`, `RESPONDER_ACTION_ID`, `LEAD_SYSTEM_MODULE_ID`, company id, branch id, app id, or user id.
- Never silently reuse runtime context from a previous task.
- Never create duplicate active receivers for the same action/company/app unless the operator explicitly confirms why.
- Production mutations require a second explicit confirmation.

## Completion Output

When done, return a single JSON object to the caller with masked secrets omitted:

```json
{
  "channel": "twilio",
  "receiver_url": "https://.../v1/receiver/<uuid>",
  "webhook_action_id": 123,
  "responder_action_id": 789,
  "lead_system_module_id": 12,
  "rule_id": 1234,
  "verification": {
    "receiver_http_status": 200,
    "receiver_history_status": "success",
    "workflow_completed": true,
    "reply_delivered": true
  },
  "notes": "Any caveats, such as working-hours delay active or action registry missing Twilio webhook job."
}
```

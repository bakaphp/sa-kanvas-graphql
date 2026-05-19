# Kanvas Workflow Receivers GraphQL

This guide documents runtime interaction with `graphql/schemas/WorkFlow/receivers.graphql` for Workflow webhook receivers in Kanvas Ecosystem API.

This is not `graphql/schemas/Guild/leadReceiver.graphql`. Guild LeadReceiver routes leads to users, agents, rotations, templates, and CRM workflows. Workflow receivers create webhook endpoints and track webhook call history for Workflow actions.

## Schema Summary

`WorkflowReceiver` represents a webhook receiver attached to a workflow action:

```graphql
type WorkflowReceiver {
  id: ID!
  uuid: String!
  name: String!
  description: String
  url: String
  is_active: Boolean!
  run_async: Boolean!
  configuration: Mixed
  company: Company
  action: WorkflowAction!
  webhookCalls: [WorkflowReceiversHistory!]
  created_at: DateTime
  updated_at: DateTime
}
```

`WorkflowReceiversHistory` represents a received webhook call attempt:

```graphql
type WorkflowReceiversHistory {
  id: ID!
  uuid: String!
  receiver: WorkflowReceiver
  status: String
  url: String
  headers: Mixed
  payload: Mixed
  results: Mixed
  exception: Mixed
  created_at: DateTime
}
```

The generated receiver URL is based on the API app URL and receiver UUID:

```text
/v1/receiver/<receiver_uuid>
```

Treat receiver URLs as operational endpoints. Do not expose them publicly in responses unless the user explicitly asks and the active context has been confirmed.

## Required Runtime Context

Before any request, state and confirm:

```text
Active Kanvas GraphQL context to use:
- endpoint: <KANVAS_GRAPHQL_ENDPOINT>
- environment: <local|development|staging|production>
- company id: <KANVAS_COMPANY_ID>
- company branch id: <KANVAS_COMPANY_BRANCH_ID>
- app id: <KANVAS_APP_ID>
- user id: <KANVAS_USER_ID>
- admin key: ****abcd
```

Runtime behavior observed in the backend:

- Mutations use the authenticated user's current company.
- Mutations use the bound/current app context.
- Queries are scoped by app and company through `fromApp`, `fromCompany`, and builder filters.
- `receiverWebhooks` is guarded with `@guard`.
- Create, update, and delete mutations are guarded with `@guardByAdmin`.

Never assume company, branch, app, or user context. Do not reuse previous context without confirmation.

## Inputs

```graphql
input ReceiverWebhookInput {
  action_id: Int!
  name: String!
  description: String
  configuration: Mixed
  is_active: Boolean
  run_async: Boolean
}
```

```graphql
input UpdateReceiverWebhookInput {
  action_id: Int
  name: String
  description: String
  configuration: Mixed
  is_active: Boolean
  run_async: Boolean
}
```

Runtime notes:

- `action_id` must reference an existing `WorkflowAction`.
- `configuration` is JSON-like `Mixed` data. Prefer an object, not an encoded JSON string.
- `is_active` defaults to true when omitted on create.
- `run_async` defaults to true when omitted on create.
- Use `run_async: true` for normal webhook processing unless the user explicitly needs synchronous behavior.

## Query Receiver Webhooks

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ReceiverWebhooks($first: Int!, $page: Int) { receiverWebhooks(first: $first, page: $page) { data { id uuid name description url is_active run_async configuration action { id name } created_at updated_at } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "first": 25,
    "page": 1
  }
}
JSON
```

Use this query before updating or deleting to confirm the target receiver belongs to the expected company/app context.

## Query Receiver Status Values

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ReceiverStatus { receiverStatus }",
  "variables": {}
}
JSON
```

Known enum values are:

```text
PENDING
SUCCESS
FAILED
```

## Query Webhook Call History

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ReceiverHistory($first: Int!, $page: Int) { workflowReceiverHistory(first: $first, page: $page, orderBy: [{ column: CREATED_AT, order: DESC }]) { data { id uuid status url created_at receiver { id uuid name action { id name } } } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "first": 25,
    "page": 1
  }
}
JSON
```

Do not dump `headers`, `payload`, `results`, or `exception` by default. They may contain PII, tokens, customer data, or integration payloads. Summarize status, receiver, action, created date, and error category unless the user explicitly asks for raw details.

## Query A Specific Webhook Call With Details

Only use this after the user confirms that raw webhook payload inspection is allowed.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ReceiverHistoryById($id: Mixed!) { workflowReceiverHistory(first: 1, where: { column: ID, operator: EQ, value: $id }) { data { id uuid status url headers payload results exception created_at receiver { id uuid name } } } }",
  "variables": {
    "id": 123
  }
}
JSON
```

If the server rejects the where shape or scalar, inspect the active schema's generated `where` input type and retry with the exact Lighthouse operator/column syntax supported by that deployment.

## Create Receiver Webhook

Mutation confirmation is required before execution.

```text
Confirm Workflow Receiver GraphQL mutation:
- endpoint: <endpoint>
- environment: <environment>
- company id: <company id>
- company branch id: <branch id>
- app id: <app id>
- user id: <user id>
- mutation: createReceiverWebhook
- affected entity: WorkflowReceiver webhook endpoint
- action_id: <workflow action id>
- receiver name: <name>
- is_active: <true|false>
- run_async: <true|false>
- configuration: <exact JSON>

Reply explicitly that you confirm executing this mutation.
```

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateReceiverWebhook($input: ReceiverWebhookInput!) { createReceiverWebhook(input: $input) { id uuid name description url is_active run_async configuration action { id name } } }",
  "variables": {
    "input": {
      "action_id": 1,
      "name": "CRM Lead Intake Receiver",
      "description": "Receives lead intake payloads for the confirmed company context.",
      "configuration": {
        "source": "crm",
        "expected_payload": "lead_intake",
        "notes": "Runtime configuration only. Do not store secrets here."
      },
      "is_active": true,
      "run_async": true
    }
  }
}
JSON
```

Do not place bearer tokens, signing secrets, admin keys, or customer secrets in `configuration` unless the API explicitly supports encrypted secret storage and the user confirms that behavior.

## Update Receiver Webhook

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation UpdateReceiverWebhook($id: ID!, $input: UpdateReceiverWebhookInput!) { updateReceiverWebhook(id: $id, input: $input) { id uuid name description url is_active run_async configuration action { id name } } }",
  "variables": {
    "id": 123,
    "input": {
      "name": "CRM Lead Intake Receiver",
      "description": "Updated receiver description.",
      "configuration": {
        "source": "crm",
        "expected_payload": "lead_intake"
      },
      "is_active": true,
      "run_async": true
    }
  }
}
JSON
```

Before updating, query the receiver by id or list candidates and confirm it belongs to the expected app/company context.

## Delete Receiver Webhook

```graphql
mutation DeleteReceiverWebhook($id: ID!) {
  deleteReceiverWebhook(id: $id)
}
```

Deleting is destructive and requires additional confirmation. The backend refuses to delete a receiver that already has webhook calls and returns:

```text
Cannot delete a receiver webhook that has been used. Use force delete with cascade to remove it along with its call history
```

There is no force-delete mutation in this schema. If a used receiver should no longer accept traffic, prefer setting `is_active: false` after confirmation.

## Raw HTTP Example

```http
POST /graphql HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
X-Kanvas-App: <KANVAS_APP_ID>
X-Kanvas-Key: <KANVAS_ADMIN_KEY>
X-Kanvas-Location: <KANVAS_COMPANY_BRANCH_ID>

{
  "query": "query ReceiverStatus { receiverStatus }",
  "variables": {}
}
```

When showing this to a user, mask the key:

```text
X-Kanvas-Key: ****abcd
```

## Response Handling

For successful queries, summarize:

- receiver id, uuid, name, active state, async state, action id/name, and URL when relevant.
- history id, status, receiver name, action name, and created date.
- counts and pagination information.

For GraphQL errors, show:

- `message`
- `path`
- validation field, if present
- HTTP status

Avoid dumping raw `headers`, `payload`, `results`, or `exception` unless the user explicitly requests raw debugging output and confirms the context.

## Common Errors And Fixes

- `Cannot query field "receiverWebhooks"`: wrong deployment, stale Lighthouse schema cache, or the schema is not loaded.
- `Cannot query field "workflowReceiverHistory"`: wrong API version or stale schema cache.
- `Unauthorized` or `Unauthenticated`: missing/invalid `X-Kanvas-Key`, missing app header, expired token, or user lacks guard access.
- `Forbidden` or admin guard failure: create/update/delete requires admin.
- `WorkflowAction not found`: `action_id` does not exist in the active environment.
- Empty results: wrong app/company/branch context or current user company mismatch.
- Delete validation failure: receiver has call history; deactivate instead of deleting.
- Malformed `configuration`: send an object through GraphQL variables, not a stringified JSON blob.
- Local Docker issues: use the host-reachable endpoint (`http://localhost:<port>/graphql` or the configured reverse proxy), not a container-only hostname unless running curl inside the container network.
- Queue side effects missing: receiver processing may run asynchronously; check queue workers, failed jobs, Redis/cache connectivity, and Laravel logs.

## Safety Checklist

Before any mutation:

- Confirm endpoint and environment.
- Confirm company, branch, app, and user context.
- Confirm `action_id` maps to the intended workflow action.
- Confirm the exact receiver id/name and payload.
- In production, require an additional warning and explicit confirmation.
- Never expose the full admin key or runtime token.
- Never mix Workflow Receiver docs with Guild LeadReceiver docs.

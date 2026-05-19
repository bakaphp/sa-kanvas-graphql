# Sales Assist Kanvas GraphQL OpenClaw Runtime Skill

This global OpenClaw runtime skill helps agents safely interact with running Kanvas Ecosystem API instances through GraphQL.

It is not a repository-development skill. It is for runtime API calls only.

Installed location:

```text
~/.openclaw/skills/sa-kanvas-graphql/
```

Files:

```text
~/.openclaw/skills/sa-kanvas-graphql/SKILL.md
~/.openclaw/skills/sa-kanvas-graphql/README.md
```

## Install

Create the global skill directory and place `SKILL.md` and `README.md` inside it:

```bash
mkdir -p ~/.openclaw/skills/sa-kanvas-graphql
```

This skill is self-contained and does not require GraphQL, HTTP, curl, API, or JSON helper skills.

## Use With OpenClaw

Ask OpenClaw to use the skill before making Kanvas API calls:

```text
Use the sa-kanvas-graphql skill to query my Kanvas staging API.
```

The agent must confirm runtime context before every GraphQL request. It must not run mutations without explicit confirmation.

## Set Environment Variables

Example local setup:

```bash
export KANVAS_ENVIRONMENT="local"
export KANVAS_GRAPHQL_ENDPOINT="http://localhost/graphql"
export KANVAS_ADMIN_KEY="replace-with-secret"
export KANVAS_COMPANY_BRANCH_ID="replace-with-company-branch-uuid"
export KANVAS_COMPANY_ID="replace-with-company-id"
export KANVAS_APP_ID="replace-with-app-id-or-app-key"
export KANVAS_USER_ID="replace-with-user-id-if-required"
```

Example staging setup:

```bash
export KANVAS_ENVIRONMENT="staging"
export KANVAS_GRAPHQL_ENDPOINT="https://staging-api.example.com/graphql"
export KANVAS_ADMIN_KEY="replace-with-staging-secret"
export KANVAS_COMPANY_BRANCH_ID="replace-with-staging-branch-uuid"
export KANVAS_COMPANY_ID="replace-with-staging-company-id"
export KANVAS_APP_ID="replace-with-staging-app-id-or-key"
export KANVAS_USER_ID="replace-with-staging-user-id-if-required"
```

Never paste full secrets into chat responses. The agent should display only masked credentials, for example:

```text
KANVAS_ADMIN_KEY=****abcd
```

## Required Preflight

Before every request, the agent must state and confirm:

```text
Active Kanvas GraphQL context to use:
- endpoint: http://localhost:8000/graphql
- environment: local
- company id: 123
- company branch id: branch-uuid
- app id: app-key-or-app-uuid
- user id: 456
- admin key: ****abcd
```

The agent must never assume or silently reuse company, branch, app, user, environment, or credential context.

## Safely Test Connectivity

Use `__typename` first:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query HealthCheck { __typename }",
  "variables": {}
}
JSON
```

Expected response shape:

```json
{
  "data": {
    "__typename": "Query"
  }
}
```

## Safely Run Queries

Example query with variables:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListLeads($first: Int!, $page: Int) { leads(first: $first, page: $page) { data { id uuid title email phone } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "first": 10,
    "page": 1
  }
}
JSON
```

Use narrow field selections and avoid broad production data pulls unless explicitly confirmed.

## Safely Run Mutations

Before any mutation, the agent must show:

- endpoint
- environment
- company id
- company branch id
- app id if used
- user id if used
- mutation name
- affected entity
- exact variables

Example confirmation:

```text
Mutation confirmation required:
- endpoint: https://staging-api.example.com/graphql
- environment: staging
- company id: 123
- company branch id: branch-uuid
- mutation name: createTemplate
- affected entity: Template
- variables:
  {
    "input": {
      "name": "sales_assist_followup",
      "parent_template_id": 0,
      "template": "Hi {{first_name}},\nThanks for your interest.",
      "template_variables": [
        { "key": "first_name", "value": "Lead first name" }
      ],
      "title": "Sales Assist Follow-up",
      "subject": "Following up",
      "is_system": false
    }
  }
```

After explicit confirmation:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateTemplate($input: TemplateInput!) { createTemplate(input: $input) { id name subject title } }",
  "variables": {
    "input": {
      "name": "sales_assist_followup",
      "parent_template_id": 0,
      "template": "Hi {{first_name}},\nThanks for your interest.",
      "template_variables": [
        { "key": "first_name", "value": "Lead first name" }
      ],
      "title": "Sales Assist Follow-up",
      "subject": "Following up",
      "is_system": false
    }
  }
}
JSON
```

Destructive or high-impact mutations require a second confirmation immediately before execution.

## Raw HTTP Reference

```http
POST /graphql HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer <masked-token-if-used>
X-Kanvas-App: <app-id-or-key>
X-Kanvas-Key: <masked-admin-key-if-used>
X-Kanvas-Location: <company-branch-uuid>

{
  "query": "query HealthCheck { __typename }",
  "variables": {}
}
```

## Local Development Workflow

1. Set `KANVAS_ENVIRONMENT=local` or `development`.
2. Set `KANVAS_GRAPHQL_ENDPOINT`, commonly `http://localhost:8000/graphql`.
3. Confirm whether the request is from the host or from inside Docker.
4. Set app, key, and branch context.
5. Run `__typename`.
6. Run narrow read queries.
7. Confirm all mutation details before writes.

Docker notes:

- From the host, use published ports such as `localhost:8000`.
- From a container, use service DNS/container hostname.
- `localhost` inside a container is not the host machine.

## Staging Workflow

1. Set `KANVAS_ENVIRONMENT=staging`.
2. Confirm endpoint host.
3. Confirm company and branch context.
4. Run `__typename`.
5. Verify target entities with read queries.
6. Confirm mutations with exact variables.

## Production Warning Flow

For production writes:

1. Confirm `KANVAS_ENVIRONMENT=production`.
2. Confirm production endpoint host.
3. Confirm company id and branch id.
4. Run a read-only verification query first.
5. Show exact mutation name, affected entity, and variables.
6. Wait for explicit production confirmation.
7. Ask for a second confirmation for destructive/high-impact operations.

Do not run production writes from remembered context.

## Common Errors

- `Unauthenticated`: missing/invalid bearer token, missing `X-Kanvas-Key`, expired app key, or guarded field.
- `You are not authorized`: user lacks admin role, ability, or correct scope.
- `No Company Branched Specified`: missing company branch context.
- `No Company Branch configured with this key`: invalid `X-Kanvas-Location`.
- `No App configured with this key`: invalid `X-Kanvas-App`.
- `No App Key configured with this key`: invalid `X-Kanvas-Key`.
- `App Key has expired`: use a valid key.
- `Cannot query field`: wrong schema, stale cache, wrong endpoint, or disabled module.
- `Variable "$input" got invalid value`: variable shape does not match input type.
- HTTP `429`: throttled.
- HTTP `413`: request body too large.

## Response Handling

The agent should summarize useful data and show errors with path and message:

```text
GraphQL request failed:
- HTTP status: 200
- path: createTemplate
- message: Validation failed for the field [createTemplate].
- likely cause: missing required input or invalid variable type
```

Do not dump sensitive raw responses unless explicitly requested.

## Safety Goals

This skill is designed to prevent:

- cross-company data leakage
- cross-branch mutations
- accidental production mutations
- invalid runtime context reuse
- authorization mistakes
- secret exposure
- malformed GraphQL requests
- broad production data dumps

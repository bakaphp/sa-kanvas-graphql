# Kanvas Intelligence FollowUp GraphQL

This document explains runtime usage of `graphql/schemas/Intelligence/followUp.graphql` for OpenClaw agents interacting with a running Kanvas Ecosystem API instance through GraphQL.

This is not a repository modification guide. It is a guide for safely executing requests against a running Kanvas API.

## Conceptual Model

The schema defines a follow-up structure for Sales Assist/CRM workflows:

- `FollowUp`: the main configuration associated with a pipeline.
- `FollowUpDay`: a timing step or rule associated with a pipeline stage.
- `FollowUpTemplate`: a message template associated with a follow-up day and communication channel.

Expected relationship:

```text
LeadPipeline
  -> FollowUp
       -> FollowUpDay
            -> FollowUpTemplate
```

Typical operational use:

1. A pipeline has one or more follow-ups.
2. Each follow-up defines the follow-up type and general configuration.
3. Each follow-up day defines when to act, which stage it applies to, whether a message should be sent, and whether the lead should move to another stage.
4. Each follow-up template defines the channel-specific content, for example `sms`, `email`, or `whatsapp`.

## Safety And Context

All queries and mutations in this schema are under `@guard`, so they require an authenticated user or runtime configuration that the API resolves to a valid user.

Before any request, apply the main skill rules:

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

Never assume `pipeline_id`, `pipeline_stage_id`, `follow_up_id`, `follow_up_day_id`, or `template id` from another company, branch, or environment. Verify ids in the same context before mutating.

FollowUp mutations are high impact because they can change contact automation, lead stage movement, and sent messages. Production requires additional confirmation.

## Types And Fields

### FollowUp

Main fields:

- `id`: follow-up identifier.
- `pipeline`: associated pipeline.
- `days`: associated timing rules.
- `name`: operational name.
- `follow_up_type`: numeric follow-up type.
- `config`: flexible `Mixed` configuration.
- `is_deleted`: soft delete flag.
- `created_at`, `updated_at`.

Known values from the code:

```text
1 = LEAD_FOLLOW_UP
2 = SOLD_LEAD_FOLLOW_UP
3 = NO_FOLLOW_UP
```

Do not hardcode these values in a mutation without confirming they are expected for the current environment and workflow.

### FollowUpDay

Main fields:

- `followUp`: parent follow-up.
- `pipelineStage`: stage where it applies.
- `templates`: associated templates.
- `name`: step name.
- `time_value`: time amount.
- `time_unit`: time unit, for example `minutes`, `hours`, `days`, depending on runtime convention.
- `weight`: ordering/priority.
- `calendar_day`: whether calculation follows calendar days.
- `move_to_stage_id`: optional destination stage.
- `send_message`: whether a message should be sent.

Defaults observed in resolvers:

- `calendar_day`: `true` when omitted.
- `send_message`: `false` when omitted.
- `time_unit`: `null` when omitted.
- `move_to_stage_id`: `null` when omitted.

### FollowUpTemplate

Main fields:

- `followUpDay`: parent timing rule.
- `communication_channel`: channel, for example `sms`, `email`, or `whatsapp` depending on ecosystem configuration.
- `name`: template name.
- `template`: message content.

Preserve line breaks and placeholders in `template`. Do not reformat templates without confirmation.

## Available Queries

### followUps

Schema-supported filters:

- `id`
- `name`
- `follow_up_type`
- `pipelines_id`

Supported ordering:

- `id`
- `created_at`
- `updated_at`
- `name`

The query uses `fromCompany`, `fromApp`, and `notDeleted` scopes, so it must respect the active app and company context.

Example:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListFollowUps($first: Int!, $page: Int) { followUps(first: $first, page: $page) { data { id name follow_up_type config pipeline { id name } days { id name time_value time_unit weight send_message move_to_stage_id } } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "first": 10,
    "page": 1
  }
}
JSON
```

### followUpDays

Schema-supported filters:

- `id`
- `name`
- `follow_ups_id`
- `pipeline_stages_id`

Supported ordering:

- `id`
- `created_at`
- `updated_at`
- `weight`

Example:

```json
{
  "query": "query ListFollowUpDays($first: Int!, $page: Int) { followUpDays(first: $first, page: $page) { data { id name time_value time_unit weight calendar_day send_message move_to_stage_id pipelineStage { id name } templates { id name communication_channel template } } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "first": 25,
    "page": 1
  }
}
```

### followUpTemplates

Schema-supported filters:

- `id`
- `name`
- `follow_up_days_id`
- `communication_channel`

Supported ordering:

- `id`
- `created_at`
- `updated_at`

Example:

```json
{
  "query": "query ListFollowUpTemplates($first: Int!, $page: Int) { followUpTemplates(first: $first, page: $page) { data { id name communication_channel template followUpDay { id name } } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "first": 25,
    "page": 1
  }
}
```

## Available Mutations

All mutations require explicit confirmation before execution.

### createFollowUp

Required input:

```graphql
input FollowUpInput {
  pipeline_id: ID!
  name: String!
  follow_up_type: Int!
  config: Mixed
}
```

Before executing:

- Verify `pipeline_id` belongs to the active app/company.
- Confirm `follow_up_type`.
- Review `config` as a JSON object, not an ad hoc string.

Example variables:

```json
{
  "input": {
    "pipeline_id": 123,
    "name": "Sales Assist Lead Follow Up",
    "follow_up_type": 1,
    "config": {
      "channels_available": ["sms", "email", "whatsapp"],
      "whatsapp_template": "sales_assist_followup"
    }
  }
}
```

Curl example, only after confirmation:

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateFollowUp($input: FollowUpInput!) { createFollowUp(input: $input) { id name follow_up_type config pipeline { id name } } }",
  "variables": {
    "input": {
      "pipeline_id": 123,
      "name": "Sales Assist Lead Follow Up",
      "follow_up_type": 1,
      "config": {
        "channels_available": ["sms", "email", "whatsapp"],
        "whatsapp_template": "sales_assist_followup"
      }
    }
  }
}
JSON
```

### updateFollowUp

Partial input:

```graphql
input UpdateFollowUpInput {
  pipeline_id: ID
  name: String
  follow_up_type: Int
  config: Mixed
}
```

Note: if `config` is sent as `null`, the resolver treats it as an explicitly sent value and may clear/set it to null. Do not send `config` unless you intend to change it.

### deleteFollowUp

`deleteFollowUp(id: ID!): Boolean!`

Destructive. The model cascade soft deletes `days`, and `FollowUpDay` cascade soft deletes `templates`. Requires second confirmation.

### createFollowUpDay

Required input:

```graphql
input FollowUpDayInput {
  follow_up_id: ID!
  pipeline_stage_id: ID!
  name: String!
  time_value: Int!
  time_unit: String
  weight: Int!
  calendar_day: Boolean
  move_to_stage_id: Int
  send_message: Boolean
}
```

Before executing:

- Verify `follow_up_id` belongs to the active app/company.
- Verify `pipeline_stage_id` belongs to the correct pipeline.
- If `move_to_stage_id` exists, verify it is a valid stage in the same pipeline.
- Confirm `send_message`; if `true`, verify an associated template exists or that the plan includes creating one.

Example variables:

```json
{
  "input": {
    "follow_up_id": 456,
    "pipeline_stage_id": 789,
    "name": "Day 1 first outreach",
    "time_value": 1,
    "time_unit": "days",
    "weight": 10,
    "calendar_day": true,
    "move_to_stage_id": 790,
    "send_message": true
  }
}
```

### updateFollowUpDay

Partial input. Do not send fields you do not intend to modify:

```graphql
input UpdateFollowUpDayInput {
  pipeline_stage_id: ID
  name: String
  time_value: Int
  time_unit: String
  weight: Int
  calendar_day: Boolean
  move_to_stage_id: Int
  send_message: Boolean
}
```

### deleteFollowUpDay

`deleteFollowUpDay(id: ID!): Boolean!`

Destructive. The model cascade soft deletes templates. Requires second confirmation.

### createFollowUpTemplate

Required input:

```graphql
input FollowUpTemplateInput {
  follow_up_day_id: ID!
  communication_channel: String!
  name: String!
  template: String!
}
```

Before executing:

- Verify `follow_up_day_id` belongs to the correct follow-up.
- Confirm `communication_channel`.
- Preserve line breaks and placeholders.
- If the channel is `email`, confirm whether subject/title lives in another payload/configuration.

Example variables:

```json
{
  "input": {
    "follow_up_day_id": 321,
    "communication_channel": "sms",
    "name": "Day 1 SMS",
    "template": "Hola {{first_name}},\nqueria dar seguimiento a tu solicitud."
  }
}
```

### updateFollowUpTemplate

Partial input:

```graphql
input UpdateFollowUpTemplateInput {
  communication_channel: String
  name: String
  template: String
}
```

Preserve line breaks. Do not convert `\n` to spaces.

### deleteFollowUpTemplate

`deleteFollowUpTemplate(id: ID!): Boolean!`

Destructive. Requires second confirmation.

## Recommended Safe Flow

To create a full configuration:

1. Confirm active runtime context.
2. Query the target pipeline in the same context.
3. Query stages for the target pipeline.
4. Create `FollowUp`.
5. Create one or more `FollowUpDay` records.
6. Create channel templates for each day that sends messages.
7. Re-query `followUps` with `days` and `templates` to verify final structure.

To modify an existing configuration:

1. Query `followUps` by `pipelines_id` or `id`.
2. Show the current structure to the user.
3. Confirm exactly which day/template/field will change.
4. Execute one narrowly scoped mutation.
5. Re-query and summarize the result.

## Mutation Confirmation

Use this format before any mutation:

```text
Confirmation required for FollowUp GraphQL:
- endpoint: <endpoint>
- environment: <environment>
- company id: <company id>
- company branch id: <branch id>
- app id: <app id>
- user id: <user id>
- mutation: <mutation name>
- affected entity: <FollowUp|FollowUpDay|FollowUpTemplate>
- verified related ids: <pipeline/stage/follow_up/follow_up_day>
- variables:
  <exact JSON>

Reply explicitly that you confirm executing this mutation.
```

For delete/cascade/production operations, ask for a second confirmation.

## Common Errors

- `Unauthenticated`: missing valid bearer/app key or unresolved user.
- `You are not authorized`: user lacks sufficient permissions.
- `No Company Branched Specified`: missing `X-Kanvas-Location` or unresolved branch.
- `No App configured with this key`: incorrect `X-Kanvas-App`.
- `No App Key configured with this key`: incorrect `X-Kanvas-Key`.
- `Cannot query field "followUps"`: stale schema, wrong endpoint, wrong environment, or stale Lighthouse cache.
- `Variable "$input" got invalid value`: input does not match the schema.
- `Value is not a valid backing value for enum`: `follow_up_type` does not match `1`, `2`, or `3`.
- `ModelNotFoundException` or internal error: pipeline, stage, follow-up, or template id does not exist in the current app/company.

## Specific Risks

- Cross-company: `followUps` is app/company scoped, but `followUpDays` and `followUpTemplates` use lighter scopes. Verify ownership through the parent `FollowUp` before mutating.
- Cascading deletes: deleting `FollowUp` can delete days and templates; deleting `FollowUpDay` can delete templates.
- Accidental messaging: `send_message: true` can activate flows that generate messages when follow-up jobs/processes run.
- Stage movement: `move_to_stage_id` can change the lead's CRM flow.
- Production: FollowUp changes alter operational automation. Always run a verification query before and after.

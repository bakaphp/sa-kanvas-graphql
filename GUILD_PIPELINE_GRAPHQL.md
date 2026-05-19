# Kanvas Guild Pipeline GraphQL

This document explains runtime usage of `graphql/schemas/Guild/pipeline.graphql` for OpenClaw agents interacting with a running Kanvas Ecosystem API instance through GraphQL.

It is not a repository modification guide.

## Conceptual Model

The schema defines CRM/Guild lead pipelines:

- `LeadPipeline`: a sales/CRM pipeline owned by a company and tied to the Lead system module.
- `LeadPipelineStage`: a stage inside a pipeline.

Expected relationship:

```text
Company
  -> LeadPipeline
       -> LeadPipelineStage
            -> Lead
            -> FollowUpDay
```

Pipelines drive lead creation, assignment, AI follow-up, dashboards, and opportunity movement. Treat writes as operationally sensitive.

## Safety And Context

All queries and mutations are under `@guard`. Confirm runtime context before any request:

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

Never reuse `pipeline_id` or `pipeline_stage_id` from another environment, company, branch, or app.

## Types

### LeadPipeline

Main fields: `id`, `company`, `module`, `stages`, `name`, `slug`, `weight`, `stage_count`, `lead_count`, `description`, `is_default`, `created_at`, `updated_at`.

Runtime note: `PipelineInput` declares `description`, but observed DTO/actions primarily consume `name`, `weight`, `is_default`, `stages`, and `slug`. Verify persistence after mutation.

### LeadPipelineStage

Main fields: `id`, `pipeline`, `name`, `description`, `rotting_days`, `weight`, `config`.

Runtime note: `PipelineStageInput` declares `config`, but standalone `createPipelineStage/updatePipelineStage` primarily consume `pipeline_id`, `name`, `weight`, and `rotting_days`. `config` is used when stages are passed through `createPipeline/updatePipeline` via the stage association action. Always verify after mutation.

## Query: pipelines

Supported filters: `id`, `companies_id`, `name`, `slug`, `weight`, `is_default`.

Supported ordering: `id`, `created_at`, `updated_at`, `weight`, `slug`, `name`, `is_default`.

The query uses `fromCompany` and `notDeleted` scopes.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListPipelines($first: Int!, $page: Int) { pipelines(first: $first, page: $page) { data { id name slug weight is_default stage_count lead_count stages { id name rotting_days weight config } } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": { "first": 25, "page": 1 }
}
JSON
```

## Mutations

All mutations require explicit confirmation. Destructive mutations, stage reordering/removal, and default-pipeline changes require an additional confirmation in production.

### createPipeline

```graphql
input PipelineInput {
  name: String!
  description: String
  slug: String
  weight: Int!
  is_default: Boolean!
  stages: [PipelineStageInput!]
}
```

Before executing, confirm the company/branch/app, whether this is default, and the full stage list/order.

```json
{
  "input": {
    "name": "Sales Assist Pipeline",
    "slug": "sales-assist-pipeline",
    "weight": 10,
    "is_default": false,
    "stages": [
      { "name": "New", "rotting_days": 2, "weight": 1 },
      { "name": "Contacted", "rotting_days": 3, "weight": 2 },
      { "name": "Qualified", "rotting_days": 5, "weight": 3 }
    ]
  }
}
```

### updatePipeline

`updatePipeline(id: ID!, input: PipelineInput!): LeadPipeline`

Although this is an update, `PipelineInput` requires `name`, `weight`, and `is_default`.

Critical risk: `updatePipeline` synchronizes stages from `input.stages`. If existing stages are omitted, the backend may try to remove them. It fails if those stages have active leads; otherwise it may delete them. Include `stages_id` for existing stages you want to keep.

Safe shape:

```json
{
  "id": 123,
  "input": {
    "name": "Sales Assist Pipeline",
    "slug": "sales-assist-pipeline",
    "weight": 10,
    "is_default": false,
    "stages": [
      { "stages_id": 1001, "name": "New", "rotting_days": 2, "weight": 1 },
      { "stages_id": 1002, "name": "Contacted", "rotting_days": 3, "weight": 2 }
    ]
  }
}
```

### deletePipeline

`deletePipeline(id: ID!): Boolean`

Destructive. The resolver blocks deletion if the pipeline has leads. If the pipeline is default, it attempts to switch another pipeline to default. Confirm replacement/default behavior before deleting.

### restorePipeline

Restores a soft-deleted pipeline in the active company. Requires confirmation.

### createPipelineStage

`pipeline_id` is required by the resolver even though the schema marks it optional.

```json
{
  "input": {
    "pipeline_id": 123,
    "name": "Appointment Set",
    "rotting_days": 2,
    "weight": 4
  }
}
```

### updatePipelineStage

`pipeline_id` is required by the resolver. The stage must belong to that pipeline. The observed action validates unique stage name within the pipeline and updates `name`, `weight`, and `rotting_days`.

### deletePipelineStage

Destructive. Blocks deletion if the stage has leads. Verify active leads and FollowUpDay dependencies before deleting.

## Safe Workflow

For create: confirm context, list existing pipelines, define full stage order, confirm `is_default`, create, re-query.

For update: query current stages, prepare full input with `stages_id`, identify new/changed/removed stages, verify no active leads or FollowUpDay dependencies, confirm, mutate, re-query.

For delete: query target, verify leads and FollowUp dependencies, confirm replacement/default behavior, ask second confirmation, delete, re-query.

## Confirmation Template

```text
Confirmation required for Guild Pipeline GraphQL:
- endpoint: <endpoint>
- environment: <environment>
- company id: <company id>
- company branch id: <branch id>
- app id: <app id>
- user id: <user id>
- mutation: <mutation name>
- affected entity: <LeadPipeline|LeadPipelineStage>
- verified pipeline/stage ids: <ids>
- expected impact: <create|update|reorder|remove|restore|change default>
- variables:
  <exact JSON>
```

## Common Errors

- `Unauthenticated`: missing auth or runtime user.
- `No Company Branched Specified`: missing branch context.
- `Cannot remove pipeline stages that have active leads. Move leads to another stage first.`: update omitted active stages.
- `Can't Delete pipeline is being used by a lead`: pipeline has leads.
- `Can't Delete pipeline stage is being used by a lead`: stage has leads.
- Unique validation error: duplicate stage name in the same pipeline.
- Model not found: id does not exist in the active company/app.

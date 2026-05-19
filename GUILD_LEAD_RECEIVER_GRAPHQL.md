# Kanvas Guild LeadReceiver GraphQL

This document explains runtime usage of `graphql/schemas/Guild/leadReceiver.graphql` for OpenClaw agents interacting with a running Kanvas Ecosystem API instance through GraphQL.

It is not a repository modification guide.

## Conceptual Model

`LeadReceiver` represents a CRM/Guild lead receiver. It defines how leads enter or are assigned from integrations, forms, webhooks, or internal flows.

Main relationships:

```text
CompanyBranch
  -> LeadReceiver
       -> Agent/User
       -> LeadSource
       -> LeadType
       -> LeadRotation (optional)
       -> ReceiverWebhook (created by observer when configured action exists)
```

A LeadReceiver can affect lead creation, owner/agent assignment, default source/type, rotations, receiver template/default payload, and branch/company fallback behavior.

## Safety And Context

The schema does not explicitly show `@guard`, but observed resolvers use `auth()->user()`, `getCurrentBranch()`, `getCurrentCompany()`, and `app(Apps::class)`. Treat it as authenticated and tenant-scoped.

Confirm runtime context before any request. Never use `agents_id`, `lead_sources_id`, `lead_types_id`, `rotations_id`, or receiver ids from another company, branch, app, or environment.

LeadReceiver mutations are high impact. Production requires additional confirmation.

## Type: LeadReceiver

Main fields: `id`, `uuid`, `user`, `company`, `branch`, `agent`, `name`, `source_name`, `is_default`, `template`, `leadSource`, `leadType`, `leadRotation`, `created_at`, `updated_at`.

## LeadReceiverInput

```graphql
input LeadReceiverInput {
  name: String!
  agents_id: ID!
  is_default: Boolean!
  rotations_id: ID
  source_name: String
  lead_sources_id: ID!
  lead_types_id: ID!
  template: Mixed
}
```

Runtime notes:

- `agents_id` must be a valid app/runtime user.
- `rotations_id` is optional. If sent, the resolver loads `LeadRotation::getById`.
- `lead_sources_id` and `lead_types_id` are required by schema. Do not use `0` unless the flow explicitly requires it and the user confirms.
- Prefer structured JSON objects for `template`.
- `createLeadReceiver` uses `firstOrCreate` by branch/company/app/name. If a receiver already exists with the same name in context, it may return the existing record and not apply new values.
- `updateLeadReceiver` replaces fields, including `template`. Do not assume merge.

## Query: leadReceivers

Supported filters: `id`, `uuid`, `name`, `source_name`, `is_default`.

The query uses `fromCompany`, `fromApp`, and `notDeleted` scopes.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query ListLeadReceivers($first: Int!, $page: Int) { leadReceivers(first: $first, page: $page) { data { id uuid name source_name is_default template agent { id displayname } leadSource { id name } leadType { id name } leadRotation { id name } branch { id uuid } } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": { "first": 10, "page": 1 }
}
JSON
```

## createLeadReceiver

Before executing:

- Confirm runtime context.
- Verify `agents_id` in the correct app/company.
- Verify `lead_sources_id` and `lead_types_id`.
- Verify `rotations_id` if used.
- Search existing receiver by name to avoid unexpected `firstOrCreate` behavior.
- Confirm `is_default` and full `template`.

Example variables:

```json
{
  "input": {
    "name": "BMW Schererville Website Receiver",
    "agents_id": 456,
    "is_default": false,
    "rotations_id": 789,
    "source_name": "website",
    "lead_sources_id": 12,
    "lead_types_id": 34,
    "template": {
      "provider": "website",
      "dealer": "BMW of Schererville",
      "default_contact_method": "phone",
      "notes": "Default receiver for website leads"
    }
  }
}
```

## updateLeadReceiver

`updateLeadReceiver(id: ID!, input: LeadReceiverInput!): LeadReceiver!`

Although this is an update, the schema requires full input. Do not send partial fields.

Before executing:

- Query current receiver.
- Confirm all fields to keep and change.
- Confirm if `rotations_id` will be removed. If omitted, observed resolver may set it to `0`.
- Confirm whether `template` will be replaced.
- Confirm `is_default` changes.

## deleteLeadReceiver

Destructive. Requires second confirmation.

Risks:

- Existing leads may still reference `leads_receivers_id`.
- Associated receiver webhooks/workflows can become misaligned.
- If it was default, lead intake/fallback can change.

Before deleting, query receiver, check leads using it, check associated `ReceiverWebhook`, confirm replacement receiver, and ask second confirmation in production.

## Observer And Webhook Side Effect

When a `LeadReceiver` is created, the observer looks for an `Action` with `model_name = CreateLeadsFromReceiverJob::class`. If found, it creates an active async `ReceiverWebhook` with the LeadReceiver UUID and `configuration.receiver_id`.

Creating a LeadReceiver can therefore activate a receiver workflow that creates leads. Treat as high impact.

## Receiver Template

`template` is `Mixed` and cast as JSON. In `CreateLeadsFromReceiverJob`, if it is an array, it is merged with incoming payload and then defaults are applied:

- `branch_id` = receiver branch.
- `receiver_id` = receiver id.
- `type_id` defaults to `lead_types_id` when absent.
- `source_id` defaults to `leads_sources_id` when absent.
- owner can come from rotation or receiver.

Use structured JSON, never secrets.

## Confirmation Template

```text
Confirmation required for Guild LeadReceiver GraphQL:
- endpoint: <endpoint>
- environment: <environment>
- company id: <company id>
- company branch id: <branch id>
- app id: <app id>
- user id: <user id>
- mutation: <createLeadReceiver|updateLeadReceiver|deleteLeadReceiver>
- receiver: <name/id/uuid>
- verified agent id: <agents_id>
- verified lead source id: <lead_sources_id>
- verified lead type id: <lead_types_id>
- verified rotation id: <rotations_id|null>
- is_default: <true|false>
- template replaces existing values: <yes|no>
- variables:
  <exact JSON>
```

## Common Errors

- `Unauthenticated` or `auth()->user()` error: missing authenticated context.
- `No Company Branched Specified`: missing branch runtime.
- Model not found for `agents_id`, `rotations_id`, LeadSource, or LeadType.
- Unexpected create result: `firstOrCreate` returned an existing receiver with the same name/context.

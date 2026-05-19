# Kanvas Ecosystem Templates GraphQL

This guide explains runtime use of `graphql/schemas/Ecosystem/templates.graphql` for querying, creating, updating, and deleting templates in Kanvas Ecosystem API.

This is not a repository-editing guide. It is for OpenClaw agents executing GraphQL against a running Kanvas instance.

## Conceptual Model

The schema exposes `Template` and `TemplateVariables` for notification and rendering templates.

A template includes:

- `name`: runtime name used by notifications and render logic.
- `template`: Blade/string body.
- `subject`: subject or notification title when applicable.
- `title`: descriptive title.
- `parent_template_id`: optional parent template id. If present, rendering replaces `[body]` in the parent template with the child template body.
- `template_variables`: documentation/metadata for available variables.
- `is_system`: marks system templates.

Templates use Blade-style syntax:

```blade
{{ $variable }}
{{ $lead->people->name ?? 'Lead' }}
@if(!empty($conversation_summary)) ... @endif
```

## Required Runtime Context

Queries and mutations are guarded. Create, update, and delete operations require an admin user in the resolver.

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

Templates are app/company scoped. Never mix environments, companies, branches, or apps.

## TemplateInput

```graphql
input TemplateInput {
  name: String!
  parent_template_id: Int!
  template_variables: [TemplateVariableInput!]!
  template: String!
  title: String
  subject: String
  is_system: Boolean
}
```

```graphql
input TemplateVariableInput {
  key: String!
  value: String!
}
```

Runtime notes:

- `template` is a string. Preserve line breaks exactly.
- `template_variables` is required. Use `[]` only when no variables exist; documenting variables is preferred.
- `parent_template_id` is required by the schema. Use `0` when there is no parent.
- `is_system` defaults to `false` when omitted in observed behavior.
- `createTemplate`, `updateTemplate`, and `deleteTemplate` require admin authorization.
- `deleteTemplate` only allows deleting non-system templates.

## Find Templates

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query FindTemplates($search: String, $first: Int!, $page: Int) { templates(search: $search, first: $first, page: $page) { data { id name subject title is_system parent_template_id template template_variables { name value } created_at updated_at } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": {
    "search": "lead_handoff",
    "first": 25,
    "page": 1
  }
}
JSON
```

Common where filter columns:

- `id`
- `users_id`
- `companies_id`
- `name`
- `subject`
- `is_system`

Common order columns:

- `id`
- `created_at`
- `updated_at`
- `name`

## Create Template

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateTemplate($input: TemplateInput!) { createTemplate(input: $input) { id name subject title is_system parent_template_id template template_variables { name value } } }",
  "variables": {
    "input": {
      "name": "example_template",
      "parent_template_id": 0,
      "title": "Example Template",
      "subject": "Example Subject",
      "is_system": false,
      "template": "Hello {{ $user->displayname ?? 'user' }}",
      "template_variables": [
        { "key": "user", "value": "User receiving the notification" }
      ]
    }
  }
}
JSON
```

`createTemplate` uses update-or-create behavior based on app, company, name, title, and subject. If you want to update a known template by id, use `updateTemplate`.

## Update Template

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation UpdateTemplate($id: ID!, $input: TemplateInput!) { updateTemplate(id: $id, input: $input) { id name subject title is_system parent_template_id template } }",
  "variables": {
    "id": 123,
    "input": {
      "name": "example_template",
      "parent_template_id": 0,
      "title": "Example Template",
      "subject": "Example Subject",
      "is_system": false,
      "template": "Hello {{ $user->displayname ?? 'user' }}",
      "template_variables": [
        { "key": "user", "value": "User receiving the notification" }
      ]
    }
  }
}
JSON
```

Risk: `updateTemplate` may create new template-variable records. Do not assume old variables were removed. Query the template after updating.

## Delete Template

```graphql
deleteTemplate(id: ID!): Boolean
```

Only delete non-system templates. Before deleting:

- Confirm `is_system` is false.
- Confirm the template is not used by active notifications, workflows, automations, or integrations.
- In production, require a second explicit confirmation.

## Parent Templates

If a template has a parent, rendering performs this conceptual operation:

```text
parent.template.replace('[body]', child.template)
```

Use parent templates for shared HTML layouts. Verify the parent contains `[body]` before attaching children to it.

## Mutation Confirmation Block

Require this before create, update, or delete:

```text
Confirm Ecosystem Template GraphQL mutation:
- endpoint: <endpoint>
- environment: <environment>
- company id: <company id>
- company branch id: <branch id>
- app id: <app id>
- user id: <user id>
- mutation: <createTemplate|updateTemplate|deleteTemplate>
- template name/id: <name/id>
- is_system: <true|false>
- subject/title: <subject/title>
- parent_template_id: <id|0>
- variables: <exact JSON>

Reply explicitly that you confirm executing this mutation.
```

## Common Errors

- `Only admin can create or update templates`: the active user is not admin.
- `Template not found - <name>`: no template matched the active app/company/global context.
- `Cannot query field "templates"`: wrong endpoint, stale schema, or wrong deployment.
- Blade render failure: a variable is missing or the template syntax is invalid.
- Duplicate templates: `createTemplate` was called with changed `title` or `subject`.
- SMS/push content contains HTML: use plain text for short notification channels.

## Specific Risks

- Incorrect templates affect live notifications.
- Templates may expose lead, user, or company data. Avoid unnecessary PII.
- Never store secrets in `template` or `template_variables`.
- Preserve line breaks in template strings.
- Validate in staging before production.

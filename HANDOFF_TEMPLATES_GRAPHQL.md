# Kanvas Handoff Templates GraphQL

This guide explains how OpenClaw runtime agents should install and maintain Sales Assist handoff templates through `graphql/schemas/Ecosystem/templates.graphql` on a running Kanvas Ecosystem API instance.

This is not a repository-editing guide. Use it only for runtime GraphQL interaction with a confirmed Kanvas endpoint, company, branch, app, user, and admin context.

## Required Templates

Sales Assist and Intelligence handoff flows use these template names:

```text
lead_handoff
lead_handoff_push_notification
lead_handoff_sms_notification
lead_handoff_compliance_handoff
lead_handoff_compliance_push_notification
lead_handoff_compliance_sms_notification
```

Observed usage:

- `lead_handoff`: primary email template for default human handoff.
- `lead_handoff_push_notification`: push/expo template for default human handoff.
- `lead_handoff_sms_notification`: SMS template for default human handoff.
- `lead_handoff_compliance_handoff`: email template for `handoff_type = compliance_internal`.
- `lead_handoff_compliance_push_notification`: push/expo template for compliance handoff.
- `lead_handoff_compliance_sms_notification`: SMS template for compliance handoff.

`HandOffNotification` commonly uses `mail`, `push`, `expo`, and `sms` channels. Company settings may limit channels, for example SMS-only, mail-only, or push-only compliance notifications.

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

Do not install or update handoff templates in production until the user explicitly confirms the endpoint, company, branch, app, mutation name, template names, and exact variables. Templates are app/company scoped and can affect live notifications.

## Data Available During Rendering

The renderer uses Blade-style template strings. Handoff notifications commonly provide:

- `lead`: lead model or entity being handed off.
- `agent`: assigned owner or receiving agent.
- `user`: often the same assigned owner/user in observed flows.
- `company`: lead company.
- `app`: lead app.
- `entity`: notification entity, usually the lead.
- `options`: base notification options.
- Additional handoff params such as `handoff_type`, `rotation_id`, `template_name`, and `conversation_summary` when the flow supplies them.

Useful Blade expressions:

```blade
{{ $lead->title ?? 'Lead' }}
{{ $lead->people->name ?? 'Lead' }}
{{ $lead->people->email ?? '' }}
{{ $lead->people->phone ?? '' }}
{{ $agent->displayname ?? 'Agent' }}
{{ $company->name ?? 'Company' }}
{{ $app->name ?? 'Kanvas' }}
{{ $handoff_type ?? 'human' }}
{{ $conversation_summary ?? '' }}
```

Never place secrets, access tokens, admin keys, or internal-only identifiers in templates.

## Find Existing Handoff Templates

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query FindHandoffTemplates($search: String, $first: Int!) { templates(search: $search, first: $first) { data { id name subject title is_system template template_variables { name value } } paginatorInfo { total hasMorePages } } }",
  "variables": {
    "search": "lead_handoff",
    "first": 25
  }
}
JSON
```

Confirm all six required names exist. If both global and company-specific templates exist with the same name, verify which one the runtime resolves for the active app/company context before making changes.

## Create Or Update Templates

`createTemplate` performs update-or-create behavior using app, company, name, title, and subject. Changing `title` or `subject` may create an additional record instead of updating the intended one. When you know the target template id, prefer `updateTemplate`.

### Email Handoff

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateHandoffTemplate($input: TemplateInput!) { createTemplate(input: $input) { id name subject title is_system template } }",
  "variables": {
    "input": {
      "name": "lead_handoff",
      "parent_template_id": 0,
      "title": "Lead Handoff",
      "subject": "Lead Handoff Notification - {{ $lead->people->name ?? 'Lead' }}",
      "is_system": true,
      "template": "<h2>Lead Handoff</h2>\n<p><strong>Lead:</strong> {{ $lead->people->name ?? $lead->title ?? 'Lead' }}</p>\n<p><strong>Assigned to:</strong> {{ $agent->displayname ?? 'Agent' }}</p>\n<p><strong>Company:</strong> {{ $company->name ?? 'Company' }}</p>\n@if(!empty($conversation_summary))\n<p><strong>Conversation Summary:</strong></p>\n<p>{{ $conversation_summary }}</p>\n@endif",
      "template_variables": [
        { "key": "lead", "value": "Lead model/entity being handed off" },
        { "key": "agent", "value": "Assigned user receiving the handoff" },
        { "key": "company", "value": "Lead company" },
        { "key": "handoff_type", "value": "human, service, or compliance_internal" },
        { "key": "conversation_summary", "value": "Optional conversation summary" }
      ]
    }
  }
}
JSON
```

### Push Handoff Payload

```json
{
  "input": {
    "name": "lead_handoff_push_notification",
    "parent_template_id": 0,
    "title": "Lead Handoff",
    "subject": "Lead Handoff",
    "is_system": true,
    "template": "Lead handoff: {{ $lead->people->name ?? $lead->title ?? 'Lead' }} assigned to {{ $agent->displayname ?? 'agent' }}.",
    "template_variables": [
      { "key": "lead", "value": "Lead model/entity" },
      { "key": "agent", "value": "Assigned user" }
    ]
  }
}
```

### SMS Handoff Payload

```json
{
  "input": {
    "name": "lead_handoff_sms_notification",
    "parent_template_id": 0,
    "title": "Lead Handoff SMS",
    "subject": "Lead Handoff SMS",
    "is_system": true,
    "template": "Lead handoff: {{ $lead->people->name ?? $lead->title ?? 'Lead' }}. Assigned to {{ $agent->displayname ?? 'agent' }}.",
    "template_variables": [
      { "key": "lead", "value": "Lead model/entity" },
      { "key": "agent", "value": "Assigned user" }
    ]
  }
}
```

Keep SMS and push templates plain text and short. Do not include HTML in SMS or push templates.

## Compliance Templates

When `handoff_type = compliance_internal`, the runtime switches to compliance template names.

### Compliance Email Payload

```json
{
  "input": {
    "name": "lead_handoff_compliance_handoff",
    "parent_template_id": 0,
    "title": "Lead Compliance Handoff",
    "subject": "Lead Compliance Handoff Notification - {{ $lead->people->name ?? 'Lead' }}",
    "is_system": true,
    "template": "<h2>Compliance Handoff</h2>\n<p><strong>Lead:</strong> {{ $lead->people->name ?? $lead->title ?? 'Lead' }}</p>\n<p><strong>Assigned to:</strong> {{ $agent->displayname ?? 'Agent' }}</p>\n<p>This lead has been marked for internal compliance review.</p>\n@if(!empty($conversation_summary))\n<p><strong>Conversation Summary:</strong></p>\n<p>{{ $conversation_summary }}</p>\n@endif",
    "template_variables": [
      { "key": "lead", "value": "Lead model/entity" },
      { "key": "agent", "value": "Assigned user" },
      { "key": "conversation_summary", "value": "Optional conversation summary" }
    ]
  }
}
```

### Compliance Push Payload

```json
{
  "input": {
    "name": "lead_handoff_compliance_push_notification",
    "parent_template_id": 0,
    "title": "Compliance Handoff",
    "subject": "Compliance Handoff",
    "is_system": true,
    "template": "Compliance handoff: {{ $lead->people->name ?? $lead->title ?? 'Lead' }} requires review.",
    "template_variables": [
      { "key": "lead", "value": "Lead model/entity" }
    ]
  }
}
```

### Compliance SMS Payload

```json
{
  "input": {
    "name": "lead_handoff_compliance_sms_notification",
    "parent_template_id": 0,
    "title": "Compliance Handoff SMS",
    "subject": "Compliance Handoff SMS",
    "is_system": true,
    "template": "Compliance handoff: {{ $lead->people->name ?? $lead->title ?? 'Lead' }} requires review.",
    "template_variables": [
      { "key": "lead", "value": "Lead model/entity" }
    ]
  }
}
```

## Mutation Confirmation Block

Before any create/update/delete, require this confirmation:

```text
Confirm Handoff Template GraphQL mutation:
- endpoint: <endpoint>
- environment: <environment>
- company id: <company id>
- company branch id: <branch id>
- app id: <app id>
- user id: <user id>
- mutation: <createTemplate|updateTemplate|deleteTemplate>
- template names: <exact list>
- affected notification channel: <mail|push|expo|sms>
- payload variables: <exact JSON>

Reply explicitly that you confirm executing this mutation.
```

For production, ask for an additional confirmation that live handoff notifications may change.

## Validation After Changes

After installing or updating:

1. Query the templates by name and verify ids, names, title, subject, `is_system`, and `template_variables`.
2. Confirm the active company/app scope is the intended one.
3. Render or trigger in staging before production whenever possible.
4. Confirm SMS and push templates contain plain text.
5. Confirm email templates preserve line breaks and Blade syntax.

## Common Errors

- `Only admin can create or update templates`: the active user is not admin.
- `Template not found`: the name does not exist for the active app/company/global scope.
- Duplicate templates: `createTemplate` was run with changed `title` or `subject`.
- Blade rendering errors: variables are missing or syntax is invalid.
- Push/SMS formatting problems: HTML was used in short-channel templates.
- Wrong company/app: context headers or active user company do not match the intended target.

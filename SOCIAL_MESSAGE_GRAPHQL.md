# Kanvas Social Message GraphQL

This document explains runtime usage of `graphql/schemas/Social/message.graphql` for OpenClaw agents interacting with a running Kanvas Ecosystem API instance through GraphQL.

It is not a repository modification guide.

## Conceptual Model

The Social Message schema exposes flexible messages in the Social module:

- `Message`: main record with `message` as `Mixed`, scoped to app, company, user, and `MessageType`.
- `MessageType`: message type resolved by `message_verb` during create/update.
- `AppModuleMessage`: optional association between a message and a system entity.
- `myInteraction`: current authenticated user's interaction state.

`Message.message` is flexible JSON. It may be a string, object, or array depending on type, but operational configuration messages such as FAQs should use structured JSON objects.

## Safety And Context

All queries and mutations are under `@guard`. Confirm runtime context before any request.

Do not mix messages across companies, branches, or apps. `messages` uses `fromApp`, `notDeleted`, and `companyVisibility` scopes; company visibility can depend on app settings such as `restrict_messages_by_company`.

## MessageInput

```graphql
input MessageInput {
  message_verb: ID!
  message: Mixed!
  parent_id: ID
  system_modules_id: ID
  is_public: Int
  entity_id: Mixed
  channel_slug: String
  distribution: DistributionInput
  tags: [TagInput!]
  categories: [CategoryInput!]
  slug: String
  files: [Upload!]
  is_locked: Int
  custom_fields: [CustomFieldEntityInput!]
}
```

Runtime notes:

- `message_verb` is used as the `MessageType.verb`, even though the schema declares `ID!`.
- If the `MessageType` does not exist, the observed resolver attempts to create it with `name` and `verb` equal to `message_verb`.
- `message` must be valid JSON for the type.
- `system_modules_id` and `entity_id` should be sent together when associating to an entity.
- `channel_slug` can create/associate a channel when applicable.
- `distribution` can distribute to channels, followers, or all users; treat it as high impact.
- `files` uses multipart upload, not normal JSON.

## MessageUpdateInput

```graphql
input MessageUpdateInput {
  message: Mixed
  message_verb: ID
  is_public: Int
  is_locked: Int
  is_deleted: Int
  tags: [TagInput!]
  categories: [CategoryInput!]
  custom_fields: [CustomFieldEntityInput!]
}
```

Runtime notes:

- `updateMessage` requires permissions: message owner or admin.
- If you send `message`, it is replaced by the sent value. Do not assume partial merge.
- If you change `message_verb`, the `MessageType` changes.

## Main Queries

### messages

General query. Supports direct filters, relation filters, tags, categories, type, search, order, and random.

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
  "query": "query ListMessages($search: String, $first: Int!, $page: Int) { messages(search: $search, first: $first, page: $page) { data { id uuid slug is_public is_locked message messageType { id name verb } user { id displayname } created_at } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": { "search": "faqs", "first": 10, "page": 1 }
}
JSON
```

### channelMessages

Search messages associated with a channel by `channel_uuid` or `channel_slug`. Do not send both.

### messagesGroupByDate

Adds `additional_field` based on date group. Useful for history views.

### forYouMessages, followingFeedMessages, customFeedMessages

Personalized/recommended feeds. They may depend on Recombee, app settings, and user interactions. For operational configuration, prefer `messages` or `channelMessages`.

### messageAnalytics

Analytics by type and period. In production, confirm date range and scope before running.

## Main Mutations

### createMessage

Creates a message.

Confirmation should include endpoint, environment, company, branch, app, user, `message_verb`, slug, `is_public`, distribution, and exact variables.

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateMessage($input: MessageInput!) { createMessage(input: $input) { id uuid slug is_public message messageType { id name verb } created_at } }",
  "variables": {
    "input": {
      "message_verb": "note",
      "slug": "example-note",
      "is_public": 0,
      "is_locked": 0,
      "message": { "title": "Example", "body": "Example message" }
    }
  }
}
JSON
```

### updateMessage

Updates an existing message. Requires permissions. If you send `message`, it replaces the full JSON.

### deleteMessage, deleteMultipleMessages, deleteAllMessages

Destructive. Require second confirmation.

`deleteAllMessages` deletes all messages for the authenticated user in the active app. Treat as extremely dangerous, especially in production.

### restoreMessage

Restores a soft-deleted message. Requires confirmation.

### interactionMessage, likeMessage, disLikeMessage, shareMessage, viewMessage

Interaction mutations. They can affect counters, analytics, feeds, and recommendations.

### attachTopicToMessage, detachTopicToMessage

Attach or remove topics. Confirm `message_id` and `topic_id` in the same context.

### attachFileToMessage, uploadFileToMessage

Multipart upload only. Do not use normal JSON. Confirm app and message-type file constraints.

## DistributionInput

```graphql
input DistributionInput {
  distributionType: DistributionType!
  channels: [ID!]!
  followers: [ID!]!
}
```

Enum values: `ALL`, `Channels`, `Followers`.

`distribution` can trigger delivery to channels and users. Treat as high impact in production.

## Safe Configuration Message Flow

1. Confirm runtime context.
2. Search `messageTypes` by verb.
3. Search existing messages by `slug` or `search`.
4. Confirm create vs update.
5. Show exact variables.
6. Execute mutation.
7. Re-query by `id`/`slug` and summarize result.

## Common Errors

- `Unauthenticated`: missing auth or runtime user.
- `You are not allowed to edit this message`: user is not owner/admin.
- `The message does not belong to the authenticated user`: upload not allowed for that user.
- `Cannot query field "messages"`: wrong endpoint/schema/cache.
- `Provide only one of channel_uuid or channel_slug, not both.`
- `Cannot delete a message type that has been used by messages`.
- JSON parse error: malformed payload.
- Upload error: attempted file upload through JSON instead of multipart.

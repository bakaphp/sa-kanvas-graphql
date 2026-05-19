# Kanvas FAQ Messages GraphQL

This document explains how to configure Social messages of type `faqs` through Kanvas GraphQL runtime.

It is not a repository modification guide.

## Goal

Create or update Social messages where `message_verb` is `faqs` and `message` is a structured JSON object containing dealership information, sales hours, FAQs, and disclaimer.

The repository does not show a hardcoded `faqs` type. Social Messages resolve the type through `MessageType.verb`. For FAQ messages, use:

```text
faqs
```

## Safety And Context

Before any request, confirm context:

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

Never reuse an FAQ message from another company, branch, or environment. FAQ messages may be public, so confirm company, app, and `is_public` before create/update.

## Safe Flow

1. Confirm runtime context.
2. Search `MessageType` for `verb = faqs` or `name = faqs`.
3. If missing, either let `createMessage` create it automatically with `message_verb: "faqs"`, or explicitly create it with `createMessageType` if admin context and `languages_id` are known.
4. Search for an existing FAQ message for the same company/app/dealer.
5. Create or update the message with `message` as an object, not a serialized JSON string.
6. Re-query and verify `messageType.verb`, `slug`, `is_public`, and content.

## Find The `faqs` Type

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "query FindFaqMessageTypes($search: String, $first: Int!) { messageTypes(search: $search, first: $first) { data { id uuid name verb languages_id template templates_plura } paginatorInfo { currentPage hasMorePages total } } }",
  "variables": { "search": "faqs", "first": 10 }
}
JSON
```

Confirm the correct result has `verb: faqs`.

## Optional: Create MessageType Explicitly

This is optional because `createMessage` can create the type if missing. Explicit creation requires `@guardByAdmin` and a valid `languages_id`.

```json
{
  "input": {
    "languages_id": 1,
    "name": "faqs",
    "verb": "faqs",
    "template": null,
    "templates_plura": "faqs"
  }
}
```

## FAQ JSON Payload

Use a JSON object in `message`, not an escaped JSON string.

Example payload for BMW of Schererville:

```json
{
  "dealership": {
    "name": "BMW of Schererville",
    "address": "1400 US Highway 41, Schererville, IN 46375",
    "phone": "(219) 864-7333",
    "website": "https://www.bmwofschererville.com"
  },
  "sales_hours": {
    "monday_thursday": "9:00 AM \u2013 8:00 PM",
    "friday_saturday": "9:00 AM \u2013 6:00 PM",
    "sunday": "Closed"
  },
  "faqs": [
    { "question": "Do you take trade-ins?", "answer": "Yes. BMW of Schererville accepts trade-ins for any make or model. You can get a quick estimate online or bring your vehicle in for an appraisal during your visit." },
    { "question": "Can I order or customize a new BMW?", "answer": "Absolutely. You can build your BMW through the Build Your Own tool on BMWUSA.com or directly with a BMW Client Advisor at the dealership." },
    { "question": "What financing options are available?", "answer": "They offer BMW Financial Services financing and leasing programs, including special APR and lease offers. You can apply for pre-approval online." },
    { "question": "Do you sell Certified Pre-Owned (CPO) BMWs?", "answer": "Yes. All CPO BMWs undergo a comprehensive inspection, come with an extended limited warranty, and include 24/7 roadside assistance." },
    { "question": "How can I schedule a test drive?", "answer": "You can schedule online at bmwofschererville.com or call the sales department at (219) 864-7333." },
    { "question": "Do you deliver vehicles?", "answer": "BMW of Schererville offers home delivery and remote purchase options. A Client Advisor can walk you through digital signing and arrange for delivery." },
    { "question": "Are there any specials or incentives right now?", "answer": "Yes, including lease and finance specials, loyalty credits, and college graduate or military incentives. Check the website's Offers section for current deals." },
    { "question": "What should I bring when buying a car?", "answer": "Valid driver's license, proof of insurance, payment method or financing approval, and title/loan payoff info if trading in." },
    { "question": "Do you sell electric or hybrid BMWs?", "answer": "Yes \u2014 models like the i4, iX, and X5 xDrive50e are available. Advisors can assist with EV tax credit eligibility and charger installation options." }
  ],
  "disclaimer": "\u00a9 2025 BMW of Schererville. All information subject to change. For the most current offers and details, visit bmwofschererville.com."
}
```

## Create FAQ Message

Recommended fields:

- `message_verb`: `faqs`
- `message`: FAQ JSON object
- `slug`: unique dealer/context slug, for example `bmw-of-schererville-faqs`
- `is_public`: `1` if publicly visible, `0` if private
- `is_locked`: `1` if clients should not alter/interact with it, depending on product convention

```bash
curl -sS "$KANVAS_GRAPHQL_ENDPOINT" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Kanvas-App: $KANVAS_APP_ID" \
  -H "X-Kanvas-Key: $KANVAS_ADMIN_KEY" \
  -H "X-Kanvas-Location: $KANVAS_COMPANY_BRANCH_ID" \
  --data @- <<'JSON'
{
  "query": "mutation CreateFaqMessage($input: MessageInput!) { createMessage(input: $input) { id uuid slug is_public is_locked message messageType { id name verb } created_at } }",
  "variables": {
    "input": {
      "message_verb": "faqs",
      "slug": "bmw-of-schererville-faqs",
      "is_public": 1,
      "is_locked": 1,
      "message": {
        "dealership": { "name": "BMW of Schererville", "address": "1400 US Highway 41, Schererville, IN 46375", "phone": "(219) 864-7333", "website": "https://www.bmwofschererville.com" },
        "sales_hours": { "monday_thursday": "9:00 AM \u2013 8:00 PM", "friday_saturday": "9:00 AM \u2013 6:00 PM", "sunday": "Closed" },
        "faqs": [
          { "question": "Do you take trade-ins?", "answer": "Yes. BMW of Schererville accepts trade-ins for any make or model. You can get a quick estimate online or bring your vehicle in for an appraisal during your visit." },
          { "question": "Can I order or customize a new BMW?", "answer": "Absolutely. You can build your BMW through the Build Your Own tool on BMWUSA.com or directly with a BMW Client Advisor at the dealership." },
          { "question": "What financing options are available?", "answer": "They offer BMW Financial Services financing and leasing programs, including special APR and lease offers. You can apply for pre-approval online." },
          { "question": "Do you sell Certified Pre-Owned (CPO) BMWs?", "answer": "Yes. All CPO BMWs undergo a comprehensive inspection, come with an extended limited warranty, and include 24/7 roadside assistance." },
          { "question": "How can I schedule a test drive?", "answer": "You can schedule online at bmwofschererville.com or call the sales department at (219) 864-7333." },
          { "question": "Do you deliver vehicles?", "answer": "BMW of Schererville offers home delivery and remote purchase options. A Client Advisor can walk you through digital signing and arrange for delivery." },
          { "question": "Are there any specials or incentives right now?", "answer": "Yes, including lease and finance specials, loyalty credits, and college graduate or military incentives. Check the website's Offers section for current deals." },
          { "question": "What should I bring when buying a car?", "answer": "Valid driver's license, proof of insurance, payment method or financing approval, and title/loan payoff info if trading in." },
          { "question": "Do you sell electric or hybrid BMWs?", "answer": "Yes \u2014 models like the i4, iX, and X5 xDrive50e are available. Advisors can assist with EV tax credit eligibility and charger installation options." }
        ],
        "disclaimer": "\u00a9 2025 BMW of Schererville. All information subject to change. For the most current offers and details, visit bmwofschererville.com."
      }
    }
  }
}
JSON
```

## Update FAQ Message

Use `updateMessage` with the full `message` object. The observed resolver replaces `message`; do not assume partial merge.

Before update: query current message, show the expected diff, confirm `is_public`, and confirm replacement of the full JSON.

## Risks

- Duplicate FAQ messages for the same dealer can cause the UI/agent to use the wrong one.
- `is_public: 1` can expose content in feeds/search.
- Do not send `message` as a string like `"{...}"`; send a JSON object.
- Public messages may be indexed depending on app settings.
- `createMessage` fires a created workflow after saving.

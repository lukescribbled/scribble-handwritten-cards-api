# Scribble Cards API reference

[Scribble Cards](https://scribblecards.com) sends greeting cards written with a real pen. Use its API to send a handwritten thank-you when an order is paid, a deal closes, or another event happens in your app. Scribble Cards addresses and posts the card to a US address.

[openapi.json](./openapi.json) is an OpenAPI 3.1 specification for the public v1 API. It describes 24 operations across 16 paths: sending and tracking cards, account metadata, designs and handwriting, credits, contacts, batches, recurring automations and webhooks. The API documentation is at [scribblecards.com/docs/api](https://scribblecards.com/docs/api).

Create a key under [Integrations](https://scribblecards.com/app/integrations), then send it in the `Authorization: Bearer <YOUR_API_KEY>` header. Start with `GET https://scribblecards.com/api/v1/me`; this checks the account without creating a card. Each operation states its required key scopes. The default rate is 120 requests per minute per key.

Sending through `POST /cards` creates a real card and charges one prepaid credit when its status is `scheduled`. A `held` result is also HTTP 201 but is not charged. There is no sandbox or test-key mode. The examples are fictional, including their addresses; use them to understand the format, not as live sending instructions. Select a design and handwriting from the list endpoints, send finished message text, and supply an `Idempotency-Key` for retries. The configured retention is 24 hours, with periodic cleanup; this is not permanent deduplication. Arrival dates are estimates.

A batch is prepared before it is submitted. Recurring automations are created inactive and need a separate activation call before they can spend credits. Inbound hooks use a secret URL instead of a bearer key. Outgoing webhooks are signed and can arrive more than once or out of order.

This version was checked against the application source on December 6, 2026. JSON parsing, local references, operation identifiers, path parameters, required properties and ten fictional examples passed offline checks; the examples were validated with a JSON Schema 2020-12 validator. A full OpenAPI 3.1 validator was unavailable. The code changes it describes went live on scribblecards.com on December 6, 2026.

The specification records current limits: only card and contact lists support continuation cursors; other lists may return `has_more` without a cursor. Batch problem reporting is capped at 25 rows. Contact imports can make partial changes before a later error. Review these operation descriptions before building retry or synchronization logic.

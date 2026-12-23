---
title: Receive outbound webhooks
slug: /outbound-webhooks
---

Parcelis sends `maintenance.ticket.created` when a ticket is created from Maintenance or Unit Details and the organization has an enabled subscription. Configure your receiver to accept an HTTPS `POST` with `Content-Type: application/json`.

## Event format

```json
{
  "id": "65742346-350c-4a70-97e0-c2a8ba452742",
  "type": "maintenance.ticket.created",
  "version": 1,
  "occurredAt": "2026-11-28T16:04:00.000Z",
  "test": false,
  "data": {
    "id": 42,
    "ticketNumber": 1042,
    "title": "Replace hallway light",
    "propertyId": 7,
    "unitIds": [12, 13],
    "categoryId": 3,
    "priority": "medium",
    "status": "new",
    "createdAt": "2026-11-28T16:04:00.000Z"
  }
}
```

A property-level ticket can have an empty `unitIds` array. `categoryId` can be null. The snapshot excludes the description, requester contacts, entry instructions, and attachments. A test delivery has `test: true` and synthetic ticket data. Check the test flag before starting production automation.

## Verify the signature

When an endpoint has a signing secret, Parcelis includes the timestamp and signature headers on every delivery. Unsigned deliveries omit both headers. If your receiver expects a signature, reject requests with missing signing headers.

1. Read the raw request body before parsing the JSON. Read `X-Parcelis-Webhook-Timestamp` as Unix time in seconds and `X-Parcelis-Webhook-Signature` as `v1=<64 lowercase hex characters>`.
2. Compute HMAC-SHA256 using the endpoint signing secret as UTF-8 text. Feed it the timestamp header exactly as received, one literal period, and the raw body bytes in that order.
3. Decode the received hex digest and compare it with your computed digest using a constant-time comparison. Reject an invalid signature or a timestamp outside your replay window. Five minutes is a reasonable starting window when both clocks are synchronized.
4. Parse the verified JSON and check its event type and version.

For signed endpoints, retries and resends use a fresh timestamp and the endpoint's current signing secret. Keep the Parcelis endpoint and receiver secrets in sync when rotating them.

## Acknowledge and deduplicate

Return a `2xx` response within five seconds. Save the event ID with your work or hand it off to a durable queue before responding. If you receive an event ID you already processed, return `2xx` without running the automation again.

Parcelis retries network errors, timeouts, HTTP `429`, and HTTP `5xx`. A delivery gets up to five attempts per run, with delays of about 5, 15, 45, and 135 seconds between attempts. Other non-2xx responses fail the delivery without an automatic retry. Parcelis does not follow redirects. Automatic retries, manual resends, and recovery after interruptions reuse the same event ID and snapshot. To resend a failed delivery, open **Settings → Organization → Webhooks → Actions → Logs**, select **Details** on the failed attempt, and choose **Resend delivery**. The original destination must still be configured and enabled for the event.

## Self-hosted configuration

Generate a 32-byte base64 encryption key with `openssl rand -base64 32`. Set `WEBHOOK_ENDPOINT_ENCRYPTION_KEY` to that value in both the API and worker environments. With either of the repository’s Docker Compose configurations, set the key in the deployment `.env` file and recreate both services to load it. This installation key protects saved destination URLs, including those for unsigned webhooks, and any configured signing secrets. If the webhook form reports that encryption is unavailable, check that both services received the same key. Store it with your deployment secrets and back it up for recovery.

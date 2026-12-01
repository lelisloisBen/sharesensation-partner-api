# ShareSensation Partner API

The ShareSensation Partner API lets travel platforms, online travel agencies and
concierge services discover bookable activities and experiences, check live
availability, price them, reserve capacity and manage reservations on behalf of
their own customers.

This document is the integration reference for **API version `v1`**.

> **Current status.** The **sandbox** is fully functional and is where every
> integration starts. **Production reservations and financial operations are not
> enabled** and are available only after a separate commercial agreement and
> onboarding. See [Production access](#production-access) for exactly what is
> and is not available today.

---

## Contents

1. [Overview](#overview)
2. [Integration prerequisites](#integration-prerequisites)
3. [Environments and base URLs](#environments-and-base-urls)
4. [Conventions](#conventions)
5. [Authentication (OAuth 2.0)](#authentication-oauth-20)
6. [Scopes](#scopes)
7. [Quick start](#quick-start)
8. [Endpoint reference](#endpoint-reference)
   - [Status and capabilities](#status-and-capabilities)
   - [Activity discovery](#activity-discovery)
   - [Availability](#availability)
   - [Quotes](#quotes)
   - [Capacity holds](#capacity-holds)
   - [Bookings](#bookings)
   - [Vouchers](#vouchers)
   - [Cancellations](#cancellations)
   - [Webhooks](#webhooks)
   - [Financial reports](#financial-reports)
9. [Booking lifecycle](#booking-lifecycle)
10. [Idempotency](#idempotency)
11. [Webhook signatures](#webhook-signatures)
12. [Errors](#errors)
13. [Rate limits](#rate-limits)
14. [Sandbox guide and test scenarios](#sandbox-guide-and-test-scenarios)
15. [Production access](#production-access)
16. [Versioning](#versioning)
17. [Support](#support)

---

## Overview

A typical integration follows five steps:

```
 discover            price               reserve              confirm             service
┌──────────┐      ┌─────────┐        ┌───────────┐       ┌────────────┐      ┌───────────┐
│activities│ ───▶ │  quote  │ ─────▶ │   hold    │ ────▶ │  booking   │ ───▶ │  voucher  │
│  + slots │      │(15 min) │        │ (10 min)  │       │            │      │           │
└──────────┘      └─────────┘        └───────────┘       └────────────┘      └───────────┘
                                       optional            instant or           cancel if
                                                           on request           needed
```

- **Server-to-server.** Call the API from your backend. It does not send CORS
  headers and must not be called from a browser or a mobile app.
- **JSON over HTTPS.** Requests and responses are JSON. Plain HTTP is refused.
- **You own the customer.** You send the lead traveller's details with each
  booking. Your customers do not need a ShareSensation account.
- **Two booking types.** Some activities confirm instantly. Others are confirmed
  by the activity provider and start as `pending`. The API always tells you
  which one you are dealing with and never presents an on-request activity as
  instantly confirmable.

## Integration prerequisites

- A ShareSensation partner account and **sandbox credentials**
  (a `client_id` and a `client_secret`), issued by the ShareSensation team.
- A backend able to make outbound HTTPS requests with TLS 1.2 or later.
- A secret store for your `client_secret` and webhook signing secret. Never put
  either in source control, client-side code, URLs or logs.
- Optional: an HTTPS endpoint on a public hostname to receive webhooks.
- Optional: your egress IP addresses or ranges, if you want access restricted
  to them.

To request access, write to **team@sharesensations.com**.

## Environments and base URLs

| Environment | Base URL | Data |
| --- | --- | --- |
| Sandbox | `https://api.sharesensations.com/api/partners/sandbox/v1` | Synthetic activities, simulated reservations and payments |
| Production | `https://api.sharesensations.com/api/partners/v1` | Real inventory. Restricted, see [Production access](#production-access) |

The two environments are fully separate:

- Each has **its own credentials**. Sandbox credentials start with `ss_sbx_` and
  production credentials with `ss_live_`.
- **Sandbox credentials and tokens are rejected by production, and production
  credentials and tokens are rejected by the sandbox.** The environment is
  determined by the URL you call, never by a parameter.
- Nothing you do in the sandbox can create a real reservation, charge a payment
  method, pay a provider or notify a real customer.

## Conventions

| Topic | Rule |
| --- | --- |
| Transport | HTTPS only. |
| Format | `application/json` request and response bodies (the token endpoint uses `application/x-www-form-urlencoded`, as OAuth 2.0 requires). |
| Unknown fields | Rejected with `400 validation_error`. Send only documented fields. |
| Timestamps | ISO 8601 in **UTC** with a `Z` suffix, e.g. `2026-12-03T22:00:00.000Z`. |
| Time zones | Every activity and slot carries its IANA time zone (e.g. `America/New_York`), plus `local_date` and `local_start_time` for display. |
| Money | **Integer minor units** with an ISO 4217 currency: `{"amount_minor": 12900, "currency": "USD"}` is USD 129.00. Never floating point. |
| Identifiers | Opaque, stable strings with a type prefix: `quo_…` (quote), `hld_…` (hold), `bkg_…` (booking), `whk_…` (webhook), `evt_…` (event), `txn_…` (transaction). Treat them as case-sensitive strings of up to 64 characters. |
| Pagination | `page` (from 1) and `limit` (1–100, default 20). List responses return `data` and a `pagination` object. |
| Correlation | Every response has an `X-Request-Id` header, repeated in error bodies as `request_id`. Send your own `X-Request-Id` (8–64 characters, letters, digits, `_`, `-`) to have it echoed. Quote it in support requests. |
| Caching | Responses are `Cache-Control: no-store`. |
| Request size | 100 KB maximum. |

Pagination object:

```json
{ "page": 1, "limit": 20, "total": 42, "total_pages": 3, "has_more": true }
```

## Authentication (OAuth 2.0)

The API uses the OAuth 2.0 **client credentials** grant
([RFC 6749 §4.4](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4)).

1. Exchange your `client_id` and `client_secret` for an access token.
2. Send the token as `Authorization: Bearer <token>` on every other request.
3. Request a new token when it expires. Tokens last **15 minutes** and there is
   no refresh token.

### `POST /oauth/token`

Send the credentials with HTTP Basic authentication (recommended) or as form
fields. Credentials are never accepted in the query string.

```bash
curl -X POST 'https://api.sharesensations.com/api/partners/sandbox/v1/oauth/token' \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d 'grant_type=client_credentials'
```

| Field | Required | Description |
| --- | --- | --- |
| `grant_type` | yes | Must be `client_credentials`. |
| `client_id`, `client_secret` | yes | In the `Authorization: Basic` header or the form body. |
| `scope` | no | Space-separated scopes. Omit to receive every scope your credentials allow. |

Response `200`:

```json
{
  "access_token": "sst_sbx_EXAMPLE",
  "token_type": "Bearer",
  "expires_in": 900,
  "scope": "activities:read availability:read quotes:write bookings:read bookings:write bookings:cancel vouchers:read webhooks:manage reports:read"
}
```

Token errors follow the OAuth 2.0 format:

```json
{ "error": "invalid_client", "error_description": "Client authentication failed.", "request_id": "req_…" }
```

| `error` | Status | Meaning |
| --- | --- | --- |
| `invalid_client` | 401 (Basic auth) or 400 (form body) | Unknown client, wrong secret, revoked or expired credentials, or credentials for the other environment. |
| `invalid_scope` | 400 | A requested scope is not allowed for these credentials. |
| `invalid_request`, `unsupported_grant_type`, `unauthorized_client` | 400 | Malformed request or a grant other than `client_credentials`. |
| `access_denied` | 403 / 503 | The credentials are valid but access is closed. A `code` field says why: `partner_suspended`, `sandbox_access_disabled`, `production_access_disabled`, `external_access_disabled`, `ip_not_allowed`, `sandbox_disabled`, `production_disabled`. |

### Using the token

```bash
curl 'https://api.sharesensations.com/api/partners/sandbox/v1/activities' \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

Guidance:

- Cache the token and reuse it until shortly before `expires_in` elapses. Do not
  request a token per call: the token endpoint is rate limited.
- On `401` with `token_expired`, request a new token and retry once.
- Tokens are accepted only in the `Authorization` header.

### Credential rotation and revocation

- **Rotation.** ShareSensation can issue a new secret while the previous one
  keeps working for an agreed overlap window, so you can deploy the new secret
  without downtime. After the window the old secret stops working.
- **Revocation.** Credentials and tokens can be revoked at any time and stop
  working on the next request. If you suspect a secret has leaked, contact
  team@sharesensations.com immediately.
- **IP allowlisting (optional).** Access can be restricted to your IP addresses
  or CIDR ranges. Requests from elsewhere receive `403 ip_not_allowed`.

## Scopes

| Scope | Grants |
| --- | --- |
| `activities:read` | Categories, destinations, activity list and detail. |
| `availability:read` | Availability for an activity. |
| `quotes:write` | Create and read quotes. |
| `bookings:read` | Read bookings and holds. |
| `bookings:write` | Create holds and bookings, release holds. |
| `bookings:cancel` | Cancel bookings. |
| `vouchers:read` | Retrieve booking vouchers. |
| `webhooks:manage` | Manage webhook endpoints, read deliveries and events. |
| `reports:read` | Transaction and settlement reports. |

A request without the required scope receives `403 insufficient_scope`, with the
missing scope in `error.details.required_scope`.

## Quick start

The complete flow in the sandbox. `BASE` is the sandbox base URL.

```bash
BASE='https://api.sharesensations.com/api/partners/sandbox/v1'

# 1. Token
ACCESS_TOKEN=$(curl -s -X POST "$BASE/oauth/token" -u "$CLIENT_ID:$CLIENT_SECRET" \
  -d 'grant_type=client_credentials' | jq -r .access_token)
AUTH="Authorization: Bearer $ACCESS_TOKEN"

# 2. Find an activity
curl -s "$BASE/activities?category=sailing&participants=2" -H "$AUTH"

# 3. Check availability and pick a start_at
curl -s "$BASE/activities/sbxact_sunset_sailing/availability?participants=2" -H "$AUTH"

# 4. Quote
curl -s -X POST "$BASE/quotes" -H "$AUTH" -H 'Content-Type: application/json' \
  -d '{"activity_id":"sbxact_sunset_sailing","start_at":"2026-12-03T22:00:00.000Z","participants":2}'

# 5. Hold the capacity (optional, recommended)
curl -s -X POST "$BASE/holds" -H "$AUTH" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: hold-7f3c2a9e41' \
  -d '{"quote_id":"quo_b2t862f8hgx9xqdkuu3tgy"}'

# 6. Book
curl -s -X POST "$BASE/bookings" -H "$AUTH" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: booking-2026-000123' \
  -d '{
        "hold_id": "hld_d2ck5ezw9mqecp9f5xmvz3",
        "partner_reference": "ACME-2026-000123",
        "lead_traveler": {
          "first_name": "Jordan", "last_name": "Rivera",
          "email": "jordan.rivera@example.com"
        }
      }'

# 7. Voucher
curl -s "$BASE/bookings/bkg_q6ryyga649p5k4gg5v7uaa/voucher" -H "$AUTH"
```

## Endpoint reference

All paths are relative to the base URL of the environment. Unless stated, an
endpoint is available in the sandbox and requires a bearer token.

| Method | Path | Scope | Sandbox | Production |
| --- | --- | --- | --- | --- |
| POST | `/oauth/token` | – | ✅ | ✅ (onboarded partners) |
| GET | `/health` | – | ✅ | ✅ |
| GET | `/capabilities` | any | ✅ | ✅ |
| GET | `/categories` | `activities:read` | ✅ | ✅ approved inventory only |
| GET | `/destinations` | `activities:read` | ✅ | ✅ approved inventory only |
| GET | `/activities` | `activities:read` | ✅ | ✅ approved inventory only |
| GET | `/activities/{activity_id}` | `activities:read` | ✅ | ✅ approved inventory only |
| GET | `/activities/{activity_id}/availability` | `availability:read` | ✅ | ❌ `501 not_available_in_production` |
| POST | `/quotes` | `quotes:write` | ✅ | ❌ `403 production_bookings_disabled` |
| GET | `/quotes/{quote_id}` | `quotes:write` | ✅ | ❌ |
| POST | `/holds` | `bookings:write` | ✅ | ❌ |
| GET | `/holds/{hold_id}` | `bookings:read` | ✅ | ❌ |
| DELETE | `/holds/{hold_id}` | `bookings:write` | ✅ | ❌ |
| POST | `/bookings` | `bookings:write` | ✅ | ❌ |
| GET | `/bookings` | `bookings:read` | ✅ | ✅ (returns an empty list) |
| GET | `/bookings/{booking_id}` | `bookings:read` | ✅ | ❌ `404` |
| POST | `/bookings/{booking_id}/cancel` | `bookings:cancel` | ✅ | ❌ |
| GET | `/bookings/{booking_id}/voucher` | `vouchers:read` | ✅ | ❌ `404` |
| POST | `/webhooks` | `webhooks:manage` | ✅ | ✅ |
| GET | `/webhooks` | `webhooks:manage` | ✅ | ✅ |
| PATCH | `/webhooks/{webhook_id}` | `webhooks:manage` | ✅ | ✅ |
| DELETE | `/webhooks/{webhook_id}` | `webhooks:manage` | ✅ | ✅ |
| GET | `/webhooks/{webhook_id}/deliveries` | `webhooks:manage` | ✅ | ✅ |
| POST | `/webhooks/{webhook_id}/test` | `webhooks:manage` | ✅ | ✅ |
| GET | `/events` | `webhooks:manage` | ✅ | ✅ |
| GET | `/reports/transactions` | `reports:read` | ✅ simulated | ❌ `403 financial_operations_disabled` |
| GET | `/reports/settlements` | `reports:read` | ✅ simulated | ❌ `403 financial_operations_disabled` |
| POST | `/test/reset` | `bookings:write` | ✅ sandbox only | – |
| POST | `/test/bookings/{booking_id}/host-decision` | `bookings:write` | ✅ sandbox only | – |
| POST | `/test/events/activity-updated` | `webhooks:manage` | ✅ sandbox only | – |

### Status and capabilities

#### `GET /health`

No authentication. Returns `200` when the environment is up.

```json
{ "status": "ok", "environment": "sandbox", "api_version": "v1", "time": "2026-12-01T19:08:00.000Z" }
```

If the environment is switched off it returns `503` with `partner_api_disabled`,
`sandbox_disabled` or `production_disabled`.

#### `GET /capabilities`

Describes what your credentials can do in this environment: granted scopes,
enabled features and your limits. Call it at start-up instead of hard-coding
assumptions.

```json
{
  "environment": "sandbox",
  "api_version": "v1",
  "partner": { "id": "acme_travel", "name": "Acme Travel" },
  "granted_scopes": ["activities:read", "availability:read", "quotes:write", "bookings:read", "bookings:write", "bookings:cancel", "vouchers:read", "webhooks:manage", "reports:read"],
  "features": {
    "activity_discovery": true, "availability": true, "quotes": true, "holds": true,
    "bookings": true, "cancellations": true, "vouchers": true, "webhooks": true,
    "financial_reports": true, "simulated_payments": true
  },
  "production_locks": null,
  "limits": {
    "access_token_ttl_seconds": 900, "quote_ttl_seconds": 900, "hold_ttl_seconds": 600,
    "rate_limit_per_minute": 120, "concurrent_requests": 10, "max_request_bytes": 102400,
    "max_page_size": 100, "availability_window_days": 90, "availability_max_range_days": 31
  },
  "event_types": ["booking.created", "booking.confirmed", "booking.declined", "booking.expired", "booking.cancelled", "booking.refunded", "hold.created", "hold.released", "activity.updated", "webhook.test"],
  "notes": ["All sandbox data is synthetic. No real reservation, payment, payout or notification is ever created."]
}
```

In production, `production_locks` reports
`{"booking_writes_enabled": false, "financial_operations_enabled": false}`.

### Activity discovery

You only ever see inventory you are authorized to distribute. An activity you
are not authorized for behaves exactly like one that does not exist (`404`).

#### `GET /categories`

```json
{ "data": [ { "id": "sailing", "name": "Sailing", "activity_count": 2 } ] }
```

#### `GET /destinations`

```json
{ "data": [ { "id": "miami", "name": "Miami, FL", "country": "US", "timezone": "America/New_York", "latitude": 25.7617, "longitude": -80.1918, "activity_count": 20 } ] }
```

#### `GET /activities`

Search and filter the catalog.

| Query parameter | Type | Description |
| --- | --- | --- |
| `page`, `limit` | integer | Pagination. `limit` 1–100, default 20. |
| `q` | string (2–80) | Free-text search on title, summary and area. |
| `category` | string | A category `id` from `/categories`. |
| `destination` | string | A destination `id` from `/destinations`. |
| `area` | string | Neighbourhood or city, e.g. `Key Biscayne`. |
| `booking_type` | `instant` \| `request` | Confirmation type. |
| `language` | ISO 639-1 | Activities offered in this language, e.g. `es`. |
| `participants` | integer | Activities that accept a party of this size. |
| `date_from`, `date_to` | `YYYY-MM-DD` | Activities that run on at least one date in the range. |
| `min_price`, `max_price` | integer (minor units) | Bounds on the "from" price. |
| `latitude`, `longitude` | number | Search centre. Both are required together. |
| `radius_km` | number | Radius around the centre. Default 25. |
| `sort` | `recommended` \| `price_asc` \| `price_desc` \| `duration` | Default `recommended`. |

```bash
curl "$BASE/activities?category=sailing&participants=2&sort=price_asc&limit=1" -H "$AUTH"
```

```json
{
  "data": [
    {
      "id": "sbxact_learn_to_sail",
      "title": "Learn to Sail on Biscayne Bay",
      "summary": "Hands-on three-hour sailing lesson on a keelboat: rigging, steering, tacking and jibing.",
      "category": { "id": "sailing", "name": "Sailing" },
      "destination": { "id": "miami", "name": "Miami, FL", "country": "US" },
      "location": {
        "area": "Coconut Grove",
        "address": "Dinner Key area, 3400 Pan American Dr, Miami, FL 33133",
        "latitude": 25.7275,
        "longitude": -80.2372,
        "timezone": "America/New_York"
      },
      "duration_minutes": 180,
      "booking_type": "instant",
      "instant_confirmation": true,
      "pricing": { "type": "per_person", "from": { "amount_minor": 12900, "currency": "USD" } },
      "participants": { "min": 1, "max": 4, "minimum_age": 10 },
      "languages": ["en", "es"],
      "cancellation_policy": {
        "type": "moderate",
        "description": "Full refund if cancelled at least 7 days before the start time, 50% refund up to 48 hours before, no refund after that."
      },
      "provider": { "id": "sbxprov_baysail", "name": "Bay Breeze Sailing Co. (Sandbox Demo)" },
      "image": { "url": "https://…/image.jpg", "alt": "blue and white sailboat on ocean during daytime" },
      "is_synthetic": true,
      "updated_at": "2026-12-01T19:08:00.784Z"
    }
  ],
  "pagination": { "page": 1, "limit": 1, "total": 2, "total_pages": 2, "has_more": true }
}
```

Field notes:

- `booking_type` is `instant` or `request`. `instant_confirmation` is `true`
  only for `instant`.
- `pricing.type` is `per_person` (price × participants) or `per_session` (one
  price for the group, up to `participants.max`).
- `is_synthetic` is `true` for all sandbox data and `false` for real inventory.

#### `GET /activities/{activity_id}`

The list item plus `description`, `includes`, `requirements`, `images`
(each with `url`, `alt`, `attribution`, `license`) and `schedule`.

### Availability

#### `GET /activities/{activity_id}/availability`

| Query parameter | Type | Description |
| --- | --- | --- |
| `from` | `YYYY-MM-DD` | First local date. Default: today in the activity's time zone. |
| `to` | `YYYY-MM-DD` | Last local date. Default: `from` + 13 days. Maximum range 31 days. |
| `participants` | integer | Party size used to compute each slot's `status`. Default 1. |

Slots are available up to 90 days ahead. Past start times are never returned.

```json
{
  "activity_id": "sbxact_sunset_sailing",
  "from": "2026-12-01",
  "to": "2026-12-14",
  "timezone": "America/New_York",
  "participants": 2,
  "booking_type": "instant",
  "slots": [
    {
      "start_at": "2026-12-03T22:00:00.000Z",
      "end_at": "2026-12-04T00:00:00.000Z",
      "local_date": "2026-12-03",
      "local_start_time": "17:00",
      "timezone": "America/New_York",
      "status": "available",
      "remaining_capacity": 6,
      "capacity_unit": "participant",
      "booking_type": "instant",
      "unit_price": { "amount_minor": 9500, "currency": "USD" }
    }
  ]
}
```

| `status` | Meaning |
| --- | --- |
| `available` | Enough capacity for the requested `participants`. |
| `insufficient_capacity` | Some capacity is left, but less than requested. |
| `sold_out` | No capacity left. |

`capacity_unit` is `participant` for per-person activities and `session` for
per-session activities (for example, one private boat per start time).

Availability is a snapshot. Capacity is only guaranteed once you hold or book it.

### Quotes

A quote is a priced offer for one activity, one start time and one party size.
It fixes the price for a limited time.

#### `POST /quotes`

| Field | Required | Description |
| --- | --- | --- |
| `activity_id` | yes | Activity identifier. |
| `start_at` | yes | A `start_at` exactly as returned by the availability endpoint. |
| `participants` | yes | Party size, within the activity's `participants.min`–`max`. |
| `sandbox.expires_in_seconds` | no | **Sandbox only.** Shortens the quote's life (1–3600) to test expiry. |

`Idempotency-Key` is optional here.

Response `201`:

```json
{
  "id": "quo_b2t862f8hgx9xqdkuu3tgy",
  "status": "open",
  "activity_id": "sbxact_sunset_sailing",
  "start_at": "2026-12-03T22:00:00.000Z",
  "end_at": "2026-12-04T00:00:00.000Z",
  "participants": 2,
  "booking_type": "instant",
  "instant_confirmation": true,
  "price": {
    "currency": "USD",
    "unit_price_minor": 9500,
    "subtotal_minor": 19000,
    "taxes_minor": 1330,
    "fees_minor": 0,
    "total_minor": 20330
  },
  "cancellation_policy": {
    "type": "flexible",
    "description": "Full refund if cancelled at least 24 hours before the start time. No refund after that."
  },
  "expires_at": "2026-12-01T19:23:00.854Z",
  "created_at": "2026-12-01T19:08:00.854Z",
  "is_simulated": true
}
```

**Quote expiration.** A quote is valid for **15 minutes** (`expires_at`). Its
`status` is `open`, `expired` or `consumed` (used for a booking). An expired
quote cannot be held or booked (`410 quote_expired`): request a new one. A quote
does not reserve capacity. In the sandbox, taxes are simulated.

| Error | Status | When |
| --- | --- | --- |
| `activity_not_found` | 404 | Unknown, paused or unauthorized activity. |
| `invalid_slot` | 422 | `start_at` is not a start time of this activity. |
| `slot_in_past` / `slot_out_of_window` | 422 | The start time has passed or is more than 90 days ahead. |
| `invalid_participant_count` | 422 | Party size outside the activity's range. |
| `insufficient_capacity` | 409 | Not enough capacity. `error.details.remaining_capacity` says how much is left. |

#### `GET /quotes/{quote_id}`

Returns the quote with its current `status`.

### Capacity holds

A hold reserves the capacity of a quote for a short time while your customer
completes checkout on your side. Holds are optional: you can book straight from
a quote, but then capacity is only checked at booking time.

#### `POST /holds`

Requires an `Idempotency-Key` header.

| Field | Required | Description |
| --- | --- | --- |
| `quote_id` | yes | An open quote. |
| `sandbox.expires_in_seconds` | no | **Sandbox only.** Shortens the hold's life to test expiry. |

Response `201`:

```json
{
  "id": "hld_d2ck5ezw9mqecp9f5xmvz3",
  "status": "active",
  "quote_id": "quo_b2t862f8hgx9xqdkuu3tgy",
  "activity_id": "sbxact_sunset_sailing",
  "start_at": "2026-12-03T22:00:00.000Z",
  "participants": 2,
  "expires_at": "2026-12-01T19:18:00.858Z",
  "released_at": null,
  "created_at": "2026-12-01T19:08:00.858Z",
  "is_simulated": true
}
```

- A hold lasts **10 minutes**. While it is `active` its price and capacity are
  guaranteed, even if the quote's own 15 minutes run out first.
- `status` is `active`, `expired`, `released` or `converted` (turned into a booking).
- An expired hold releases its capacity automatically and cannot be booked
  (`410 hold_expired`).
- A quote can have one active hold (`409 hold_already_exists`).

#### `GET /holds/{hold_id}`

Returns the hold.

#### `DELETE /holds/{hold_id}`

Releases the hold and returns its capacity immediately. Returns the hold with
`status: "released"`. Safe to repeat. A converted hold cannot be released
(`409 hold_already_converted`).

### Bookings

#### `POST /bookings`

Creates a reservation from a hold or directly from a quote. Requires an
`Idempotency-Key` header.

| Field | Required | Description |
| --- | --- | --- |
| `hold_id` **or** `quote_id` | exactly one | The hold to convert, or the quote to book directly. |
| `partner_reference` | yes | **Your** booking reference. Unique per partner. 1–120 characters: letters, digits and `_ - . : /`. |
| `lead_traveler.first_name`, `.last_name`, `.email` | yes | The person responsible for the booking. |
| `lead_traveler.phone` | no | International format recommended. |
| `lead_traveler.country` | no | ISO 3166-1 alpha-2. |
| `lead_traveler.language` | no | ISO 639-1. |
| `participant_details[]` | no | `first_name`, `last_name`, optional `age` for each participant. No more entries than the quote's `participants`. |
| `notes` | no | Up to 1000 characters. |

```bash
curl -X POST "$BASE/bookings" -H "$AUTH" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: booking-2026-000123' \
  -d '{
        "hold_id": "hld_d2ck5ezw9mqecp9f5xmvz3",
        "partner_reference": "ACME-2026-000123",
        "lead_traveler": {
          "first_name": "Jordan", "last_name": "Rivera",
          "email": "jordan.rivera@example.com", "phone": "+1 305 555 0142", "country": "US"
        },
        "participant_details": [
          { "first_name": "Jordan", "last_name": "Rivera", "age": 34 },
          { "first_name": "Sam", "last_name": "Rivera", "age": 31 }
        ],
        "notes": "Celebrating an anniversary."
      }'
```

Response `201`:

```json
{
  "id": "bkg_q6ryyga649p5k4gg5v7uaa",
  "partner_reference": "ACME-2026-000123",
  "confirmation_code": "SBX-KH9ZS9NM",
  "status": "confirmed",
  "booking_type": "instant",
  "activity": { "id": "sbxact_sunset_sailing", "title": "Sunset Sailing Experience", "timezone": "America/New_York" },
  "start_at": "2026-12-03T22:00:00.000Z",
  "end_at": "2026-12-04T00:00:00.000Z",
  "participants": 2,
  "lead_traveler": { "first_name": "Jordan", "last_name": "Rivera", "email": "jordan.rivera@example.com", "phone": "+1 305 555 0142", "country": "US" },
  "participant_details": [
    { "first_name": "Jordan", "last_name": "Rivera", "age": 34 },
    { "first_name": "Sam", "last_name": "Rivera", "age": 31 }
  ],
  "notes": "Celebrating an anniversary.",
  "price": { "currency": "USD", "total_minor": 20330 },
  "payment": { "model": "simulated", "status": "simulated_paid" },
  "cancellation_policy": {
    "type": "flexible",
    "description": "Full refund if cancelled at least 24 hours before the start time. No refund after that."
  },
  "cancellation": null,
  "request_expires_at": null,
  "voucher_available": true,
  "history": [ { "at": "2026-12-01T19:08:00.864Z", "status": "confirmed", "note": "Instantly confirmed (simulated)." } ],
  "quote_id": "quo_b2t862f8hgx9xqdkuu3tgy",
  "hold_id": "hld_d2ck5ezw9mqecp9f5xmvz3",
  "is_simulated": true,
  "created_at": "2026-12-01T19:08:00.863Z",
  "updated_at": "2026-12-01T19:08:00.863Z"
}
```

The order of keys inside JSON objects is not significant.

| Error | Status | When |
| --- | --- | --- |
| `idempotency_key_required` | 400 | The header is missing. |
| `quote_not_found` / `hold_not_found` | 404 | Unknown identifier, or one that belongs to another partner. |
| `quote_expired` / `hold_expired` | 410 | Request a new quote. |
| `quote_already_used` | 409 | The quote was already booked. |
| `hold_not_active` | 409 | The hold was released or already converted. |
| `duplicate_partner_reference` | 409 | You already have a booking with this reference. `error.details.booking_id` identifies it. |
| `insufficient_capacity` | 409 | Booking from a quote without a hold, and the capacity has gone. |
| `slot_in_past` | 409 | The start time has passed. |

#### `GET /bookings`

| Query parameter | Description |
| --- | --- |
| `page`, `limit` | Pagination. |
| `status` | `pending`, `confirmed`, `declined`, `expired` or `cancelled`. |
| `partner_reference` | Exact match on your reference. |
| `activity_id` | Bookings for one activity. |
| `start_from`, `start_to` | ISO 8601 bounds on the activity start time. |
| `created_from`, `created_to` | ISO 8601 bounds on the creation time. |

Returns bookings newest first, with the standard pagination object.

#### `GET /bookings/{booking_id}`

Returns one booking. A booking that belongs to another partner is a `404`.

### Vouchers

#### `GET /bookings/{booking_id}/voucher`

Returns the confirmation document for a **confirmed** booking. For any other
status it returns `409 voucher_unavailable`.

| Query parameter | Description |
| --- | --- |
| `format` | `json` (default) or `html` (a printable page). |

```json
{
  "voucher_number": "SBX-KH9ZS9NM",
  "booking_id": "bkg_q6ryyga649p5k4gg5v7uaa",
  "partner_reference": "ACME-2026-000123",
  "status": "valid",
  "activity": { "id": "sbxact_sunset_sailing", "title": "Sunset Sailing Experience", "duration_minutes": 120 },
  "provider": { "name": "Bay Breeze Sailing Co. (Sandbox Demo)" },
  "meeting_point": {
    "area": "Coconut Grove",
    "address": "Dinner Key area, 3400 Pan American Dr, Miami, FL 33133",
    "latitude": 25.7281,
    "longitude": -80.2364
  },
  "start_at": "2026-12-03T22:00:00.000Z",
  "local_date": "2026-12-03",
  "local_start_time": "17:00",
  "timezone": "America/New_York",
  "participants": 2,
  "lead_traveler": { "first_name": "Jordan", "last_name": "Rivera" },
  "requirements": ["Bring a light jacket"],
  "cancellation_policy": {
    "type": "flexible",
    "description": "Full refund if cancelled at least 24 hours before the start time. No refund after that."
  },
  "instructions": "Present this voucher number at the meeting point 15 minutes before the start time.",
  "notice": "SANDBOX VOUCHER - simulated, not valid for a real activity.",
  "is_simulated": true,
  "issued_at": "2026-12-01T19:08:00.867Z"
}
```

Show your customer `local_date`, `local_start_time` and `timezone`, not the UTC
`start_at`.

### Cancellations

#### `POST /bookings/{booking_id}/cancel`

Cancels a `pending` or `confirmed` booking. Requires an `Idempotency-Key` header.

| Field | Required | Description |
| --- | --- | --- |
| `reason` | no | Up to 500 characters. |

Returns the booking with `status: "cancelled"` and a `cancellation` object:

```json
{
  "cancelled_at": "2026-12-01T19:08:00.868Z",
  "reason": "Customer changed plans",
  "refund_status": "full",
  "refunded_minor": 20330
}
```

`refund_status` is `full`, `partial` or `none`. The refund follows the
cancellation policy that was attached to the quote, measured from the moment of
cancellation to the activity start time:

| Policy | Refund |
| --- | --- |
| `flexible` | 100% if cancelled at least 24 hours before the start. Otherwise none. |
| `moderate` | 100% at least 7 days before, 50% at least 48 hours before, otherwise none. |
| `strict` | 50% at least 7 days before. Otherwise none. |
| `non_refundable` | None. |

Cancelling a `pending` booking never involves a refund, because nothing was
charged. Cancelling returns the capacity to availability.

| Error | Status | When |
| --- | --- | --- |
| `booking_already_cancelled` | 409 | It is already cancelled. |
| `booking_not_cancellable` | 409 | It is `declined` or `expired`. |

In the sandbox every refund is simulated.

### Webhooks

Webhooks push booking and inventory changes to your server, so you do not need
to poll. See [Webhook signatures](#webhook-signatures) for verification.

#### `POST /webhooks`

| Field | Required | Description |
| --- | --- | --- |
| `url` | yes | Your HTTPS endpoint. |
| `events` | no | Event types to receive. Default `["*"]` (all). |
| `description` | no | Up to 255 characters. |

Response `201`. **The `secret` is returned only in this response.** Store it
securely: it cannot be retrieved later.

```json
{
  "id": "whk_k3v9q2m7x4t8b6n1c5z0aa",
  "url": "https://partner.example.com/webhooks/sharesensation",
  "description": null,
  "events": ["*"],
  "status": "active",
  "secret_hint": "…a1B2",
  "consecutive_failures": 0,
  "created_at": "2026-12-01T19:08:00.000Z",
  "updated_at": "2026-12-01T19:08:00.000Z",
  "secret": "whsec_EXAMPLE_ONLY_SHOWN_ONCE"
}
```

URL rules (enforced when you register and again before every delivery):

- `https` only, on port 443 or 8443.
- A public DNS hostname. IP addresses, `localhost` and internal names are refused.
- The hostname must not resolve to a private, loopback, link-local or otherwise
  reserved address.
- No credentials in the URL.
- Redirects are **not** followed. A `3xx` response counts as a failed delivery.

Violations return `400` with `invalid_webhook_url`, `webhook_url_unresolvable`
or `webhook_url_forbidden`. Up to 10 endpoints per environment.

#### `GET /webhooks`

Lists your endpoints (without secrets).

#### `PATCH /webhooks/{webhook_id}`

Update `url`, `events`, `description` or `status` (`active` / `disabled`).

#### `DELETE /webhooks/{webhook_id}`

Removes the endpoint. Returns `204`.

#### `GET /webhooks/{webhook_id}/deliveries`

Paginated delivery history: `status` (`pending`, `delivered`, `failed`),
`attempt_count`, `response_status`, `error`, `duration_ms`, `next_attempt_at`,
`delivered_at`.

#### `POST /webhooks/{webhook_id}/test`

Queues a `webhook.test` event to that endpoint. Returns `202`.

#### `GET /events`

A paginated log of every event generated for your account, newest first,
whether or not you have a webhook endpoint. Useful for reconciliation and for
recovering from missed deliveries.

#### Event types

| Type | Sent when |
| --- | --- |
| `booking.created` | A booking is created (any status). |
| `booking.confirmed` | A booking becomes confirmed, instantly or after provider acceptance. |
| `booking.declined` | The provider declines an on-request booking. |
| `booking.expired` | An on-request booking is not answered in time. |
| `booking.cancelled` | A booking is cancelled. |
| `booking.refunded` | A cancellation produced a refund. |
| `hold.created` | A hold is placed. |
| `hold.released` | A hold is released explicitly. |
| `activity.updated` | An activity you can distribute has changed. |
| `webhook.test` | You called the test endpoint. |

An expired hold does not produce an event: use the hold's `expires_at`.

#### Event payload

```json
{
  "id": "evt_mq8ujw4srakb89pnvqjmth",
  "type": "booking.cancelled",
  "api_version": "v1",
  "environment": "sandbox",
  "created_at": "2026-12-01T19:08:00.868Z",
  "data": { "booking": { "id": "bkg_q6ryyga649p5k4gg5v7uaa", "status": "cancelled", "…": "the full booking object" } }
}
```

`data` contains `booking`, `hold` or `activity` depending on the event type.

#### Delivery

- Method `POST`, `Content-Type: application/json`, 8 second timeout.
- Respond with any `2xx` status as soon as you have stored the event. Do your
  processing asynchronously.
- A non-`2xx` response, a redirect, a timeout or a connection error is retried
  with increasing delays (30 seconds, 2 minutes, 10 minutes, 30 minutes, 2 hours),
  up to 6 attempts in total. After that the delivery is marked `failed`.
- Retries re-send the **same event `id`**. Deliveries can arrive more than once
  and out of order: de-duplicate on the event `id` and use `created_at` for ordering.

### Financial reports

In the sandbox, reports are **simulated** from your sandbox bookings. In
production they are disabled (see [Production access](#production-access)).

#### `GET /reports/transactions`

| Query parameter | Description |
| --- | --- |
| `page`, `limit` | Pagination. |
| `type` | `charge` or `refund`. |
| `from`, `to` | `YYYY-MM-DD` (UTC), inclusive. |

```json
{
  "data": [
    {
      "id": "txn_cdnwbxsg7zq3fursrujgcq",
      "type": "refund",
      "booking_id": "bkg_q6ryyga649p5k4gg5v7uaa",
      "partner_reference": "ACME-2026-000123",
      "confirmation_code": "SBX-KH9ZS9NM",
      "activity_id": "sbxact_sunset_sailing",
      "amount": { "amount_minor": -20330, "currency": "USD" },
      "is_simulated": true,
      "created_at": "2026-12-01T19:08:00.868Z"
    }
  ],
  "pagination": { "page": 1, "limit": 20, "total": 2, "total_pages": 1, "has_more": false }
}
```

Refund amounts are negative.

#### `GET /reports/settlements`

| Query parameter | Description |
| --- | --- |
| `model` | `commission` (default), `net_rate` or `referral_fee`. |

Returns one simulated statement per calendar month under the chosen model, so
you can build and test your reconciliation against each possible arrangement.
The rates used are **illustrative sandbox constants, not commercial terms**, and
are returned in `illustrative_terms`.

```json
{
  "model": "commission",
  "illustrative_terms": { "commission_bps": 1000, "net_rate_discount_bps": 2000, "referral_fee_minor": 500 },
  "notice": "Simulated statements using illustrative sandbox rates. Not commercial terms.",
  "data": [
    {
      "id": "stl_sandbox_202612_commission",
      "period": "2026-12",
      "model": "commission",
      "status": "simulated",
      "booking_count": 1,
      "gross": { "amount_minor": 20330, "currency": "USD" },
      "refunds": { "amount_minor": 0, "currency": "USD" },
      "net": { "amount_minor": 20330, "currency": "USD" },
      "settlement_amount": { "amount_minor": 2033, "currency": "USD" },
      "direction": "sharesensation_pays_partner",
      "is_simulated": true
    }
  ]
}
```

## Booking lifecycle

```
                    ┌───────────── instant activity ─────────────┐
                    │                                            ▼
 POST /bookings ────┤                                       confirmed ──── cancel ───▶ cancelled
                    │                                            ▲                        ▲
                    └── on-request ──▶ pending ── accepted ──────┘                        │
                                          │                                               │
                                          ├── declined ──▶ declined                       │
                                          ├── no answer ─▶ expired                        │
                                          └── cancel ─────────────────────────────────────┘
```

| Status | Meaning | Voucher | Can be cancelled |
| --- | --- | --- | --- |
| `pending` | On-request booking waiting for the provider. Capacity is reserved. Nothing has been charged. | no | yes |
| `confirmed` | The reservation is confirmed. | yes | yes |
| `declined` | The provider declined the request. Capacity released. | no | no |
| `expired` | The provider did not answer before `request_expires_at`. Capacity released. | no | no |
| `cancelled` | Cancelled by you. | no | – |

- **Instant bookings** are `confirmed` in the response to `POST /bookings`.
- **On-request bookings** start as `pending`. The provider has up to 24 hours
  (never later than the activity start) to answer, shown in `request_expires_at`.
  Follow the outcome with the `booking.confirmed`, `booking.declined` and
  `booking.expired` webhooks, or by reading the booking.
- Tell your customer clearly when a booking is on request. Do not present a
  `pending` booking as confirmed.
- Every status change is appended to the booking's `history`.

## Idempotency

Network failures happen. Idempotency keys let you retry a request safely without
creating a duplicate.

Send a unique `Idempotency-Key` header (8–128 characters: letters, digits and
`_ - : .`) with each new operation. A UUID works well.

| Endpoint | `Idempotency-Key` |
| --- | --- |
| `POST /holds` | **Required** |
| `POST /bookings` | **Required** |
| `POST /bookings/{booking_id}/cancel` | **Required** |
| `POST /quotes`, `POST /webhooks` | Optional |

Behaviour:

- **Same key, same request** → the original response is returned again, with the
  header `Idempotent-Replayed: true`. Nothing is executed twice.
- **Same key, different request body** → `422 idempotency_key_reused`.
- **Same key while the first request is still running** → `409 idempotency_in_progress`.
  Retry after a moment.
- Keys are scoped to your account and environment and are kept for 24 hours.
- A response with a `5xx` status is not stored, so the same key can be retried.
- The stored response is replayed as-is, including `4xx` errors. If a booking
  failed with `409 insufficient_capacity`, use a **new** key for a new attempt.

Recommended retry strategy: on a timeout or a `5xx`, retry the same request with
the **same** key, with exponential back-off.

In addition to idempotency keys, `partner_reference` is unique per partner, so a
second booking with the same reference is refused even with a different key.

## Webhook signatures

Every delivery carries these headers:

| Header | Content |
| --- | --- |
| `ShareSensation-Signature` | `t=<unix timestamp>,v1=<hex signature>` |
| `ShareSensation-Event-Id` | The event `id` (`evt_…`). Stable across retries. |
| `ShareSensation-Event-Type` | The event type. |
| `ShareSensation-Delivery-Id` | Identifier of this delivery. |

The signature is `HMAC-SHA256(secret, "<t>.<raw request body>")`, hex encoded,
where `secret` is the endpoint's signing secret.

To verify a delivery:

1. Read the **raw** request body, before any JSON parsing.
2. Parse `t` and `v1` from the `ShareSensation-Signature` header.
3. Reject the request if `t` is more than **5 minutes** from your current time.
   This prevents a captured request from being replayed later.
4. Compute the HMAC over `t + "." + rawBody` and compare it with `v1` using a
   constant-time comparison.
5. De-duplicate on `ShareSensation-Event-Id`, so a retried or replayed event is
   processed only once.

Node.js:

```js
const crypto = require('crypto');

function verifyShareSensationWebhook(rawBody, signatureHeader, secret, toleranceSeconds = 300) {
  const parts = Object.fromEntries(
    String(signatureHeader || '').split(',').map((p) => p.trim().split('='))
  );
  const timestamp = Number(parts.t);
  if (!Number.isInteger(timestamp) || !parts.v1) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - timestamp) > toleranceSeconds) return false;

  const expected = crypto.createHmac('sha256', secret).update(`${timestamp}.${rawBody}`).digest('hex');
  const a = Buffer.from(expected);
  const b = Buffer.from(parts.v1);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}

// Express: keep the raw body for this route.
app.post('/webhooks/sharesensation', express.raw({ type: 'application/json' }), (req, res) => {
  const raw = req.body.toString('utf8');
  if (!verifyShareSensationWebhook(raw, req.get('ShareSensation-Signature'), process.env.SHARESENSATION_WEBHOOK_SECRET)) {
    return res.status(400).end();
  }
  const event = JSON.parse(raw);
  // Store event.id, skip if already processed, then handle asynchronously.
  res.status(204).end();
});
```

Python:

```python
import hashlib, hmac, time

def verify_sharesensation_webhook(raw_body: bytes, signature_header: str, secret: str, tolerance: int = 300) -> bool:
    try:
        parts = dict(p.strip().split("=", 1) for p in signature_header.split(","))
        timestamp = int(parts["t"])
        signature = parts["v1"]
    except (KeyError, ValueError, AttributeError):
        return False
    if abs(int(time.time()) - timestamp) > tolerance:
        return False
    expected = hmac.new(secret.encode(), f"{timestamp}.".encode() + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)
```

PHP:

```php
function verifyShareSensationWebhook(string $rawBody, string $header, string $secret, int $tolerance = 300): bool {
    $parts = [];
    foreach (explode(',', $header) as $pair) {
        [$k, $v] = array_pad(explode('=', trim($pair), 2), 2, null);
        $parts[$k] = $v;
    }
    if (!isset($parts['t'], $parts['v1']) || !ctype_digit($parts['t'])) return false;
    if (abs(time() - (int) $parts['t']) > $tolerance) return false;
    $expected = hash_hmac('sha256', $parts['t'] . '.' . $rawBody, $secret);
    return hash_equals($expected, $parts['v1']);
}
```

## Errors

Every error outside the token endpoint has the same shape:

```json
{
  "error": {
    "code": "booking_not_found",
    "message": "Booking not found.",
    "request_id": "req_52d81f97fa0238a63fdab748"
  }
}
```

- `code` is a **stable, machine-readable** identifier. Branch on `code`, never on `message`.
- `message` is for developers and may change.
- `details` is present on some errors:

```json
{
  "error": {
    "code": "validation_error",
    "message": "The request is invalid.",
    "request_id": "req_0741b29cb7729c587ae3cc52",
    "details": {
      "fields": [
        { "path": "start_at", "message": "\"start_at\" is required" },
        { "path": "participants", "message": "\"participants\" is required" }
      ]
    }
  }
}
```

### HTTP status codes

| Status | Meaning |
| --- | --- |
| 200 / 201 / 202 / 204 | Success. |
| 400 | Malformed or invalid request. |
| 401 | Missing, invalid, expired or revoked token. |
| 403 | Authenticated, but not allowed. |
| 404 | Not found, or not visible to you. |
| 409 | Conflict with the current state. |
| 410 | The quote or hold has expired. |
| 413 | Request body too large. |
| 415 | Body is not `application/json`. |
| 422 | Well-formed but not acceptable (invalid slot, re-used idempotency key). |
| 429 | Rate or concurrency limit exceeded. |
| 500 | Unexpected error. Safe to retry with the same idempotency key. |
| 501 | Not available in this environment. |
| 503 | Environment disabled, or temporarily at capacity. |

### Error codes

| Code | Status | Meaning |
| --- | --- | --- |
| `missing_token` | 401 | No `Authorization: Bearer` header. |
| `invalid_token` | 401 | Unknown or malformed token. |
| `token_expired` | 401 | Request a new token. |
| `token_revoked` | 401 | The token or its credentials were revoked. |
| `wrong_environment` | 401 | A sandbox token on production, or the reverse. |
| `insufficient_scope` | 403 | The token lacks the required scope. |
| `partner_suspended` | 403 | The partner account is suspended. |
| `sandbox_access_disabled` / `production_access_disabled` / `external_access_disabled` | 403 | Access to this environment is not enabled for the account. |
| `ip_not_allowed` | 403 | The request came from outside the IP allowlist. |
| `https_required` | 403 | The request was made over plain HTTP. |
| `production_bookings_disabled` | 403 | Reservations are not enabled in production. |
| `financial_operations_disabled` | 403 | Financial reporting is not enabled in production. |
| `validation_error` | 400 | See `details.fields`. Unknown fields are rejected. |
| `invalid_json` | 400 | The body is not valid JSON. |
| `idempotency_key_required` / `invalid_idempotency_key` | 400 | Missing or malformed `Idempotency-Key`. |
| `date_range_too_large` | 400 | Availability range over 31 days. |
| `invalid_webhook_url` / `webhook_url_unresolvable` / `webhook_url_forbidden` / `invalid_event_type` | 400 | Webhook registration refused. |
| `not_found` | 404 | Unknown endpoint. |
| `activity_not_found` / `quote_not_found` / `hold_not_found` / `booking_not_found` / `webhook_not_found` | 404 | Unknown, or not yours. |
| `insufficient_capacity` | 409 | Not enough capacity for this start time. |
| `quote_already_used` | 409 | The quote was already booked. |
| `hold_already_exists` / `hold_not_active` / `hold_already_converted` | 409 | Hold state conflict. |
| `duplicate_partner_reference` | 409 | `partner_reference` already used. |
| `slot_in_past` | 409 / 422 | The start time has passed. |
| `booking_already_cancelled` / `booking_not_cancellable` / `booking_not_pending` | 409 | Booking state conflict. |
| `voucher_unavailable` | 409 | The booking is not confirmed. |
| `idempotency_in_progress` | 409 | The first request with this key is still running. |
| `webhook_limit_reached` / `webhook_disabled` | 409 | Webhook state conflict. |
| `conflict` | 409 | Generic conflict. |
| `quote_expired` / `hold_expired` | 410 | Request a new quote. |
| `payload_too_large` | 413 | Body over 100 KB. |
| `unsupported_media_type` | 415 | Use `Content-Type: application/json`. |
| `invalid_slot` / `slot_out_of_window` / `invalid_participant_count` | 422 | The quote request is not bookable. |
| `idempotency_key_reused` | 422 | The key was used with a different request. |
| `rate_limit_exceeded` / `concurrency_limit_exceeded` | 429 | Slow down. See `Retry-After`. |
| `internal_error` | 500 | Unexpected error. |
| `not_available_in_production` | 501 | Sandbox-only capability. |
| `partner_api_disabled` / `sandbox_disabled` / `production_disabled` | 503 | The environment is switched off. |
| `server_busy` | 503 | Temporarily at capacity. Retry after `Retry-After` seconds. |
| `webhooks_not_configured` | 503 | Webhooks are unavailable on this deployment. |

## Rate limits

| Limit | Default | Scope |
| --- | --- | --- |
| Requests per minute | 120 | Per partner, per environment. Your value is in `/capabilities`. |
| Concurrent requests | 10 | Per partner, per environment. |
| Token requests | 30 per minute | Per IP address. |
| Requests per IP | 300 per minute | Per IP address. |

Authenticated responses include:

```
RateLimit-Limit: 120
RateLimit-Remaining: 117
RateLimit-Reset: 42
```

`RateLimit-Reset` is the number of seconds until the window resets. When a limit
is exceeded the API returns `429` with a `Retry-After` header (seconds). Back off
and retry after that delay. Limits can be raised for production partners on request.

## Sandbox guide and test scenarios

The sandbox contains **20 synthetic activities in Miami, Florida** from five
fictional providers: jet skiing, parasailing, wakeboarding, e-foil, kitesurfing,
surfing, scuba diving, snorkeling, paddleboarding, kayaking, sailing, a private
speedboat charter, deep-sea fishing, tennis, padel, pickleball, beach volleyball,
guided cycling and indoor skydiving.

Everything is clearly synthetic: provider names end in "(Sandbox Demo)",
activities carry `"is_synthetic": true`, and bookings, quotes, holds, vouchers
and transactions carry `"is_simulated": true`. No real business is represented.

Your sandbox state (quotes, holds, bookings, simulated transactions, events) is
private to your account. Other partners cannot see it or consume your capacity.

### Deterministic scenarios

| Scenario | How to trigger it |
| --- | --- |
| Instant confirmation | Book `sbxact_jet_ski_adventure`, `sbxact_sunset_sailing`, `sbxact_snorkeling` or any activity with `booking_type: "instant"`. |
| On-request booking | Book `sbxact_kitesurfing_lesson`, `sbxact_efoil_lesson`, `sbxact_discover_scuba`, `sbxact_private_speedboat` or `sbxact_deep_sea_fishing`. The booking starts as `pending`. |
| Provider accepts / declines / lets it expire | `POST /test/bookings/{booking_id}/host-decision` with `{"decision": "accept"}`, `"decline"` or `"expire"`. |
| Sold out | `sbxact_padel_session` is sold out on every date. |
| Selling out a slot yourself | `sbxact_kitesurfing_lesson` has capacity 2 per start time. `sbxact_deep_sea_fishing` has one boat per start time. |
| Paused activity | `sbxact_night_kayak_glow` is paused: it is absent from lists and returns `404`. |
| Per-session pricing | `sbxact_private_speedboat` and `sbxact_deep_sea_fishing`: the price does not multiply by participants. |
| Expiring quote | `POST /quotes` with `"sandbox": {"expires_in_seconds": 5}`. |
| Expiring hold | `POST /holds` with `"sandbox": {"expires_in_seconds": 5}`. |
| Full refund | Cancel a `flexible` activity more than 24 hours before the start. |
| Partial refund | Cancel a `moderate` activity between 48 hours and 7 days before the start. |
| No refund | Cancel `sbxact_indoor_skydiving` (`non_refundable`). |
| Idempotent replay | Repeat `POST /bookings` with the same `Idempotency-Key` and body. |
| Idempotency conflict | Repeat it with the same key and a different body. |
| Inventory change event | `POST /test/events/activity-updated` with `{"activity_id": "sbxact_snorkeling"}`. |
| Webhook delivery | Register an endpoint, then `POST /webhooks/{webhook_id}/test`. |
| Settlement models | `GET /reports/settlements?model=commission`, `net_rate` or `referral_fee`. |

### Sandbox-only endpoints

These exist only under the sandbox base URL.

| Endpoint | Body | Effect |
| --- | --- | --- |
| `POST /test/reset` | `{}` | Deletes **your** sandbox quotes, holds, bookings, transactions, events and idempotency keys. The catalog and your webhook endpoints are kept. Use it to start every test run from a known state. |
| `POST /test/bookings/{booking_id}/host-decision` | `{"decision": "accept" \| "decline" \| "expire"}` | Simulates the provider's answer to a `pending` booking. |
| `POST /test/events/activity-updated` | `{"activity_id": "…"}` | Emits an `activity.updated` event. |

### Sandbox differences from production

- Prices, taxes, payments and refunds are simulated.
- Availability is generated from each activity's weekly schedule and reduced only
  by your own sandbox holds and bookings.
- Sandbox identifiers and data never exist in production, and the reverse.

## Production access

**What is available in production today**

- Authentication, `/health` and `/capabilities`.
- Discovery (`/categories`, `/destinations`, `/activities`, `/activities/{id}`)
  of the real inventory that has been explicitly approved for you. Marketplace
  listings are not distributed to partners by default.
- Webhook endpoint management and the event log.

**What is not enabled in production**

- Live availability (`501 not_available_in_production`).
- Quotes, holds, bookings and cancellations (`403 production_bookings_disabled`).
- Vouchers.
- Transaction and settlement reports (`403 financial_operations_disabled`).
- Payment processing, invoicing and settlement of any kind.

These capabilities are demonstrated in the sandbox and will be enabled per
partner once the commercial and payment arrangements are agreed.

**Production onboarding requirements**

1. A signed commercial agreement with ShareSensation, including the commercial
   model, payment and settlement terms, and responsibilities for taxes, refunds
   and chargebacks.
2. A completed sandbox integration covering: token handling and renewal,
   idempotent booking and cancellation, both instant and on-request bookings,
   quote and hold expiry, error handling, and webhook signature verification
   with de-duplication.
3. A technical review with the ShareSensation team.
4. Security details: your production egress IP ranges if you use IP
   allowlisting, your webhook endpoints, and a security contact.
5. Separate production credentials, issued only after the steps above.

Only activities from providers who have consented to partner distribution and
passed ShareSensation's verification (business identity, applicable licenses and
permits, and valid liability insurance) are made available to partners.

## Versioning

- The version is part of the URL: `/api/partners/v1` and `/api/partners/sandbox/v1`.
  Responses include `X-Partner-Api-Version: v1`.
- **Backward-compatible changes are made within `v1` without notice**: new
  endpoints, new optional request fields, new response fields, new event types,
  new error codes and new values in enumerations. Build your integration to
  ignore response fields and event types it does not recognise.
- **Breaking changes are released as a new version** (`v2`) with a migration
  period during which both versions are available. Partners are notified in advance.
- Changes to this document are tracked in this repository's history.

## Support

**team@sharesensations.com**

When you report a problem, include the `X-Request-Id` of the affected request,
the environment, the endpoint and the approximate time (UTC). Never send your
`client_secret`, an access token or a webhook signing secret.

---

© ShareSensation. This document describes the ShareSensation Partner API and may
be updated as the API evolves.

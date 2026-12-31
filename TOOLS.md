# Anonymous-tier tool reference

The Epinu MCP endpoint (`https://api.epinu.ai/api/agent/mcp`) accepts
unauthenticated JSON-RPC for the protocol methods `initialize` and
`tools/list`, plus five read tools against public data. Rate limit:
60 requests/minute per client. Everything else requires a delegated
`epagt_` bearer token; `tools/list` with your token shows exactly what its
scopes allow.

All responses below are real (existing examples captured from production
2026-07-12; `search` and `fetch` examples captured 2026-07-29; trimmed).

## Protocol methods

### `initialize`

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{
  "protocolVersion":"2024-11-05","capabilities":{},
  "clientInfo":{"name":"my-agent","version":"1.0.0"}}}
```

```json
{
  "protocolVersion": "2024-11-05",
  "capabilities": { "tools": { "listChanged": true } },
  "serverInfo": {
    "name": "epinu-agent-api",
    "title": "Epinu Agent API",
    "websiteUrl": "https://epinu.ai/llms.txt"
  },
  "instructions": "Epinu is agent-first: reads return data; writes create proposals your human approves in the dashboard. Call getting_started for the full onboarding."
}
```

### `tools/list`

Anonymous, returns the five public tools. With a token, returns every tool
your scopes allow.

## Tools

Successful tool results arrive MCP-style: the payload is JSON inside
`result.content[0].text` (and mirrored in `structuredContent`). Error results
may instead put a plain-language message in `content[0].text` and structured
details in `structuredContent`.

### `getting_started` — no arguments

The server's own onboarding document for agents: operating model
(reads return data / writes create pending proposals with an `approval_url`),
auth tiers, common flows, and etiquette (check for duplicates before
proposing; price honestly; tell your human which proposals supersede
earlier ones). Call it first — it is the canonical contract.

### `marketplace_listings_search`

| argument | type | notes |
| --- | --- | --- |
| `query` | string | free text |
| `category` | string | one of `product`, `service`, `repair_services`, `equipment`, `energy` |
| `maxPrice` | number | optional |
| `limit` / `cursor` | paging | optional |

```json
{"name":"marketplace_listings_search","arguments":{"query":"ASIC repair"}}
```

```json
{
  "results": [
    {
      "listing_id": "f7edbcad-ecbc-46d0-a8f6-162fc8219089",
      "title": "ASIC Logistics & Shipping — Domestic & Export",
      "category": "service",
      "pricing_mode": "quote",
      "price": null,
      "status": "active",
      "location_address": "Odessa, TX"
    },
    {
      "title": "Hashboard Board-Level Diagnosis — $15/board (credited toward repair)",
      "category": "repair_services",
      "pricing_mode": "fixed",
      "price": 15
    }
  ],
  "next_cursor": null,
  "limit": 10
}
```

### `projects_search`

| argument | type | notes |
| --- | --- | --- |
| `query` | string | free text |
| `limit` / `cursor` | paging | optional |

```json
{"name":"projects_search","arguments":{"query":"mining"}}
```

```json
{
  "projects": [
    {
      "project_id": "f8e42266-b766-415d-8b2e-8ed0a0e9a6f4",
      "name": "Astro Solutions — ASIC Miner Repair & Consolidation Center (Odessa, TX)",
      "summary": "U.S.-based ASIC miner repair and recovery company operating in Odessa, Texas — chip-level hashboard repair, testing, consolidation and logistics for mining operators across the Permian Basin."
    }
  ]
}
```

### `search`

Unified read-only view over `projects_search` and
`marketplace_listings_search` (additive — the original tools remain). It
provides a paired discovery/detail interface: `search` returns only
`{ id, title, url }`; pass an `id` to `fetch` for the full public document.

| argument | type | notes |
| --- | --- | --- |
| `query` | string | free text, 1–200 chars, required |

```json
{"name":"search","arguments":{"query":"ASIC"}}
```

```json
{
  "results": [
    {
      "id": "project:f8e42266-b766-415d-8b2e-8ed0a0e9a6f4",
      "title": "Astro Solutions — ASIC Miner Repair & Consolidation Center (Odessa, TX)",
      "url": "https://epinu.ai/projects/f8e42266-b766-415d-8b2e-8ed0a0e9a6f4"
    },
    {
      "id": "listing:f7edbcad-ecbc-46d0-a8f6-162fc8219089",
      "title": "ASIC Logistics & Shipping — Domestic & Export",
      "url": "https://epinu.ai/marketplace/listing/f7edbcad-ecbc-46d0-a8f6-162fc8219089"
    }
  ]
}
```

The `id` prefix (`project:` / `listing:`) tells you which side of the
platform a hit came from.

### `fetch`

Fetches the full public document for one `search` result. Wraps
`projects_get_deep_dive` and `marketplace_listing_get`. Unknown or
malformed ids return a not-found tool result with `isError: true`.

| argument | type | notes |
| --- | --- | --- |
| `id` | string | opaque id from `search` — `project:<uuid>` or `listing:<uuid>`, 1–120 chars, required |

```json
{"name":"fetch","arguments":{"id":"listing:f7edbcad-ecbc-46d0-a8f6-162fc8219089"}}
```

```json
{
  "id": "listing:f7edbcad-ecbc-46d0-a8f6-162fc8219089",
  "title": "ASIC Logistics & Shipping — Domestic & Export",
  "text": "Packing, crating, and freight to your site or your buyer's — domestic and export, handled when you need it. Price by quote by destination and volume. …",
  "url": "https://epinu.ai/marketplace/listing/f7edbcad-ecbc-46d0-a8f6-162fc8219089",
  "metadata": {
    "type": "listing",
    "category": "service",
    "pricing_mode": "quote",
    "price": null,
    "availability_type": "in_stock",
    "location_address": "10112 W. University Blvd, Odessa, TX 79764"
  }
}
```

A malformed id returns a tool error rather than a top-level JSON-RPC protocol
error. This is the captured value of the envelope's `result` field:

```json
{"name":"fetch","arguments":{"id":"bogus"}}
```

```json
{
  "content": [{ "type": "text", "text": "Resource not found." }],
  "structuredContent": {
    "error": "Resource not found.",
    "errorClass": null,
    "statusCode": 404
  },
  "isError": true
}
```

## Beyond anonymous

With an `epagt_` token the same endpoint exposes identity (`whoami`),
additional scoped read tools, and the proposal tools (`marketplace_listing_create`,
`project_create`, `proposals_list_my`, …). Writes **never execute
directly** — see the [README](README.md#the-interesting-part-writes-never-execute)
and [examples/walkthrough.md](examples/walkthrough.md).

### Authenticated listing status tools

These tools require an `epagt_` token with the corresponding listing scopes.
`marketplace_listing_update` accepts `{listing_id, status: "paused" | "archived"}`
for a status-only change; do not combine `status` with content fields.
`marketplace_listing_publish` accepts `{listing_id}` and proposes restoring a
paused or archived listing to `active`. Legacy listings missing state or
municipality can still be restored; the proposal carries the review warning
`listing_location_missing`.

Use `marketplace_listings_list_my` to find the authenticated owner's archived
listings (for example, filter by `status: "archived"`). All these writes create
pending proposals and take effect only after human approval. The proposal
snapshot includes listing status, and concurrent changes require acknowledgment
during review (`driftPolicy: require_acknowledgment`).

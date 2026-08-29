---
name: r3ckon
description: Integrate R3CKON (r3ckon.com) AI-footprint usage reporting into a codebase. Use when wiring an application, gateway, or provider account into the R3CKON ledger, or when writing sustainability copy for a product that uses R3CKON.
---

# R3CKON integration

R3CKON estimates the usage-phase environmental footprint (water, carbon,
energy) of AI usage from token metadata only, always with stated
uncertainty ranges, and retires third-party environmental certificates
against the conservative end (P90) of the estimate. You are wiring the
metadata feed, never content.

Read https://r3ckon.com/llms-full.txt before writing code. Per-page
markdown lives at https://r3ckon.com/md/{slug} (slugs: overview,
quickstart, connecting-usage, metering-api, console, certificates,
claims, billing, security, agents).

## Steps that belong to the human

Stop and ask the user to do these; do not attempt them:

1. Create the account at https://r3ckon.com/login (email magic link).
2. Copy an API key from the console. Prefer an ingest key
   (`aiok_ingest_…`, push-only) for production code; the admin key
   (`aiok_admin_…`) is for verification reads.
3. Set the key in the deployment environment as `R3CKON_KEY`.

Treat the key as opaque. Never print, log, or commit it, and never put
it in client-side code.

## Choose the ingestion path

- Codebase calls a provider SDK directly (OpenAI, Anthropic, or an
  OpenAI-compatible gateway such as OpenRouter): use `@r3ckon/sdk`
  (npm). One install, one wrap of the existing client. Most accurate:
  exact cache and reasoning token counts.
- Stack already emits OpenTelemetry GenAI metrics: point an OTLP
  exporter at `https://r3ckon.com/api/v1/otlp/v1/metrics`. No code
  changes.
- Usage lives in a provider account rather than this codebase, or
  history matters: schedule https://r3ckon.com/sync/anthropic.mjs or
  https://r3ckon.com/sync/openai.mjs (no dependencies, Node 18+,
  `--dry-run` supported). The provider key never leaves the user's
  machine.
- Google Cloud (Vertex): managed connection via a service account
  scoped to `roles/monitoring.viewer`, set up in the console by the
  user.
- Custom pipeline or internal gateway: POST daily aggregates to
  `POST /api/v1/ingest/authoritative` per
  https://r3ckon.com/md/metering-api.

Paths combine; each source appears separately in the ledger. State the
chosen path and why before implementing.

## Non-negotiable implementation rules

- Reporting must never block or break the application's AI calls. Fire
  and forget: a failed report is dropped, never retried in the request
  path, never thrown.
- Send token metadata only: model, token counts, region, timestamp.
  Never prompts, completions, or user identifiers.
- `inputTokens` is the full input stream; `cachedInputTokens` and
  `reasoningTokens` are subsets. Omit a field the provider does not
  report; omitted means unreported, not zero.
- Report the model id verbatim and the region truthfully.

## Verify before declaring done

1. Dry-run first where available; inspect the exact payload.
2. Send one real event, then confirm it landed: the user checks the
   console at r3ckon.com, or runs
   `curl -H "Authorization: Bearer $ADMIN_KEY" https://r3ckon.com/api/admin/overview`
   and the new source appears with its token counts.
3. Prove failure is safe: with `R3CKON_KEY` unset or the network
   blocked, the application's AI calls still succeed.

## Rules for any sustainability copy you generate

Follow https://r3ckon.com/md/claims exactly. The short form:

- Activity claims only: say what was done, never what it cancels.
- No neutrality vocabulary: no neutral-style, net-style, or zero-style
  status claims, and no completeness claims such as "100% offset".
- "Offset" is never a verb, and never describes water or renewable
  energy instruments.
- Estimates are presented as estimates, with their 90 percent range and
  methodology version.
- Retirement statements name the real instrument: project, registry
  reference, vintage, supplier.

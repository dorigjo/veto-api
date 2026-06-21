# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

VETO is a stateless EU e-invoice validation API deployed on Cloudflare Workers. It validates invoice payloads against European standard profiles (EN16931, PEPPOL-BIS-3.0, XRECHNUNG-3.0) and returns structured pass/fail decisions with machine-actionable remediation hints. There is no database, no persistent storage, and no invoice data is ever logged.

## Commands

```bash
npm run dev           # Local dev server at localhost:8787 (via wrangler)
npm test              # Run test suite (vitest)
npm run test:watch    # Watch mode
npm run typecheck     # tsc --noEmit (also serves as lint)
npm run ci            # Full CI pipeline: typecheck + test + build
npm run release:check # Pre-release gate: ci + openapi:check + compliance:check
npm run deploy        # Deploy to Cloudflare Workers
```

To run a single test file:
```bash
npx vitest run test/engine.test.ts
```

There is no separate linter — TypeScript strict mode (`strict`, `noUnusedLocals`, `noUnusedParameters`) is the enforcer.

## Architecture

### Runtime & Framework

- **Runtime:** Cloudflare Workers (edge, serverless). No Node.js APIs unless behind `nodejs_compat` compat flag.
- **Framework:** [Hono](https://hono.dev/) — lightweight router for edge runtimes.
- **Entry point:** `src/index.ts` — wires middleware chain and mounts routes.

### Request Lifecycle

```
Request
  → secureHeaders()
  → cors()
  → rateLimitMiddleware       (src/middleware/rate-limit.ts) — degrades gracefully when RATE_LIMITER binding absent
  → apiKeyMiddleware           (src/middleware/api-key.ts) — X-API-Key header or Authorization: Bearer
  → bodyLimit (1MB)
  → route handler
```

### The Three Endpoints

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/v1/health` | None | Liveness check |
| GET | `/v1/version` | None | Engine/rule-pack version + supported profiles |
| POST | `/v1/validate` | Required | Core validation |

### Validation Pipeline (`src/rules/`)

`POST /v1/validate` flow:
1. Zod parses and validates the request body (`ValidateRequest` in `src/types/index.ts`)
2. `profile-selector.ts` resolves `target_profile` → `ProfileResolution` (name, version, hash)
3. `engine.ts` runs all rules against the payload and collects violations
4. `rules.ts` contains the rule definitions — currently 7 hand-coded rules (BR-01, BR-02, BR-04, BR-07, BR-09, BR-CL-04, BR-DEC-01); these are approximations, not the full EN16931 schematron set
5. Response always includes a UUID `request_id`, a `Decision` (`VALID`/`INVALID`/`WARNING`), `errors`, `warnings`, and `deterministic_trace: true`

### Key Types (`src/types/index.ts`)

- `InvoicePayload` — partial invoice model accepted as input
- `ValidateRequest` — Zod-validated request body
- `ValidationResponse` — full response structure
- `Decision` — `'VALID' | 'INVALID' | 'WARNING'`
- `RuleViolation` — a single error/warning with `rule_id`, `message`, `remediation_hint`
- `ProfileResolution` — resolved profile metadata including hash

### Configuration

Runtime secrets/env vars (set via `wrangler secret put` in production):
- `VALID_API_KEYS` — comma-separated list of valid API keys
- `RATE_LIMITER` — optional Cloudflare Rate Limiting binding

Local dev values live in `wrangler.toml` under `[vars]`.

### Testing

Tests use Vitest in Node environment (`vitest.config.ts`). Test fixtures (valid/invalid invoice JSON) live in `src/test-fixtures/`. The test API key is `veto-test-key-123`.

Key test files to understand the system:
- `test/engine.test.ts` — core validation logic
- `test/security.test.ts` — auth and header behaviour
- `test/privacy.test.ts` — asserts invoice data never appears in logs/responses
- `test/determinism.test.ts` — same input must always produce same output

### OpenAPI & Compliance

- `openapi/openapi.yaml` — OpenAPI 3.1.0 spec; validated by `npm run openapi:check`
- `scripts/` — validation scripts for OpenAPI structure and compliance claims
- `npm run compliance:check` — verifies the compliance claims made in docs are consistent with implementation
- The `release-status.json` tracks release readiness gates

### Privacy Invariant

`src/index.ts` and the engine are written so that invoice payload fields **never** appear in logs or error responses. The `test/privacy.test.ts` suite enforces this. When adding error handling or logging, never log request body contents.

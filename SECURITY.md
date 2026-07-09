# Security Policy

## Overview

Telegram Deno v2.3.2 is built as a security-by-architecture system. Security
is not a bolt-on layer — it is enforced structurally through the three-layer
design (Engines → Runtime Services → External Tools), explicit permission
checks, and atomic, immutable state transitions.

## Security Model

### Role-Based Access Control
Every actor is resolved to one of three roles before any execution is planned:

| Role | Description |
|------|-------------|
| `OWNER` | Full control panel access, restricted `owner/` KV namespace |
| `MEMBER` | Standard authenticated user with FSM-governed permissions |
| `GUEST` | Unauthenticated / minimal-permission actor |

Permission validation happens at **Step 3** of the 13-step runtime pipeline,
before any route resolution or execution planning occurs.

### Explicit Deno Permissions
The runtime relies on Deno's secure-by-default sandboxing. Production
deployments should avoid `--allow-all` where possible and instead scope
permissions explicitly (`--allow-net`, `--allow-env`, `--allow-read`, etc.)
to the minimum required surface.

### Idempotency Protection
All mutating operations are checked against the `idempotency/` KV namespace
before execution, preventing duplicate processing of retried webhook
deliveries or replayed events.

### Concurrency Locks
The `locks/` KV namespace coordinates access to shared state, preventing
race conditions when multiple events target the same entity concurrently.

### Immutable Audit Logs
Every atomic commit writes an entry to the `audit/` namespace. Audit records
are never modified or deleted, providing a full, tamper-evident trail of
every state change in the system.

### Atomic Commit Guarantee
Every runtime execution commits exactly five categories in a single
`kv.atomic()` transaction: `state`, `audit`, `aggregates`, `outbox`, and
`queue`. This prevents partial writes and guarantees the system can always
recover to a consistent state after failure.

### Type-Safe API
The codebase is TypeScript-first end to end, reducing an entire class of
runtime type-confusion bugs at the boundary between engines, runtime
services, and external tools.

## Webhook Security

- All incoming Telegram webhook requests **must** be verified against the
  `X-Telegram-Bot-Api-Secret-Token` header before being accepted into the
  pipeline. Requests without a valid token must be rejected.
- The webhook secret must be treated as a credential: generated randomly,
  stored only in environment variables / your hosting provider's secret
  store, and never committed to source control.

## Secrets Handling

The following values are credentials and must never be committed to the repo:

- `TELEGRAM_BOT_TOKEN`
- Webhook secret token
- `DENO_DEPLOY_TOKEN` (CI/CD only — store as a GitHub Actions secret)
- Any payment provider credentials (if the optional Payments module is enabled)

Store these in your hosting provider's environment/secret configuration
(e.g. Deno Deploy project settings, GitHub Actions repo secrets) — never in
`.env` files that get committed, and never in client-visible code.

## Reporting a Vulnerability

If you discover a security vulnerability in this project:

1. **Do not open a public GitHub issue.**
2. Report it privately to the maintainers (repository owner / listed contact).
3. Include a clear description, reproduction steps, and potential impact.
4. Allow a reasonable window for a fix before any public disclosure.

## Supported Versions

| Version | Supported |
|---------|-----------|
| 2.3.x   | ✅ |
| < 2.3   | ❌ |

## Pre-Launch Security Checklist

Before deploying to production, confirm:

- [ ] Webhook signature verification is enforced (rejects requests missing/mismatching the secret token)
- [ ] All secrets are set via environment/secret store, not hardcoded
- [ ] `OWNER_ID` is correctly scoped and the `owner/` namespace is inaccessible to non-owner roles
- [ ] Deno permissions are scoped to the minimum required (avoid blanket `--allow-all` in production where feasible)
- [ ] Local CI (`./ci.sh`) passes, including lint and tests

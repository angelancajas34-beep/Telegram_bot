# Architecture

## Project Structure

```
Telegram-deno-v2.3.2/
├── src/
│   ├── layers/
│   │   ├── 1-engines/            Layer 1: Internal Engines
│   │   │   ├── content/
│   │   │   ├── button/
│   │   │   ├── automation/
│   │   │   ├── community/
│   │   │   ├── customer-service/
│   │   │   └── delivery/
│   │   ├── 2-runtime/            Layer 2: Runtime Services
│   │   │   ├── pipeline.ts
│   │   │   ├── fsm.ts
│   │   │   ├── transaction.ts
│   │   │   └── permissions.ts
│   │   └── 3-external/           Layer 3: External Tools
│   │       ├── telegram/
│   │       ├── kv/
│   │       └── queue/
│   ├── connectors/
│   │   └── deno-connector.ts
│   ├── models/
│   │   ├── intent.ts
│   │   ├── execution-plan.ts
│   │   ├── state-transition.ts
│   │   ├── domain-event.ts
│   │   └── outbound-intent.ts
│   ├── storage/
│   │   ├── kv-client.ts
│   │   ├── atomic-commit.ts
│   │   └── schemas.ts
│   ├── handlers/
│   │   ├── webhook.ts
│   │   ├── routing.ts
│   │   └── error-handling.ts
│   └── main.ts                   Entry point
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── API.md
│   ├── FSM.md
│   └── SECURITY.md
├── .github/
│   └── workflows/
│       └── deno.yml
├── ci.sh
├── deno.json
├── deno.lock
├── README.md
└── LICENSE
```

---

## Deno-Native Features

Built around modern Deno capabilities — no external server framework:

- **`Deno.serve()`** — Webhook handling
- **`Deno.openKv()`** — Persistent KV storage
- **Deno KV Queue** — Background job processing
- **`AbortController`** — Request cancellation & timeouts
- **Native `fetch()`** — HTTP client
- **TypeScript-first** — Full type safety
- **Async disposal** — Resource cleanup with `Symbol.asyncDispose`

---

## Notification Windows

Any feature that sends an unsolicited message to a user — **Reminders**,
**Broadcasts**, and the **Scheduler** — must resolve a timezone and respect
quiet hours before dispatching. This is a hard requirement, not a
convenience: without it, sends are ambiguous about *when* they actually land
for the recipient, and a scheduled item can fire at 3am local time for no
reason.

### Requirements

1. **Every reminder and broadcast target must carry a resolved timezone.**
   - Stored per-user in `users/` at onboarding, or explicitly required as
     input when a broadcast/reminder is created.
   - If a timezone cannot be resolved, the Automation Engine must reject the
     intent rather than default to server time (typically UTC).

2. **A configurable quiet-hours window is enforced by default.**
   - Default: no non-urgent sends between `22:00`–`08:00` local time.
   - Configurable per deployment via `QUIET_HOURS_START` / `QUIET_HOURS_END`
     environment variables.
   - Items scheduled to land inside the quiet window are deferred to the
     next allowed time, not dropped.

3. **Urgent vs. non-urgent classification.**
   - Only messages explicitly marked `urgent` (e.g. security alerts, support
     escalations) may bypass quiet hours.
   - Everything else — reminders, broadcasts, scheduled content — is
     non-urgent by default and subject to the window above.

4. **This check happens in the Automation Engine (Layer 1), before an intent
   is ever handed to the runtime pipeline.** It is not a delivery-time
   check — an intent that would land in quiet hours should be rescheduled
   at planning time, so the Outbox/Queue never has to guess.

### Where this fits in the pipeline

```
Automation Engine
  → resolve target timezone
  → check against quiet-hours window
  → if inside window: defer intent to next allowed time
  → if outside window (or urgent): produce Intent normally
      ↓
Runtime Pipeline → Outbox → Queue → Delivery Engine → Telegram API
```

This keeps the ambiguity resolved at the point of decision (Layer 1), so
nothing downstream has to re-derive "is it okay to send this right now."

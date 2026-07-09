# Contributing to Telegram Deno v2.3.2

Thanks for your interest in contributing! This project follows a strict
three-layer architecture — please read this guide before opening a PR so
your change fits the design.

## Ground Rules

1. **Follow the three-layer architecture.**
   - Layer 1 (Engines) produces intent only — no mutations, no API calls.
   - Layer 2 (Runtime Services) is the *only* layer allowed to mutate state.
   - Layer 3 (External Tools) executes effects only — no state changes.
2. **Add tests for new features.** Unit tests for engines, integration tests
   for runtime pipeline changes, e2e tests for anything touching delivery.
3. **Maintain immutability in Layer 1.** Engine functions must be pure —
   given the same input, they always produce the same `Intent` /
   `ExecutionPlan` / `StateTransition` / `DomainEvent` / `OutboundIntent`.
4. **Atomic commits in Layer 2.** Any change that writes to Deno KV must go
   through a single `kv.atomic()` transaction covering all five categories:
   `state`, `audit`, `aggregates`, `outbox`, `queue`.
5. **Effects only in Layer 3.** No business logic or state decisions belong
   in the external tools layer — it should only translate an already-decided
   effect into an API call.
6. **Update documentation.** If your change affects behavior, update the
   relevant doc (`README.md`, `docs/ARCHITECTURE.md`, `docs/API.md`,
   `docs/FSM.md`, or `SECURITY.md`) and add an entry to `CHANGELOG.md`.
7. **Run `./ci.sh` locally before opening a PR.**

## Development Setup

### Prerequisites
- Deno 2.x or higher
- A Telegram bot token for local testing (BotFather)

### Install & Run
```bash
deno run --allow-all main.ts
```

### Environment
```bash
TELEGRAM_BOT_TOKEN=your_bot_token_here
OWNER_ID=your_telegram_id
WEBHOOK_URL=https://your-domain.com/webhook
```

### Run Tests
```bash
deno test --allow-all
```

### Run Full Local CI
```bash
chmod +x ci.sh
./ci.sh
```
This runs `deno fmt --check`, `deno lint`, and `deno test -A` — identical to
the GitHub Actions pipeline in `.github/workflows/deno.yml`. A PR is very
unlikely to pass CI if `./ci.sh` fails locally first.

## Pull Request Process

1. Fork the repo and create a feature branch off `main`.
2. Make your change, keeping it scoped to a single layer where possible.
3. Add or update tests.
4. Run `./ci.sh` and confirm everything passes.
5. Update `CHANGELOG.md` under an `[Unreleased]` heading.
6. Open a PR with a clear description of *what* changed and *why*, noting
   which layer(s) it touches.
7. Be responsive to review feedback — architectural consistency is
   prioritized over speed of merge.

## Commit Style

Keep commits scoped and descriptive. Prefer:
```
fix(connectors): correct EventEmitter import in deno-connector.ts
feat(automation): add reminder snooze intent
docs(security): document webhook secret rotation
```

## Code of Conduct

Be respectful, constructive, and assume good faith in review discussions.
Disagreements about architecture are welcome — bring them to the PR
discussion or an issue rather than working around the layering rules
silently.

## Questions

If you're unsure whether a change belongs in Layer 1, 2, or 3, open a draft
PR or issue describing the intended behavior before writing the
implementation — it's much cheaper to correct the layering up front.

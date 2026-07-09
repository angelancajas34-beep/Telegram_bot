# Telegram Deno v2.3.2

A **Telegram Community & Operations Platform** built natively on Deno — content
publishing, community management, support tickets, scheduling, and reliable
message delivery, all running on `Deno.serve()` with zero external server
framework.

No Express, no npm server package, no build step. Just Deno's built-in HTTP
server and the standard Web `URL` API.

---

## 🎯 What it does

- 📱 **Content** — Draft → Preview → Published → Archive
- 👥 **Community** — Onboarding, rules, polls, forums
- 🎫 **Support** — FAQ, guides, tickets, escalation
- ⏰ **Automation** — Scheduling, reminders, broadcasts
- 🔄 **Delivery** — Outbox + queue with retry & dedup
- 🔐 **Security** — Role-based access, audit logging, idempotency

---

## 🔌 Connect Your Bot

STOS talks to Telegram over a single webhook endpoint, served directly with
Deno's native HTTP server — no framework required.

### 1. Serve the webhook

```typescript
// main.ts
Deno.serve({ port: 8000 }, async (req: Request) => {
  const url = new URL(req.url);

  if (url.pathname !== "/webhook" || req.method !== "POST") {
    return new Response("Not found", { status: 404 });
  }

  // Verify the request actually came from Telegram
  const secret = req.headers.get("X-Telegram-Bot-Api-Secret-Token");
  if (secret !== Deno.env.get("WEBHOOK_SECRET")) {
    return new Response("Unauthorized", { status: 401 });
  }

  const update = await req.json();
  await handleUpdate(update); // routes into the runtime pipeline

  return new Response("OK", { status: 200 });
});
```

That's the entire connection surface: `Deno.serve()` accepts the request,
`URL` parses the path, and the payload is handed to the runtime pipeline.

### 2. Point Telegram at it

Once deployed (e.g. to Deno Deploy), register the webhook with Telegram:

```bash
curl -F "url=https://your-project.deno.dev/webhook" \
     -F "secret_token=$WEBHOOK_SECRET" \
     "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/setWebhook"
```

### 3. Confirm it's live

```bash
curl "https://api.telegram.org/bot$TELEGRAM_BOT_TOKEN/getWebhookInfo"
```

You should see your `url` and `last_error_message` empty.

---

## 🚀 Getting Started

### Prerequisites
- Deno 2.x or higher
- A Telegram bot token (from [@BotFather](https://t.me/BotFather))
- A public HTTPS URL (Deno Deploy provides one automatically)

### Environment

```bash
TELEGRAM_BOT_TOKEN=your_bot_token_here
OWNER_ID=your_telegram_id
WEBHOOK_URL=https://your-domain.com/webhook
WEBHOOK_SECRET=a_random_string_you_generate
```

### Run locally

```bash
deno run --allow-all main.ts
```

### Test

```bash
deno test --allow-all
```

### Local CI (mirrors GitHub Actions)

```bash
chmod +x ci.sh
./ci.sh
```
Runs `deno fmt --check`, `deno lint`, and `deno test -A`.

---

## 🏗️ How it's organized

Business logic, state changes, and Telegram calls are kept in separate,
one-directional layers so nothing mutates data outside a controlled path:

```
Engines (decide what should happen)
   ↓
Runtime pipeline (validates, executes, commits to Deno KV atomically)
   ↓
Telegram API / Deno KV (just executes effects — no decisions)
```

Every state change commits `state`, `audit`, `aggregates`, `outbox`, and
`queue` together in one Deno KV transaction, so the system never ends up in
a half-updated state. Full details, including the FSMs for content, tickets,
and members, live in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## 💾 Data

All state lives in **Deno KV**, namespaced by domain (`users/`, `channels/`,
`posts/`, `tickets/`, `audit/`, `outbox/`, `queue/`, etc). No external
database required.

---

## 🎯 Where it delivers

| Target | Use case | Bot needs |
|--------|----------|-----------|
| **Channels** | Broadcasts, scheduled posts | `post_messages` |
| **Groups** | Welcome flows, forums, polls, support | Full admin |
| **Users (1:1)** | FAQ, tickets, reminders, payments | Nothing extra |

---

## 📖 More documentation

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — full technical design
- [`docs/API.md`](./docs/API.md) — engine APIs and contracts
- [`docs/FSM.md`](./docs/FSM.md) — state machine definitions
- [`SECURITY.md`](./SECURITY.md) — security model & policy
- [`CHANGELOG.md`](./CHANGELOG.md) — version history
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — how to contribute

---

## 📝 License

MIT — see [LICENSE](./LICENSE).

---

**Version**: 2.3.2 · **Status**: Production-ready · **Last updated**: 2026-07-10

## 🔗 References

- [Deno.serve](https://docs.deno.com/api/deno/http-server/)
- [Web URL API](https://docs.deno.com/api/web/url/)
- [Deno KV](https://docs.deno.com/kv/manual)
- [Telegram Bot API](https://core.telegram.org/bots/api)

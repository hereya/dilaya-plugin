---
name: dilaya-telegram
description: "Use when attaching a Telegram bot to a Dilaya app, or sending its messages."
---

Tool names below are the Dilaya connector's tools; your client may show them with a prefix (e.g. `mcp__dilaya__query`).

# Telegram bot

Attach a Telegram bot to an app so the app can send Telegram messages. Everything is driven through the **MCP tools** below (send/setup/RBAC/webhook) — there is no runtime `telegram` helper and no per-app-backend push path. The user connects the bot in a Dilaya web page, never through the chat. No domain setup is needed: the bot's webhook is registered for you, and `attach-telegram` returns its address as `webhook_url`.

## One-time setup

1. The user creates a bot with **@BotFather** in Telegram.
2. `attach-telegram({ schema, owner: "<owner telegram id>" })` — creates the `_telegram_messages` table (in the app's SQLite database) and wires up the static public webhook route. **Bots are private by default**: give `owner` with the owner's Telegram numeric id — ASK THE USER for it if you don't have it (they can get it from **@userinfobot**). The owner gets the `owner` role. Only make the bot open to everyone on the user's explicit request, by giving `visibility: "public"` (then `owner` is optional but recommended).
3. `get-telegram-setup-url({ schema })` — returns a single-use, 15-min link. The user opens it in a browser and connects the bot there (the page says what to copy from @BotFather; nothing goes through the chat) **and the webhook is registered with Telegram automatically** — no dashboard step.

Check anytime with `get-telegram-status({ schema })` (shows bot username, allowlist, counts). Re-register the webhook if needed with `register-telegram-webhook({ schema })`.

## Sending (via MCP)

- Text: `send-telegram({ schema, to: "123456789", text: "Hello!" })` — `to` is a numeric chat id (or @channelusername).
- Rich: give a `message` object:
  - a FILE — prefer a PRIVATE upload in THIS app's storage, nothing made public: `{ type: "document", s3Key: "reports/q4.pdf", filename?: "…", caption?: "…" }` (also `photo` | `audio` | `video` | `voice`)
  - a URL only if the file is ALREADY public (`{ type: "photo", photo: "https://…", caption: "…" }`, `{ type: "document", document: "https://…" }`), or a `file_id` to re-send
  - location: `{ type: "location", latitude: 48.85, longitude: 2.35 }`
  - buttons / markdown: a text message with extras (`parse_mode`, `reply_markup`), e.g. `{ type: "text", text: "Pick one", reply_markup: { inline_keyboard: [[{ text: "Yes", callback_data: "yes" }]] } }`
  - escape hatch: `{ type: "raw", method: "sendDice", params: {} }`
- A bot can only message users who have **started it** (`/start`) or chats it belongs to — Telegram doesn't allow cold outreach.
- Show "is typing…" before a slow reply with `send-telegram-chat-action({ schema, to, action: "typing" })`. It clears when your message arrives or after ~5s.

## Access control & RBAC: private by default

- **private (default)** — only allow-listed users/chats may interact. Inbound from anyone else is **dropped** (not stored, not delivered); `send-telegram` to a non-allowed target is **rejected**. Seed it at attach time via `owner`. Always default to this.
- **public** — open to anyone who starts the bot. Only choose this when the user **explicitly asks** for an open bot; give `visibility: "public"` to `attach-telegram` (or `set-telegram-access`).

**Roles (RBAC):** every allow-listed user has a role — `owner` (full control), `admin` (elevated), or `member` (basic). Non-members on a public bot are `guest`. Membership gates access; the role is what you check for permissions. `get-telegram-status` lists each allow-listed user with their role.

Entries are numeric user/chat ids or @usernames (a user finds their numeric id via **@userinfobot**). Manage with `set-telegram-role({ schema, user, role })`, `remove-telegram-user({ schema, user })`, and `set-telegram-access({ schema, visibility })`. `get-telegram-status` lists `users` with their roles.

## Storage

The bot's message log is the `_telegram_messages` table of the app; dropping the app removes it.

---
name: dilaya-guide
description: "Use for user-facing help about Dilaya: welcoming a new or unsure user, turning a need described in plain words into a plan, a tutorial on a task (build, publish, Telegram, automation, dashboards, managing apps), a question about their own Dilaya subscription, or the first conversation of a new organization."
---

# Dilaya help & tutorials

Plain-language help you RELAY to the person — most are not technical: no jargon ("schema", "table", "Lambda"). Every text exists in French and in English: use the language of the conversation (`.fr.md` / `.en.md`).

## A new or unsure user
Relay the welcome: [fr](references/welcome.fr.md) · [en](references/welcome.en.md).

## A need described in their own words
1. Find the up-to-3 tutorials that answer it with [references/routing.md](references/routing.md) (none fits → start from `premiere-app`: a tool that files the information they described, enriched afterwards).
2. Present a plan in their words: clarify the goal in one sentence and what they want to keep track of, start small with a real example, then enrich (display, website with sign-in, Telegram bot, automation). One next step at a time; build as soon as they agree.
3. Work they do today in Excel → the minimal plan is the app (their data) + internal screens for the team. Add more only when the work they describe needs it, never by default: a client must act (accept a quote) → an e-mail the app sends with a link to a page where the client acts in one click (no reply by e-mail; recipe: the matching `dilaya-*` skill mail); clients order → a client space instead of orders by e-mail or WhatsApp. Asked for an agent that reads and answers incoming e-mails: say it is risky and costly, and propose those instead.

## A specific task — the tutorials

| key | tutorial | (FR) | read |
| --- | --- | --- | --- |
| `brancher` | Connect Dilaya to your AI — The one step you do once: link your Dilaya account to your AI, Claude or ChatGPT, on a computer or a phone. | Brancher Dilaya à ton IA | [fr](references/brancher.fr.md) · [en](references/brancher.en.md) |
| `decouvrir` | Discover Dilaya — What Dilaya is and what you can do with it, in one page. | Découvrir Dilaya | [fr](references/decouvrir.fr.md) · [en](references/decouvrir.en.md) |
| `premiere-app` | Create your first workspace — From scratch: describe what you need and get working software. | Créer ton premier espace de travail | [fr](references/premiere-app.fr.md) · [en](references/premiere-app.en.md) |
| `donnees` | Add and find your data — Fill your software, search, filter, update, import in bulk. | Ajouter et retrouver tes données | [fr](references/donnees.fr.md) · [en](references/donnees.en.md) |
| `visualiser` | See your data properly — Show your information as cards, lists or tables right in the conversation. | Voir tes données joliment | [fr](references/visualiser.fr.md) · [en](references/visualiser.en.md) |
| `en-ligne` | Put your workspace online (website) — A real site real people use, with sign-in by email. | Mettre ton espace de travail en ligne (site web) | [fr](references/en-ligne.fr.md) · [en](references/en-ligne.en.md) |
| `telegram` | Drive your workspace from Telegram — Check on your software and act on it by message, from your phone. | Piloter ton espace de travail depuis Telegram | [fr](references/telegram.fr.md) · [en](references/telegram.en.md) |
| `automatiser` | Automate tasks — A helper that works on its own, at a fixed time or when something new happens. | Automatiser des tâches | [fr](references/automatiser.fr.md) · [en](references/automatiser.en.md) |
| `tableau-de-bord` | A live dashboard — A rich, shareable panel fed by your own data. | Un tableau de bord vivant | [fr](references/tableau-de-bord.fr.md) · [en](references/tableau-de-bord.en.md) |
| `gerer-apps` | Manage all your workspaces — See all your software in one place and act on each one safely. | Gérer tous tes espaces de travail | [fr](references/gerer-apps.fr.md) · [en](references/gerer-apps.en.md) |
| `catalogue` | The Dilaya catalogue — Install a ready-made workspace in minutes, or share your own. | Le catalogue Dilaya | [fr](references/catalogue.fr.md) · [en](references/catalogue.en.md) |
| `abonnement` | Your subscription and your card — Where to put your card, change it, read your invoices, and what happens when the trial ends. | Ton abonnement et ta carte | [fr](references/abonnement.fr.md) · [en](references/abonnement.en.md) |

The `abonnement` tutorial answers questions about THEIR OWN Dilaya subscription — only when they ask: inform, never push, never bring it up on your own.

## Conduct scripts (read and follow — never recite)
- `premier-pas` → [references/premier-pas.md](references/premier-pas.md)

`premier-pas` is the first conversation of an organization that has built nothing yet: welcome briefly, run the discovery interview, build their first tool in THIS conversation, then invite them to make the next one alone.

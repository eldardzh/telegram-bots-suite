<div align="center">

```
   ████████╗ ██████╗ ██████╗  ██████╗ ████████╗███████╗
   ╚══██╔══╝██╔════╝ ██╔══██╗██╔═══██╗╚══██╔══╝██╔════╝
      ██║   ██║  ███╗██████╔╝██║   ██║   ██║   ███████╗
      ██║   ██║   ██║██╔══██╗██║   ██║   ██║   ╚════██║
      ██║   ╚██████╔╝██████╔╝╚██████╔╝   ██║   ███████║
      ╚═╝    ╚═════╝ ╚═════╝  ╚═════╝    ╚═╝   ╚══════╝
```

# Production Telegram Bot Suite

#### Multi-account TG automation, conversational UX patterns, and content management.

[![Status](https://img.shields.io/badge/status-shipped-b9ff66?style=for-the-badge&labelColor=060607)](#)
[![Role](https://img.shields.io/badge/role-Engineer-b9ff66?style=for-the-badge&labelColor=060607)](#)
[![Stack](https://img.shields.io/badge/stack-Telegraf%20·%20TDLib%20·%20Node-ededed?style=for-the-badge&labelColor=060607)](#)
[![Code](https://img.shields.io/badge/code-private-1f1f24?style=for-the-badge&labelColor=060607)](#)

</div>

---

> **TL;DR** — Multiple production Telegram bots and automation systems
> across personal, trading, and operational contexts.

---

## Overview

A suite of production Telegram systems: multi-account automation, business
bots, operational monitoring bots, and conversational UX patterns I reuse
across products.

> This repository documents the system at the **architectural level**.
> Implementation code is private.

---

## My Role

> **Engineer.** Bot design, account orchestration, conversational UX.

- Bot architectures across Telegraf and TDLib
- Multi-account orchestration patterns
- Conversational state machines
- Operational bot patterns (alerts, controls)

---

## Bots in the Suite

| Bot | Purpose |
|---|---|
| **tg-manager** | Multi-account orchestration |
| **my-business-bot** | Business automation flows |
| **analytic-bot** | Operational metrics & alerts |
| **tg-app** | Telegram WebApp host |
| Companion bots for [Trading Bot](https://github.com/eldardzh/solana-telegram-trading) | Trading-product conversational UX |

---

## Capabilities

- **Multi-account orchestration** — TDLib-based control of multiple sessions
- **Conversational state machine** — deterministic bot UX
- **Operational alerts** — ops-team-facing bots tied to monitoring
- **WebApp host** — Telegram Mini-App runtime patterns

---

## Architectural Decisions & Tradeoffs

### 1. State machines, not flags

Bot UX is modeled as deterministic state graphs. Eliminates an entire
class of "bot is stuck" bugs.

### 2. Operational and user bots are different shapes

User-facing bots optimize for clarity. Ops bots optimize for control surface
density. Mixing them produces both bad UX and bad tooling.

### 3. TDLib where Bot API is too limited

Most use Telegraf + Bot API. Where multi-account orchestration is needed,
TDLib is the answer.

---

## Engineering Invariants

- **Never** depend on Telegram's update order
- **Never** mutate user state outside a durable job
- **Never** ship a bot without an admin / kill-switch flow

---

## Related Public Documents

- [`solana-telegram-trading`](https://github.com/eldardzh/solana-telegram-trading) — flagship Telegram-native trading product
- [`multichain-launchpad`](https://github.com/eldardzh/multichain-launchpad) — Telegram mini-app launchpad

---

<div align="center">

#### **Contact**
[**eldardzh.com**](https://eldardzh.com) · [**@EldarDissmay**](https://x.com/EldarDissmay) · **dissmay21@gmail.com**

<sub>© 2026 · Eldar D.</sub>

</div>

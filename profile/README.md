# Jibiyar · جیب‌یار

> دستیار مالی هوشمند فارسی‌زبان — A Persian-language AI financial assistant that listens, learns, and helps you spend smarter.

---

## What is Jibiyar?

**Jibiyar** (جیب‌یار, literally *"pocket helper"*) is a personal financial assistant built for Persian speakers. Instead of tapping through forms to log every expense, you just talk to it — naturally, in Persian.

Say *«من امروز ۱۸۰ هزار تومن بنزین زدم»* and Jibiyar logs the expense automatically. No menus, no categories to pick, no currency dropdowns. Just speech.

Over time, as your expenses accumulate, Jibiyar becomes something more useful than a tracker — it becomes a financial companion that understands your habits.

## The idea

Most expense-tracking apps fail for the same reason: **logging a transaction is more annoying than the value of having logged it.** You open the app, pick a category, type an amount, add a note, hit save — and you do this thirty times a month. Eventually you stop.

Jibiyar removes that friction entirely. Two seconds of speech replaces a minute of tapping. When logging is effortless, people actually do it — and that's when the interesting things become possible:

- **Monitor your spending** as it happens, not when the bank statement arrives
- **Find patterns** you wouldn't notice otherwise — *you spend 40% more on weekends*, *your ride-hailing costs doubled this month*, *groceries are trending up faster than inflation*
- **Ask real questions** in plain Persian: *«بیشترین هزینه این ماه چی بوده؟»*, *«چقدر برای غذا بیرون خرج کردم؟»*, *«چطوری میتونم بیشتر پس انداز کنم؟»*
- **Get advice grounded in your own data**, not generic tips from a blog

The core bet: a financial assistant that speaks your language and understands your life is more useful than any spreadsheet, budget app, or banking dashboard.

## How it works

1. **Speak.** Tap the mic in the mobile app and describe your expense naturally, in Persian. *«۸۵ هزار تومن ناهار خوردم»*.
2. **See it understood.** Speech-to-text transcribes in real time, then a language model extracts the structured expense — product, amount, currency, category — and shows it to you.
3. **Confirm.** One tap to save. Edit if anything's wrong.
4. **Ask anything.** Later, ask Jibiyar about your finances in the same natural Persian. It answers using your own history, not generic data.

Everything runs on servers the owner controls. No transaction data is sent to third-party AI services.

## Why Persian-first?

Existing personal-finance apps are built for English or Chinese speakers. For Persian, the options are either:

- **Anglo-centric apps** that don't understand Toman vs. Rial, can't parse *«صد و پنجاه تومن»*, and assume a Gregorian calendar
- **Local apps** that are manual-entry only, with dated UX and no AI features

There's a real gap for a Persian-native, voice-first, AI-powered money assistant. Jibiyar aims to fill it.

## What Jibiyar understands

- **Persian speech** in everyday, colloquial form — not just formal Persian
- **Toman and Rial** — users say "تومن" but the official currency is rial; Jibiyar handles both and normalizes
- **Persian digits** — ۱۸۰٬۰۰۰ and 180000 are the same number
- **Colloquial number words** — "صد تومن", "یه میلیون و نیم", "دویست هزار تومن" all parse correctly
- **Jalali (Shamsi) calendar** alongside Gregorian
- **Context** — "مثل دیروز" or "همون جای همیشگی" refer to prior entries

## Privacy and data ownership

Financial data is the most personal data a person has. Jibiyar is built around this assumption:

- **Self-hostable architecture.** The backend runs on servers the owner controls — no managed cloud ML service sees your transactions.
- **Voice never leaves your infrastructure.** Speech recognition runs on the same server as the database.
- **No telemetry by default.** No analytics SDKs, no event tracking, no "anonymized" data exports.
- **Your data is yours.** Export everything as JSON or CSV at any time.

## Where this is going

**Phase 1 (now):** Voice-logged expenses, Persian language understanding, natural Q&A about your spending.

**Phase 2:** Pattern detection and proactive insights — *"You've spent 30% more on dining this week than average. Want to set a limit?"*

**Phase 3:** Budget planning, savings goals, and financial advice grounded in the user's real history — not generic templates.

**Phase 4:** Multi-user support (families, couples sharing a budget), bank statement import for historical catch-up.

## Tech stack, at a glance

- **Voice:** faster-whisper (Persian ASR) with real-time streaming
- **Language understanding:** Qwen3 family LLMs, grammar-constrained JSON extraction
- **Backend:** ASP.NET Core 9 (API gateway) + Python FastAPI (ML inference)
- **Mobile:** Kotlin Multiplatform — one codebase for iOS and Android
- **Infrastructure:** Self-hosted, two-server split (lightweight public gateway + beefy private compute server)

## Status

🚧 **In active development.** Not yet available publicly.

---

*Jibiyar — جیب‌یار — made with ❤️ for Persian speakers who deserve better tools.*

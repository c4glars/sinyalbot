# Signalbot 📈

![Built with AI](https://img.shields.io/badge/built%20with-AI%20(vibe%20coding)-8a2be2) ![Python](https://img.shields.io/badge/python-3.14-3776ab) ![Tests](https://img.shields.io/badge/tests-313%20passing-brightgreen) ![License](https://img.shields.io/badge/license-all%20rights%20reserved-red)

🇬🇧 English · 🇹🇷 [Türkçe](README.tr.md)

> 🤖 **Built with AI through "vibe coding".** I directed the work in plain language: the idea, the design, the decisions, testing and feedback. The code and tests were written by an AI coding assistant (Claude Code). Details in [How it was built](#how-it-was-built).

> ⚠️ **Not financial advice.** Personal, educational project. It never places orders. Source code is private; this repository is a showcase.

**A personal Telegram bot that watches two stock markets (Borsa Istanbul and NASDAQ) and sends a rare, plain-language "enter / don't enter / exit" signal, with a chart, the exact stop level and the historical evidence behind the rule.**

<p align="center">
  <img src="images/telegram-signal.png" width="380" alt="Telegram signal, evidence and exit alert">
</p>

## What it does

- **Rare, evidence-gated signals.** A setup is only allowed to send signals if it passed a walk-forward backtest on years it was not tuned on. Rules that failed (e.g. news breakout) are switched off. Expect a few signals per year per market, not daily noise.
- **Plain-language message:** what happened, what to do (buy at next open, *don't* buy if it opens below the stop level), where to cut the loss, how long to hold, and why to be careful (market filter, upcoming central bank / inflation / FOMC / CPI dates).
- **Market filter:** a distribution-day and 200-day trend check on the index decides the colour: 🟢 strong, 🟡 opportunity, 🟠 careful.
- **Position tracking:** `/aldim` (I bought) registers a position; the bot then watches stop, 50-day average, time limit, market regime and target, and sends one consolidated 🔴 EXIT message.
- **Hard-to-miss alerts:** buy, exit and take-profit messages open with a 🚨 banner, ring the phone and are pinned to the top of the chat. Briefings, news and AI comments arrive silently. A pin is removed when the position is closed (`/sattim`), or when the rule's holding period ends if the signal was not taken.
- **Catch-up scan:** if the computer was asleep at the close, the missed trading days (up to 5) are scanned on wake-up and late signals are clearly marked ⏰.
- **Market hours:** `/saat` shows whether the exchange is open, time to the next open or close (with Turkish time for NASDAQ) and upcoming holidays and half days.
- **Live disclosures:** SEC 8-K (NASDAQ) and KAP (Borsa Istanbul) announcements mapped to the same event types, plus news feeds, a morning briefing and a weekly scorecard of how past signals did.
- **AI commentary layer ("code decides, Claude explains"):** the bot drops jobs in a mailbox folder; a scheduled Claude desktop task writes short comments (signal context, daily watch-list, on-demand technical read via `/yorum`), which the bot forwards to Telegram. If the AI quota runs out, only comments are delayed; signals keep flowing.
- **Desktop control panel** with an ON/OFF switch per market and source health.

<p align="center">
  <img src="images/signal-chart.png" width="640" alt="Signal chart with breakout level and stop">
</p>
<p align="center">
  <img src="images/control-panel.png" width="560" alt="Control panel for both bots">
</p>

*Bot messages are in Turkish (the bot is for my own use). The example is a real historical Borsa Istanbul signal replayed through the bot's own code.*

## How it was built

- **Stack:** Python, pandas/numpy, matplotlib, Yahoo prices, SEC EDGAR, KAP, RSS, Telegram Bot API, tkinter. Shared `core` + one adapter per market.
- **Process:** brainstorm → written design → plan → test-first implementation, with independent AI code reviews and a final end-to-end audit that replays real historical signals (entry message → position → exit alert).
- **Lessons that shaped it:** survivorship bias in the stock list, small samples (so rules are labelled "proven with caveats"), rate limits on KAP, and cache freshness for live signals.
- **313 automated tests**; secrets live only in git-ignored `.env` files.

## Status

Running locally for my own use on both markets. Source is private.

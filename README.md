# HelpBLESS

**Ask for what you need, give what you can. Mutual aid for anyone, anywhere: money, time, skills or advice.**

[Live site](https://helpbless.com) · [Three minute film](https://youtu.be/LZI7gpIyCQo) · Built and run by [Mark DeLeap King](https://markdeleapking.com)

![How HelpBLESS works](screenshots/desktop.png)

## The problem

A surprise bill or a late paycheck can happen to anyone, but asking for help is hard and most fundraising sites are built around big campaigns with targets. People also want to give directly to a person they can see, not into a pool.

## What I built

- **Every kind of help.** Ask for money, time, skills, advice or a spare room, for yourself or for someone else. Posting is free and posts never expire.
- **A person reviews every need** before it goes live, backed by automated content safety checks.
- **Find my match.** Three questions point a giver to the needs that fit them, plus a map of needs nearby, bills due soon and current disasters.
- **Thank someone.** Send a free thank-you or a gift to a teacher, nurse, coach or neighbour.
- **Payments through Stripe and PayPal,** with receipts, monthly giving and payouts to the person who asked.
- **Writing help on the device.** An optional "polish my post" button uses the browser's built-in AI model, so a person's story never leaves their computer for that step.

## Watch it

A three minute film on how asking and giving work.

<a href="https://youtu.be/LZI7gpIyCQo"><img src="screenshots/film.jpg" alt="HelpBLESS film on YouTube" width="640"></a>

## Architecture

```mermaid
flowchart LR
  A[Person asking] --> N[Need post]
  N --> M[Content safety checks]
  M --> R[Human review]
  R --> L[Live need page]
  G[Giver] --> F[Find my match]
  F --> L
  L --> P[Stripe or PayPal]
  P --> O[Payout to the person]
  L --> E[Email and web push updates]
```

## Engineering highlights

- **Signup source tracking** from first touch through to giving, so marketing spend is measured by what it actually brings in.
- **Retention that respects people.** A clear close-account path with a pause option, spaced reminders and an exit reason, instead of dark patterns.
- **Content safety as a shared service** across the network's member content sites, with a moderation queue for edge cases.
- **Gentle follow-up.** An abandoned checkout gets a friendly reminder instead of silence.
- **End to end tests** with Playwright for the main journeys, plus unit tests with schema validation on every input.

## Stack

Next.js · TypeScript · Postgres · Stripe and PayPal · Zod validation · Web Push · Chrome built-in AI (Prompt API) · Playwright

## Screens

<p>
  <img src="screenshots/mobile.png" alt="HelpBLESS on a phone" width="300">
</p>

---

<sub>The product source is private. This repository documents the product and the engineering decisions behind it. © 2026 [CloudVerg](https://cloudverg.com/) LLC. All rights reserved.</sub>

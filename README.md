# 🏦 VisionPlus Learning Tool

An interactive, single-file learning tool for **VisionPLUS** — the card and
consumer-lending management platform (Fiserv, formerly First Data / PaySys
International) that powers card programmes at large banks worldwide.

👉 **Try it live:** https://kriti0111.github.io/visionplus-learning-tool/

Everything runs in your browser from one HTML file — no server, no sign-up, no
build step. Your progress is saved locally (localStorage) on your own device.

## What's inside

Learning is gamified: every chapter, quiz answer and flashcard earns **XP**,
levelling you up from *Card Trainee* to *VisionPlus Guru*, with 10 unlockable
**achievement badges** (and confetti) along the way.

- **📖 Learn** — a quest-map of 9 chapters, from "what is VisionPlus?" to the
  nightly batch cycle, with diagrams:
  1. What is VisionPlus?
  2. The big picture: module map (CMS, FAS, TRAMS, ITS, MBS, CDM, LTS)
  3. Hierarchy, PCF and plans (Org → Logo → Account)
  4. CMS — Cardholder Management System
  5. FAS — Financial Authorization System
  6. TRAMS & ITS — clearing and interchange
  7. CDM & LTS — collections and letters
  8. MBS — the acquiring side
  9. The nightly batch & the account lifecycle
- **🕹️ Quiz arcade** — 45 multiple-choice questions with instant feedback,
  explanations, streak bonuses and 1–3 star ratings; best scores bank XP.
- **🃏 Flashcards** — 30 3D flip-cards for the key terms and acronyms, with
  "know it / review again" piles.
- **🔎 Glossary** — a searchable A–Z reference of 60+ VisionPlus and cards
  domain terms.

## How to use

1. Open the [live link](https://kriti0111.github.io/visionplus-learning-tool/)
   (or download `index.html` and open it in any modern browser).
2. Work through the chapters in order — mark each complete as you go.
3. Test yourself with the chapter quiz, then drill the flashcards.
4. Use the glossary whenever you hit an unfamiliar term.

## Disclaimer

This is an **unofficial study aid** written for learning purposes. It is not
affiliated with, endorsed by, or a substitute for official Fiserv
documentation. VisionPLUS implementations differ by bank, region and version —
always defer to your organisation's own configuration and documentation.

## Tech

Vanilla HTML/CSS/JS in a single `index.html` — no framework, no build step, no
dependencies (the only external request is Google Fonts). Progress lives in
your browser's localStorage.

## License

Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) —
free to use, modify, and share for **non-commercial** purposes, with attribution.

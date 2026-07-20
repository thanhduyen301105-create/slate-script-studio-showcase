# Slate — Script Breakdown Studio

**A privacy-first script breakdown and shoot-scheduling tool for Assistant Directors, built for the way Vietnamese and international film/TVC productions actually work.**

🔗 **[Live demo](https://slate-two-theta.vercel.app/)** — try it with the built-in sample script, no signup.

---

## The problem

Pre-production teams lose hours to mechanical work: retyping messy scripts into a usable format, manually counting scene pages in eighths, tracking which actor is booked on which day, and rebuilding the same call sheet — crew list, cast call times, props, locations — from scratch every single shoot day.

Generic screenplay tools assume a clean, industry-standard script. Real scripts rarely are: PDF exports with broken sluglines (`#11. EXT. HILLSIDE – DAY`), OCR-mangled character names (`Y EONHEE` instead of `YEONHEE`), or informal drafts typed in lowercase Vietnamese. Feed that into most breakdown software and you get one giant unusable "scene" and a cast list full of junk entries like `LATER :` and `CUT BACK TO`.

Slate was built to take exactly that kind of input and turn it into a production-ready package — without the script ever leaving the browser.

## What it does

A four-step workflow that mirrors how a real production office already works:

```mermaid
flowchart LR
    A["01 · Input\nPaste or upload\n.txt / .docx / .fountain"] --> B["02 · Format\nFilm screenplay\nor TVC AV script"]
    B --> C["03 · Breakdown\nCast · props · SFX\nper scene, auto-extracted"]
    C --> D["04 · Schedule\nStripboard · DOOD\nCall sheets"]
```

- **Bilingual parsing engine (VI/EN)** — detects scene boundaries in Vietnamese and English, reconstructs clean sluglines from malformed PDF exports, filters junk cast entries out of the character list, and merges OCR-variant character names into one canonical record.
- **Two script formats** — a real screenplay layout for film, or a two-column *Hình ảnh / Âm thanh* (Picture/Sound) layout for commercials — both directly editable and exportable to Word, PDF, or plain text.
- **Automatic scene breakdown** — cast, props, wardrobe, vehicles, SFX, extras, mood, and pacing extracted per scene, expressed in industry-standard page-eighths, with a completeness score and specific rewrite suggestions for incomplete sluglines.
- **Drag-and-drop stripboard** — industry-standard strip colors (INT/EXT × day/night/golden hour), one-click auto-split by page-count goal, group-by-location resort, and a filter-first scene picker so scheduling a 100+ scene script takes minutes, not hours.
- **Day-Out-of-Days (DOOD)**, computed automatically from the schedule and kept in sync as scenes move — with manual overrides and conflict flags.
- **Auto-generated call sheets** — pre-filled from the breakdown and stripboard for any shoot day: crew, cast call times, scene list, and per-day production notes. Crew info is entered once per project and reused everywhere.
- **Multi-project workspace** — one user, many productions, fully isolated data.

## Why it's built this way

**Zero network transmission of script content.** Unreleased scripts are commercially sensitive. Slate is a static site with no backend of its own — everything runs and persists (via IndexedDB) entirely on the user's device. The only network calls are for loading fonts and three CDN libraries (`mammoth.js`, `docx.js`, `html2pdf.js`) used for file import/export, loaded on demand and never carrying script content.

**No build step.** Vanilla JavaScript (ES modules), no framework, no bundler — the entire app is static HTML/CSS/JS that runs by opening `index.html`. This was a deliberate constraint: fast iteration, zero dependency drift, trivial static deployment.

**The parser is the hard part.** Scene detection has to survive numbered scenes, lettered scenes, mixed Vietnamese/English sluglines, PDF-export artifacts, and character names split by OCR — while still refusing to misread a camera direction or a transition (`CUT BACK TO`, `LATER`, `INSERT`) as a character. It's covered by an automated test suite exercising all of the above, including a 250-scene stress test to guarantee no scene is ever silently dropped or merged.

## Tech stack

| | |
|---|---|
| **Frontend** | Vanilla JavaScript (ES modules), no framework, no build tooling |
| **Storage** | Browser IndexedDB — no server-side database |
| **Export** | `docx.js` (Word), `html2pdf.js` (PDF), `mammoth.js` (.docx import) — all lazy-loaded, all client-side |
| **Hosting** | Static deployment on Vercel |
| **Testing** | Node.js built-in test runner — parser unit tests for Vietnamese/English scripts, malformed input, and large-script stress cases |
| **i18n** | Fully bilingual UI (Vietnamese / English), toggleable live |

## Documentation

Full project documentation — written from the delivered application, not a spec drafted upfront — is available as:

- **Business Requirements Document** — objectives, scope, stakeholder-facing requirements
- **Software Requirements Specification** — IEEE 830–style functional and non-functional requirements, data model, and parser heuristics appendix

*(Available on request — not included in this showcase repository.)*

---

*This repository is a portfolio showcase. The production source code is maintained in a private repository; this page documents the product, architecture, and engineering decisions behind it. Try the live application at [slate-two-theta.vercel.app](https://slate-two-theta.vercel.app/).*

# Spot the Hook — Phishing Awareness Training Module

An interactive, self-contained HTML training module that teaches employees to recognize phishing emails through hands-on inspection and a scored knowledge check.

## What's inside

- **`phishing_awareness_module.html`** — the full training module (open directly in any browser, no server or install required)

## Contents

1. **Briefing** — the four core red-flag categories: sender, tone, links, and unusual asks
2. **Case files** — three fictional example emails:
   - Two phishing examples with clickable clues; clicking each underlined phrase reveals why it's suspicious and tracks a "flags found" counter
   - One legitimate email, included so the training also covers *not* over-flagging safe messages
3. **Knowledge check** — 5 multiple-choice questions with immediate feedback and a final score
4. **Field reference** — a short checklist of what to do when a message feels off (verify, don't click, report)

## How to use it

- **Individual training**: send the HTML file directly to employees, or host it on an internal site/LMS — it's a single file with no external dependencies besides two Google Fonts loaded over CDN.
- **Group session**: project it and walk through each case file together, letting the group call out clues before clicking.
- **Self-paced**: the quiz score gives immediate feedback, so it also works unattended.

## Customizing

The file is plain HTML/CSS/JS, so it's editable with any text editor:

- **Company/domain names** — search for `meridian-corp` and replace with your organization's real domain, then adjust the "lookalike" domains in the case files to match realistic spoofs of it
- **Case files** — each email lives in its own `<div class="inspector-frame">` block; duplicate one and adjust the `data-clue` numbering and the "X/Y flags found" counter to add more cases
- **Quiz questions** — edit the `questions` array near the bottom of the `<script>` section; each entry has a question, 2–3 options, a `correct: true/false` flag, and a feedback `note`
- **Branding/colors** — all colors are CSS variables at the top of the `<style>` block (`--bg`, `--flag`, `--safe`, etc.) so a palette swap is a few line edits

## Notes

- All sender names, companies, and scenarios are fictional and written for training purposes only.
- No tracking, analytics, or data submission — all interaction happens client-side in the browser and nothing is saved or sent anywhere.

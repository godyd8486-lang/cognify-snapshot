# Cognify Snapshot

A free 3-minute cognitive style quiz, and the paid full report kit that goes with it.

- **Live app:** https://godyd8486-lang.github.io/cognify-snapshot/
- **Full report kit ($4.99):** https://godyd.gumroad.com/l/cognify-full-report

## What this is

Fifteen questions on how you focus, spot patterns, and make decisions, mapped onto four cognitive archetypes: The Architect, The Signal Hunter, The Cartographer, The Explorer. The result screen shows a radar of four axes, a short summary, three strengths, three friction points, and one experiment for the week.

The paid kit adds a 12-page playbook for each archetype and a printable 30-day focus routine worksheet.
## What this is not

For self-reflection and entertainment purposes only. This is not a standardized, clinical, or diagnostic IQ test. It does not measure intelligence or predict performance, income, or success. If you need an assessment for a medical, educational, or hiring decision, use a qualified professional.

## Structure

```
index.html        single-page app shell
styles.css        layout, light theme, responsive down to 390px
app.js            screen flow, SVG radar and axis charts, upsell, checkout link
quiz-data.js      the 15 questions and four archetypes
scoring.js        scoring and archetype mapping
fonts/            Inter (SIL OFL 1.1), served locally, no external requests
reports/          free 3-page sample report (PDF)
```

No build step, no dependencies, no third-party requests: open `index.html` and the app runs. Deployed with GitHub Pages from the repository root.


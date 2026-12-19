# Learnings

## pending — 2026-12-07 — design cleanup over-applied
- Context: portfolio polish pass (typography, cards, glass, gradients, etc.).
- Correction: owner preferred the original full-screen hero, the original "Things I've Shipped" zigzag layout with glass description panels, no dividers in the Writing list, and the brighter/heavier body text (old static Geist file rendered at ~500 weight).
- Lesson: when cleaning up a design from a list of issues, change only the instances the owner points at; keep signature sections (hero, projects) and confirm before restyling them. When swapping a font file, match the previous rendered weight.

## pending — 2026-12-07 — protected sections
- Correction: owner does not want the hero, #experience, #projects or #recognition sections changed at all, and wants the committed cool-grey text colours (#e5e7eb / #9ca3af / #848d97).
- Lesson: treat these four sections and the text colour tokens as fixed; design cleanups apply only to the rest of the site unless asked.

## pending — 2026-12-08 — emphasis goes on the work, not the employer
- Preference: in Experience and Recognition, the owner wants the measurable results (metrics) emphasised, and company/issuer names de-emphasised.
- Lesson: accent colour and weight belong on outcomes (numbers, impact), not on employer names.

## pending — 2026-12-20 — restructured #experience/#projects when only wording was asked
- Correction: I replaced the bullets and glass description panels with ledger rows, a new MetricLedger component and a changed grid, and enlarged text across the sections. Owner reverted all of it as "complete rubbish". What they wanted: Experience = shorter, more focused bullets with a slightly bigger font; Projects = layout untouched, only the metrics text reformatted as separate lines without commas, with a little flair.
- Lesson: a request to improve wording or readability in a protected section means editing text and at most a font-size token, never data shape, components or layout. Offer layout ideas as options first; apply only the one the owner picks. Also see "protected sections" above, which I did not heed.

## pending — 2026-12-20 — WIP roles: write the outcome, not the activity
- Preference: for in-progress work (Devx AI Labs / LANDERS.ph, no production data yet), Experience bullets should state the intended production outcome (fewer API calls, instant screens, works offline), not what the owner built or is building. Fewer lines are fine.
- Lesson: don't open WIP bullets with "Leading/Designed/Architected"; lead with the user or system outcome, and never claim measured production numbers.

## pending — 2026-12-20 — no soft contribution verbs ("Contributed to", "Helped build")
- Correction: owner rejected both "Contributed to a SwiftUI design system" and "Helped build Jio's design system" as weak/wrong.
- Lesson: when the exact role on shared work is unclear, don't pick a verb. Lead with the measurable outcome already in the config (e.g. pod size -50%, UI bugs -40%) and the scale, and ask the owner for their real role before adding a verb.

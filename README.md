# Urine colour card (v0.1)

A phone web app for estimating urine osmolality at the bedside. The reader matches a urine sample against photographed swatches, enters blood results (and, when needed, urine sodium, volume status, diuretics and kidney failure), and sees where the results sit on a grid of effective serum osmolality against urine colour band, with a suggested pattern, tests to send and safety prompts.

**For research use only. Not for clinical decisions.** Laboratory results remain the reference.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, logic and text. Edit this to change anything. |
| `img/s01.png` … `img/s12.png` | The 12 swatch photos, in card order (see below). |
| `README.md` | This file. |

There is no server or database. Saved readings stay in the browser on the device that saved them, until exported (Download as CSV / Copy as CSV) or cleared.

## Swatches

| Swatch | Sample | Lab osmolality (mOsm/kg) | Band |
|---|---|---|---|
| 1 | C5 | 20 | Under 100 |
| 2 | E5 | 64 | Under 100 |
| 3 | E3 | 93 | Under 100 |
| 4 | C4 | 39 | Under 100 |
| 5 | C3 | 74 | Under 100 |
| 6 | D5 | 90 | Under 100 |
| 7 | D4 | 95 | Under 100 |
| 8 | H4 | 432 | 300–599 |
| 9 | A5 | 383 | 300–599 |
| 10 | A4 | 483 | 300–599 |
| 11 | A2 | 610 | 600 and above |
| 12 | A1 | 637 | 600 and above |

Swatches are ordered from palest to most yellow by calibrated b*. E5, E3 and H4 were cropped from phone photos and adjusted to their calibrated L\*a\*b\* values. Urine of 100–299 mOsm/kg has no swatches by design; readers choose "No close match" and the app asks for a lab urine osmolality.

## Putting it on GitHub Pages

1. Create a free GitHub account and a new repository (for example `urine-colour-card`).
2. Upload everything in this folder, keeping the `img` folder as it is.
3. In the repository, open **Settings → Pages**, set the source to the `main` branch and the root folder, and save.
4. After a minute or two the app is live at `https://<your-username>.github.io/urine-colour-card/`.

## Updating it

- **Small text changes:** on GitHub, open `index.html`, click the pencil icon, edit, and commit. The site updates within a couple of minutes. Every version is kept in the history.
- **Bigger changes:** ask Claude in the project chat, then upload the new `index.html` in place of the old one (or connect the repository so Claude can push the change).
- Keep this folder as the single master copy so the claude.ai and GitHub versions don't drift apart. The same `index.html` works in both places.
- If you change the swatches, update `card_version` (the `VERSION` line near the top of the script) so saved readings show which card was used.

## Sources

Spasovski G, et al. Clinical practice guideline on diagnosis and treatment of hyponatraemia. Eur J Endocrinol 2014;170(3):G1–G47 (joint guideline of the European Society of Endocrinology, European Society of Intensive Care Medicine and European Renal Association – European Renal Best Practice).

The medicines list, tests panel and cause lists were also informed by a local trust guideline that is due for update; check them against the current version before wider use.

## Before wider use

- Clinical sign-off of all pattern wording (in particular the AVP fluids advice and severe-symptom messages).
- Clinical Safety Officer review (DCB0129 / DCB0160) and MHRA medical-device qualification check.
- R&D / data governance approval for how readings are stored.
- Validation of the card in real patient samples, and a check that swatches look consistent across phones.

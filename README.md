# Khadija DXN: site files and hand-over guide

A free guide to the DXN products sold in Morocco, with WhatsApp buttons for Khadija (0690977524).
It comes in Arabic (the default), Darija and French. It is live at **https://khadija-dxn.github.io/**.

This folder holds everything the site needs. There is no build step, no library and no server code:
it is one web page plus its photos and fonts.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The whole site in one file: styles, page layout, every text in the three languages, the product data and the page code. |
| `img/` | One photo per product, named after the product's id (`rg.webp` for the product with id `rg`). |
| `fonts/` | `rakkas-arabic.woff2` sets the Arabic title and logo; `gloock-400-latin.woff2` sets the French title and logo. |
| `README.md` | This guide. |

## Try it on a computer

1. Open a terminal in this folder and run `python -m http.server 8000`.
2. Open http://localhost:8000 in a browser.
3. Open the browser console (F12). It should print `Self-check done: 60 products, 31 ingredients, 47 sources.`
   with no red errors. The self-check catches missing translations, broken study sources and wrong counts.
4. Look at it at phone size (375 px wide): most visitors use phones.

## Where things are inside index.html

Search the file for these names.

| What | Search for |
|---|---|
| Colours, fonts, layout | `<style>` at the top. Colours are named in `:root`: `--night` is the dark blue, `--maj` the violet, `--wa` the WhatsApp green. |
| Top bar, title card, footer | `<header class="scene">`, `<footer class="foot">` |
| How every text is written | `const T =`: each text is `T("French", "Arabic", "Darija")` |
| Study levels A, B, C | `const LV =` |
| Product categories | `const C =` |
| Interface texts (buttons, headings, footer, health notice) | `const U =` |
| Study sources (PubMed numbers) | `const R =` |
| Ingredients and what studies found | `const M =` |
| Benefit lines | `const B =` (per ingredient) and `const G =` (a first line for some products) |
| Products | `const P = [` |
| Page code | `function render`, `function filter` and the lines after them |
| Self-check | `// Self-check`, near the end |

### A product entry

```js
{ id: "rg", c: "gano", n: "DXN Reishi Gano (RG)", k: "HF001 HF034",
  p: T(...),   // pack size
  i: T(...),   // ingredients
  m: ["ganoderma"],  // ingredient keys from M: the benefits and studies come from there
  o: T(...),   // description
  u: U_CAPS }  // how to use: its own T(...) or a shared one (U_CAPS, U_TABS, U_POWDER, U_COFFEE, U_TEA, U_DILUTE)
```

- `id`: short, lowercase letters and digits. It is also the photo name (`img/<id>.webp`) and the share link (`#p-<id>`).
- `c`: a category key from `C`.
- `n`: the product name, the same in every language.
- `k`: DXN's product codes, separated by spaces. Cards show them as plain reference codes, not links.

## Common changes

- **Change a text**: search for a few of its words and edit all three languages inside the same `T(...)`.
- **Add a product**: copy an entry in `P`, give it a new `id`, and add its photo as `img/<id>.webp`
  (about 480 px on the long side, WebP, ideally under 30 KB). If you add eWorld codes, update the number in the
  self-check line `codes.size === 101`.
- **Remove a product**: delete its entry and its photo.
- **Change the WhatsApp number**: search for `212690977524` (the link form) and `0690977524` (the shown form)
  and replace every match.
- **Titles in Arabic**: the Rakkas font file holds only the Arabic letters and "DXN", with no vowel marks (harakat).
  If a title needs other characters, download Rakkas again from Google Fonts with those characters.

## Put changes online

The live site is the GitHub repository **khadija-dxn/khadija-dxn.github.io** (branch `main`), served by GitHub Pages.

- **Easiest**: on github.com, open the repository, choose *Add file → Upload files*, drop the changed files
  (usually `index.html`) and press *Commit changes*. The site updates about a minute later.
- **With git**: `git clone https://github.com/khadija-dxn/khadija-dxn.github.io`, change files, commit and push.
  The organization only accepts sign-in through the GitHub CLI (`gh auth login`).
- The repository always holds the latest live files: *Code → Download ZIP* gets them at any time.
- The old address (jomou3ag1ng.github.io/khadija-dxn) only forwards to the new one. Do not publish there.

## Rules to keep

- Keep the health notice in the footer (`U.disc`), the line "side effects may occur" (`U.fx`) and the
  "independent, unofficial guide" lines (`U.indep`, `U.indepShort`).
- The texts are written to persuade, but every claim must match the study it cites.
  Never say a product treats, cures or prevents a disease.
- No links to DXN's own websites, and no written DXN web addresses: visitors should contact Khadija.
  The only links are WhatsApp and the published studies. The self-check reports any link to a DXN site.
- Keep the three languages in step with each other. Arabic is the default language.
- Check the page at phone size, and check that the console self-check passes, before publishing.

## Message to start with another AI

> I'm attaching the files of my website (index.html, img/, fonts/, README.md). Read README.md first.
> It is a static one-page site in French, Arabic and Darija with no build step.
> Make this change: …
> Follow the "Rules to keep" in README.md, keep the three languages in step, and give me back the full updated files.

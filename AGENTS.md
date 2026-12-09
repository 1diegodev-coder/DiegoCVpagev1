# AGENTS.md — CV Website

Scope: this file applies only inside `/website`.

## Project Shape

Static multilingual CV site. No framework, no build step, no package manager.

Canonical files:
- `index.html` — English source of truth and default page.
- `pt-br/index.html`, `es/index.html`, `zh-cn/index.html` — localized mirrors.
- `styles.css` — shared visual system.
- `Diego_Suarez_CV.pdf` — English PDF served by download links.

Temporary review pages may exist as `review.html` and localized `*/review.html`.
Do not deploy them accidentally unless explicitly promoting review to live.

## Operating Rules

- State the plan before editing.
- Do exactly the requested website change. Flag unrelated improvements; do not make them.
- Confirm before deletes, file moves, or irreversible deployment actions.
- Do not add frameworks, bundlers, dependencies, generated asset pipelines, or tracking scripts.
- Preserve the static HTML/CSS/vanilla JS architecture.
- Prefer small, explicit edits over broad rewrites.
- Use `rg` for searching.

## Content Architecture

For live role sections, keep this structure consistent across languages:

```text
Mission
Ownership
Technical Scope
Key Achievements
Core Skills Used
```

If the English structure changes, mirror the same structure in every localized
page before considering the task complete.

## Multilingual Rules

English is the source of truth.

When changing content:
1. Update English first.
2. Mirror structure in `pt-br`, `es`, and `zh-cn`.
3. Translate only human-facing prose.
4. Preserve IDs, classes, script logic, file paths, standards, acronyms, company names, and product names.
5. Validate language switchers, `hreflang`, CV links, and relative paths.

Expected locale details:
- English: `html lang="en"`, assets from current directory.
- Portuguese: `html lang="pt-BR"`, shared assets via `../`.
- Spanish: `html lang="es"`, shared assets via `../`.
- Chinese: `html lang="zh-CN"`, shared assets via `../`.

Localized CV download text must make clear the PDF is English.

## Technical Terminology

Preserve these exactly unless the user explicitly changes them:

`BS EN 60204-1`, `BS EN 61508`, `BS 7671:2018`,
`BS EN ISO 13849-1`, `ISO`, `IEC`, `CE`, `UKCA`, `EMC`,
`WERS`, `AIM2`, `SAP`, `EPLAN`, `DFM`, `DFMEA`,
`ITER`, `JET`, `UKAEA`, `RACE`, `SVO`.

Preserve company and product names:

`UK Atomic Energy Authority`, `Fortress Technology Inc.`, `Sparc Systems`,
`Sorion Electronics`, `Jaguar Land Rover`, `Discovery Commercial`.

Use existing deployed localized terminology as precedent. Avoid mixed fragments
like partially translated company names or half-English phrases.

## Link And Asset Rules

- Root pages link `styles.css` and `Diego_Suarez_CV.pdf`.
- Localized folder pages link `../styles.css` and `../Diego_Suarez_CV.pdf`.
- If adding or renaming sections, update:
  - nav `href`
  - `data-jump`
  - the scroll-spy `ids` array
- If making major CSS changes, increment the stylesheet query version on all pages.

## Validation Checklist

Before final response after meaningful changes:

```bash
git status --short --branch
rg -n "TODO|FIXME|Selected Engineering|Mission|Ownership|Technical Scope|Key Achievements|Core Skills Used" .
python3 -m http.server 8767 --bind 127.0.0.1
```

Then verify locally:
- `/index.html`
- `/pt-br/`
- `/es/`
- `/zh-cn/`

Check:
- pages return `HTTP 200`
- language switchers point to matching pages
- CV links work from root and localized folders
- no obvious leftover English in localized pages, except preserved technical terms
- no horizontal overflow on desktop and mobile
- contact/download text is not duplicated awkwardly

## Deployment

Deploy only from the `website` Git repo.

Standard promotion from review to live:

```bash
cp review.html index.html
cp pt-br/review.html pt-br/index.html
cp es/review.html es/index.html
cp zh-cn/review.html zh-cn/index.html
```

Remove review pages only after confirmation.

Do not commit or push unless explicitly asked. When asked to commit, include only
website files relevant to the requested change.


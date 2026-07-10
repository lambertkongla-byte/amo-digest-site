# AMO & Quantum Gases — Weekly Digest (static site)

A permanent, auto-updating literature digest. The site is static files; each week is a
small JSON file. A scheduled job adds one JSON per week, and the host republishes.

## Files

```text
index.html          the site
data/index.json     manifest of all weeks, newest first
data/2026-W25.json  one file per week — the papers
```

## New site features

- The **digest week** dropdown is always visible in the header. It reads `data/index.json`.
- The paper list now has two independent filters:
  - **Publication status**: `Both`, `Published`, or `arXiv / unpublished`
  - **Subfield**: molecules, fermionic simulation, topology, BEC dynamics, etc.
- Status is read from the optional JSON field `"status"`. If absent, the site falls back to:
  - `"type": "journal"` → `published`
  - `"type": "arxiv"` → `unpublished`

## Preview locally

Browsers block loading `data/` when you double-click `index.html`. Run a tiny server:

```bash
cd amo-digest-site
python3 -m http.server
# open http://localhost:8000
```

## Deploy once

Any static host works. Easiest options:

- **GitHub Pages** — push these files, then enable Pages on the `main` branch.
- **Netlify / Cloudflare Pages** — connect the repo or drag in the folder.

## The weekly update loop

Each run, the scheduled job:

1. Sweeps arXiv (`cond-mat.quant-gas`, `physics.atom-ph`, quant-gas `quant-ph`) and journals
   such as PRL, Nature, Science, and Nature Physics.
2. Writes a new `data/YYYY-Www.json` in the same shape as `2026-W25.json`.
3. Prepends the week to `data/index.json` and bumps its `count`.
4. Commits the two files. The host sees the commit and republishes.

`index.html` does not need to change when a new week is added; it loads the newest week from the manifest.

## Journal access / UChicago account

Do **not** put your UChicago username, password, cookies, VPN session, or library tokens into this public static site.

A public GitHub Pages site cannot automatically use your institutional subscription to fetch PRL, Nature, Science, or Nature Physics full text for every visitor. The correct pattern is:

1. Store normal public metadata on the site: title, authors, venue, DOI/arXiv link, summary.
2. Link journal articles through DOI or, for your own access, through the UChicago proxy link generator.
3. Keep any PDFs in a private Drive/Zotero/local folder used by your update script, not in this public repo unless you have redistribution rights.
4. For visitors without UChicago access, show the abstract/metadata and external link only.

The current UChicago proxy prefix used in many proxified links is:

```text
http://proxy.uchicago.edu/login?url=
```

However, UChicago has announced that bookmarked links using this current EZproxy prefix will eventually need to be updated, with decommissioning anticipated in May 2027. Use the UChicago Library proxy link generator for persistent links instead of hard-coding this everywhere.

## Per-paper JSON shape

```json
{
  "title": "...",
  "authors": "...",
  "venue": "arXiv | PRL 136, 143401",
  "type": "arxiv | journal",
  "status": "unpublished | published",
  "id": "2606.14135",
  "link": "https://...",
  "sf": "molecules",
  "highlight": "lead",
  "detailed": true,
  "why": "...",
  "findings": "...",
  "motivation": "...",
  "method": "...",
  "topic": "..."
}
```

Subfield keys: `molecules, fermionic, topo, bec, rydberg, metrology, cavity, stats, disorder`.
Add new ones in the `SUBFIELDS` map in `index.html`.

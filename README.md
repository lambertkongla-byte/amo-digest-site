# AMO & Quantum Gases — Weekly Digest (static site)

A permanent, auto-updating literature digest. The site is static files; each week is a
small JSON file. A scheduled job adds one JSON per week, and the host republishes.

## Files

```
index.html          the site (loads the newest week, has an archive picker)
data/index.json     manifest of all weeks (newest first)
data/2026-W25.json  one file per week — the papers
```

## Preview locally

Browsers block loading `data/` when you double-click `index.html`. Run a tiny server:

```
cd amo-digest-site
python3 -m http.server
# open http://localhost:8000
```

## Deploy once (your part — pick one)

Any static host works. Easiest options:

- **GitHub Pages** — create a repo, push these files, enable Pages on the `main` branch.
- **Netlify / Cloudflare Pages** — drag the folder in, or connect the repo.

You create the account/repo and authorize it once (an assistant can't create accounts
or grant access on your behalf). After that the update loop is hands-off.

## The weekly update loop

Each run, the scheduled job:

1. Sweeps arXiv (`cond-mat.quant-gas`, `physics.atom-ph`, quant-gas `quant-ph`) and the
   journals (PRL, Nature, Science, Nature Physics).
2. Writes a new `data/YYYY-Www.json` in the same shape as `2026-W25.json`.
3. Prepends the week to `data/index.json` and bumps its `count`.
4. Commits the two files. The host sees the commit and republishes.

`index.html` never changes — it always loads whatever is newest in the manifest.

### Journal full text

arXiv and PRL abstracts are fetched live. Nature / Science / Nature Physics are paywalled,
so drop each week's PDFs into the connected Google Drive folder; the job reads them there.
Papers without a retrieved abstract still appear, flagged, with a topic line and a link.

## Per-paper JSON shape

```json
{
  "title": "...", "authors": "...",
  "venue": "arXiv" | "PRL 136, 143401", "type": "arxiv" | "journal",
  "id": "2606.14135", "link": "https://...",
  "sf": "molecules",              // subfield key (see index.html SUBFIELDS)
  "highlight": "lead" | true,      // omit for normal rows
  "detailed": true,                // true → findings/motivation/method; false → topic
  "why": "...",                    // highlight blurb
  "findings": "...", "motivation": "...", "method": "...",
  "topic": "..."                   // used when detailed = false
}
```

Subfield keys: `molecules, fermionic, topo, bec, rydberg, metrology, cavity, stats, disorder`.
Add new ones in the `SUBFIELDS` map in `index.html`.

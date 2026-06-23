# CPK Production Planner

> Paste a commissary kitchen's daily order report and get back every production sheet, instantly, entirely in the browser.

**Result:** Replaced a hand-built 39-tab spreadsheet for a central kitchen serving 36 campus locations.
**Stack:** Vanilla JavaScript, HTML, CSS (no framework, no backend)
**Live tool:** https://pranavkaja.vercel.app/projects/cpk-production

## The problem

A central production kitchen (UMass Dining) planned every day's output by hand in a 39-tab spreadsheet: order recap in, make lists out, copied and reconciled across stations. Slow, easy to get wrong, and one person's job to babysit.

## Approach

Turn the toil into a tool anyone can use.

- Parses the day's Orders Recap (each line is one cafe ordering N of an item) and pivots it into per-station production sheets.
- Generates the DC and Retail make lists, plus bread, prep, fruit, packout, and stickers, across 36 locations.
- Runs entirely client-side. Nothing is uploaded or sent anywhere, so it works offline and keeps the data private.

## Results

- One paste replaces a 39-tab manual spreadsheet workflow.
- Make lists and per-station pick sheets in seconds instead of by hand.
- Used as the live, interactive piece on my portfolio. Try it with the bundled sample.

## Run it

It's a static site, no build step.

```bash
git clone https://github.com/PranavKaja/cpk-production-planner.git
cd cpk-production-planner
# open index.html in a browser, or:
python -m http.server 8000
```

## Notes

Sample data is anonymized. Built for the Worcester central production kitchen workflow.

---
Part of my [portfolio](https://pranavkaja.vercel.app). Built by Pranav Kaja.

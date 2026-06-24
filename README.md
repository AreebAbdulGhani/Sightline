# Sightline

**An AI design coach for Adobe Express that predicts how your design will perform, tells you why, and fixes it on the canvas — before you post.**

This repository hosts the Sightline product-proposal landing page, a single static `index.html` served via GitHub Pages.

## The idea

Express is great at the *making*. It says almost nothing about the *performing*. Most Express users — small business owners, solo marketers, creators — have no honest way to answer the one question that matters: will it actually work? Sightline closes that gap with a loop: **look, understand, fix, prove.**

1. **Set the intent** — pick a goal (stop the scroll, drive a click, build brand recognition) and the platform.
2. **Read the page** — pull the real elements off the canvas and render it the way a viewer sees it.
3. **Analyze in one pass** — an attention heat map, a Resonance Score out of 100, and a ranked list of issues, each tied to an element.
4. **Fix, on your canvas** — one-click fixes through the document APIs. You approve every change.
5. **Prove the fix** — the score recalculates and you see the before and after.

Three things make it different — and they only matter because they come together: it **closes the loop**, it's **tuned to your goal and platform**, and it tells you **before you post**.

## Under the hood

Built deeply on the Express add-on platform: document APIs for read/write, a self-hosted visual attention model, a multimodal model for element-bound issues, a platform rules layer, deterministic local checks, and a controlled fix agent that re-renders and re-scores.

## Status

Solo founder / early stage. First public version scoped to ship **~2 months from funding**.

## View it

Once GitHub Pages is enabled (Settings → Pages → Deploy from branch → `main` / root), the page is live at:

```
https://areebabdulghani.github.io/Sightline/
```

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

Adobe Fund for Design · Product Proposal / AI Guidance · June 2026
Prepared by [Areeb Abdul Ghani](https://github.com/AreebAbdulGhani)

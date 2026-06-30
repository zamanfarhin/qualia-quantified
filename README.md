# Qualia Quantified

**Do language number systems shape numerical cognition?**

UC San Diego, Neural Data Science (COGS 138) — final project. Author: Farhin Zaman.

## Research question

Does the structural transparency of a language's number system predict
cognitive performance on place-value tasks, arithmetic reaction time,
naming latency, and number-line estimation? This project operationalizes
"transparency" as a 0-10 index based on morphological regularity (e.g.
Chinese builds numbers compositionally — "ten-one" for eleven — while
English produces opaque forms like "eleven" and "twelve" before settling
into the teens), and tests whether more transparent number systems are
associated with stronger numerical cognition across languages, plus
whether multilingual speakers show task-dependent performance shifts
depending on which language they were taught math in.

## Approach

- **Datasets**: WALS (World Atlas of Language Structures) Feature 131A
  numeral base typology across 25 languages, cross-referenced with
  behavioral data on place-value accuracy, arithmetic reaction time,
  naming latency, and number-line estimation error.
- **Methods**: correlation analysis (Pearson) between Transparency Index
  and each cognitive metric, opaque-vs-transparent group t-tests,
  hierarchical clustering of languages by cognitive profile, with
  language family controlled for.
- **Key finding**: Transparency Index correlated strongly with all four
  cognitive metrics across 20 languages (|r| > 0.85, statistically
  significant), robust to outlier checks.

## Files

- `FinalProject-QualiaQuantified.ipynb` — full analysis notebook (data
  cleaning, statistical tests, visualizations, discussion)
- `FinalProject-QualiaQuantified.html` — static rendered export, viewable
  without running Jupyter

## Running it

```
jupyter notebook FinalProject-QualiaQuantified.ipynb
```

Or just open the `.html` file directly in a browser for a static view of
all outputs and figures.

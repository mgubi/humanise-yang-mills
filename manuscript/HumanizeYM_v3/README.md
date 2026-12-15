# Monograph project

Start with [the master blueprint](BLUEPRINT.md). Its chapter specifications, shared notation and source packets are intended to let a writer work on one chapter without rereading the other manuscripts.

The supplied sources are preserved unchanged. Work in this directory is an editorial and mathematical reconstruction of those sources, not an independent certification of their full existence theorem. The chapter audits distinguish checked arguments, imported standard results, and source-specific obligations still to be matched.

## Working files

- `BLUEPRINT.md`: reading order, page allocation, dependencies and writing assignments.
- `PROGRESS.md`: current drafting status and precise continuation priorities.
- `blueprint/editorial-contract.md`: mathematical and editorial rules for every writer.
- `blueprint/notation.md`: shared symbols and source-to-book translation.
- `blueprint/foundations-chapters.md`, `uv-chapters.md`, `continuum-chapters.md`: detailed chapter specifications and bounded reading packets.
- `blueprint/*-audit.md`: source comparisons and unresolved hypothesis matching.
- `blueprint/source-index.json` and `source-index.md`: all headings and labels in 312 supplied LaTeX files, with snapshot line numbers and file hashes in the JSON.
- `blueprint/scott-trish-comparison.md`: comparison locating the substantive differences between the two similar manuscripts.
- `chapters/`: book text and included proof fragments.
- `figures/`: editable TikZ illustrations, each included from the chapter that discusses it.
- `audit/`: chapter-specific source checks and independent mathematical reviews.
- `monograph.tex`, `preamble.tex`, `references.bib`: standalone LaTeX build.

Find a source assertion without reading the entire manuscript:

```sh
python3 Output/tools/source_excerpt.py prop:restart-actual-closure --context 180
```

From this directory, build the book with:

```sh
python3 tools/check_draft.py
python3 tools/collect_references.py
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build monograph.tex
```

The current draft PDF is copied to `monograph.pdf`. Build logs and rendered review images stay in `build/`. The current source covers all nineteen planned chapters, including the current-transfer and arbitrary-radius estimates. Appendix A states the original joint existence theorem and gives its realization by a generalized free field. The illustrated PDF is 315 pages. Its linked list of figures is on page xi. Pages i–ii state the main theorem and point to the proofs of its parts. Chapter 19 records the construction hypotheses and the additional inputs for the operator product expansion and the trace law.

## Four-booklet reading edition

The four PDFs in [booklets/](booklets/) cover Chapters 1–5 (lattice fields and Gaussian blocking), 6–9 (the nonlinear step), 10–13 (the continuum limits and local fields), and 14–19 (reconstruction, the trace law, and operator products). Each has a local contents, bibliography and subject index, plus the manuscript's notation index. Chapters and numbered results keep their monograph numbers. Keep the four PDFs together under their supplied filenames to follow links across booklets in a PDF reader that supports local file links.

Run `python3 booklets/build.py` to rebuild the set with pdfLaTeX and BibTeX. The build reads the chapter sequence from `monograph.tex` and takes subject-index locators from `booklets/subjects.txt`.

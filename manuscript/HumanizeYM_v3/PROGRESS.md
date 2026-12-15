# Progress and review record

Updated 2 December 2026. The draft is **315 pages**, with all nineteen chapters, the generalized free-field example in Appendix A, eleven figures, a notation index and 45 cited references. Theorem 19.1 lists the hypotheses used to assemble the Wilson family. Each of the 33 marginal comments by Massimiliano Gubinelli now has an adjacent response describing the revision or the remaining mathematical question.

## Delivered files

- `monograph.pdf` and the four PDFs in `booklets/` contain the current annotated text.
- `monograph.tex`, `preamble.tex`, `chapters/`, `figures/`, `references.bib`: complete buildable LaTeX sources.
- `BLUEPRINT.md` and `blueprint/`: chapter/section instructions, bounded source packets, dependencies, shared notation, source translations and literature policy.
- `audit/`: source matching, corrections and independent focused reviews.

## Final mathematical integration

Chapters 4–9 develop the actual predictor, Gaussian/Hessian estimates, large-field bounds, local matching and nonlinear step. Chapter10 chooses one common schedule and proves fixed-scale convergence. Chapter11 supplies equation calibration, restarted histories, common polynomial extraction, comparisons for an arbitrary fixed number of insertions, replicated estimates and uniform differences.

Chapters 12–16 develop the fixed-volume limit, continuum quotient, bounded real approximations, local cluster replacement, Ward identities, rotations, phases and reconstruction. The grouped lattice product argument appears in Chapter 13. Equation (13.26) converts incidence at an insertion to a sum at a lattice site. Applying this bound when insertions merge requires Assumption 13.8. Chapter 18 uses that assumption for the phase-uniform finite-order operator product expansion. The distributional extension across the diagonals has a separate proof.

Chapter 17 derives equation (17.25) by differentiating the full density on the globally small-field chart. Applying its regular terms in a protected neighborhood with arbitrary exterior field requires Assumption 17.3. The trace corollary in Chapter 19 cites this assumption. Lemma 5.3 supplies the change of block tree near the flat field used in the current calculation.

Chapter19 assembles the construction and states the trace law separately to show which extra estimates it uses. No mass gap, unique phase, unique volume limit, block-choice independence, infinite OPE convergence or canonical positive contact hierarchy is claimed.

## Verification

The master and its inputs comprise 51 TeX files. All chapter fragments are included, all explicit cross-references resolve, and all labels are unique. The PDF builds with all citations resolved and no overfull boxes. At first-draft delivery the PDF was rendered and inspected, including every newly written or changed region; unchanged regions were covered by the earlier recorded checkpoints. The final layout removes the nearly empty closing page of Chapter18.

The terminology revision covers all nineteen chapters, the reading guide and the notation index. The revised PDF builds without warnings. Selected pages, including the contents and revised section headings, were rendered and inspected.

Section 1.1 now defines the normalized matrix norm entrywise. Group distances and Wilson energies throughout the manuscript use this norm. The clover, frame and block-kernel normalizations were checked against the trace formula. Section 4.3 defines which fine plaquettes are counted and proves the quartic bound on their multiplicities. Chapters 5 and 6 refer to the summed frame estimate on each patch.

The illustrated edition adds eleven chapter figures. The list of figures and each in-text reference link to the illustrations.

## Continuing editorial work

Use `BLUEPRINT.md`, the relevant chapter packet and `blueprint/notation.md` before editing. Consult the chapter audit for source locations and the exact scope of its review. `tools/source_excerpt.py` retrieves named source assertions without rereading whole manuscripts. Historical fragment names can differ from their chapter placement; follow the master's actual input graph.

Further work should focus on external expert review and any corrections it identifies, rather than treating a successful compilation as mathematical validation. For changes, run:

```sh
python3 tools/check_draft.py
python3 tools/collect_references.py
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build monograph.tex
```

Render and inspect changed pages, then copy the reviewed PDF to `monograph.pdf`. Keep the account-usage floor in any resumed work.

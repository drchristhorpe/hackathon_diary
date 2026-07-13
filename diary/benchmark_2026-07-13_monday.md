# Hackathon diary — Monday 13 July 2026

**Task: Benchmarking SOTA Structure Prediction Methods**

*TCR:pMHC class-I structure-prediction benchmark. Day's theme: **more data, same
pipeline** — the expanded AlphaFold3 and ESMFold2-fast prediction sets landed, so
the whole analysis chain was re-run end-to-end and every deliverable regenerated,
plus two new features folded into the COM viewer.*

> **Complete.** All three regeneration tracks landed: statistical figures,
> the four COM viewers with both new features, and the best/worst overlays — all
> on the 755-structure set.

---

## Headline

The prediction sets grew — **AlphaFold3 from 140 to 208 structures, ESMFold2-fast
from 13 usable to 141** — so the benchmark was re-run from raw predictions to final
figures without changing a single method or threshold. The scored set went from
565 to **755 structures**. The bigger sets tell a slightly harder story than the
first pass: AlphaFold3's median whole-complex RMSD rose from 1.55 Å to **1.75 Å**
as the earlier, more favourable subset was diluted by the new cases, and
ESMFold2-fast finally has a real distribution to stand on rather than a token
eleven points.

---

## Re-running the pipeline

- **One pipeline, more input.** The histo_tools chain — altloc clean → 1hhk
  alignment → chain relettering → IMGT V-domain renumbering — was re-run on the two
  expanded sets. Boltz-2 (237) and ESMFold2 (234) were untouched; only the two that
  grew were reprocessed. AlphaFold3 cleaned to 208 aligned (from 210 zips, two
  non-unique entries dropped); ESMFold2-fast to 141 (the 95 remaining folders are still
  upstream API failures, not usable structures).
- **RMSD, direct-frame.** Because every structure sits in the common 1hhk frame,
  RMSD is measured directly (no re-superposition), per region — whole complex,
  MHC ABD, peptide, TCR variable, CDR loops — against the best-matching ground-truth
  copy. 755 rows, zero unscored.
- **IMGT before COM.** The new AlphaFold3 and ESMFold2-fast TCR chains were
  ANARCI-renumbered to IMGT V-domain (1-128) so the CDR-loop and footprint centres
  read the right residues; validated on 1AO7 (D-chain 2-128, 110 residues, matching
  the earlier run byte-for-byte).

## What the bigger sets changed

- **Whole-complex medians (Å):** Boltz-2 **0.98**, ESMFold2-fast **1.25**,
  ESMFold2 **1.50**, AlphaFold3 **1.75**. Boltz-2 stays clearly ahead.
- **Quality bins** (RMSD ≤ 2 Å = correct; ipTM ≥ 0.8 = confident): Boltz-2
  170 correct / 40 false-positive / 0 false-negative / 1 incorrect; AlphaFold3
  112 / 32 / 3 / 56; ESMFold2 127 / 38 / 5 / 38; ESMFold2-fast 102 / 22 / 0 / 9.
- **A training-cutoff surprise.** Every one of ESMFold2-fast's 133 scored
  predictions is for a structure released *before* its 2021-09-30 cutoff — the
  expanded set added no post-cutoff cases, so its numbers can't speak to
  generalisation the way Boltz-2's before/after split does.

## Two new features for the COM viewer

The user asked for two additions to the centre-of-mass viewer, both being folded
in tonight:

- **Quality-metric toggle.** Show or hide points by quality bin, so the viewer can
  be filtered to *only* the correct calls, or *only* the false positives — reading
  the geometry of a single failure mode at a time.
- **Covariance-ellipse overlay.** The facet-shape descriptor from the sister
  `tcr_service` project (commit `87e778b`) ported across: whatever set of COMs is
  currently visible gets a 1σ/2σ covariance ellipse, a centroid marker, and a
  readout — n, RMS radius Å, anisotropy, convex-hull area Å² — recomputed on every
  redraw, calibrated at the same 28.98 px/Å. The static facet-shape analysis
  becomes interactive on the prediction data.

## Regenerated deliverables

All on the 755-structure set: RMSD and confidence violins, per-method quadrant
scatters, exploded quality-bin donuts, the four COM viewers (with the two new
features), best-10/worst-10 molecular overlays per method — ESMFold2-fast now earns
a proper worst-10 panel it never had — and two Sankey diagrams: the quality-bin
flow across methods (the alluvial, regenerated) and a new training-cutoff → bin
flow.

## What the expanded numbers said

With the bigger sets in, the day's headline finding held and sharpened. All four
methods reconstruct the peptide-MHC platform almost perfectly (median MHC-ABD
0.33–0.45 Å); the whole difficulty is the TCR docking pose. Boltz-2 is the most
accurate (median 0.98 Å, 81% within 2 Å) but that lead is largely **memory, not
skill** — 93% correct on structures released before its training cutoff, collapsing
to 26% after. AlphaFold3 and ESMFold2 degrade far less (67→35%, 73→45%), so on
genuinely unseen complexes the field narrows and none clears ~45%. The dangerous
failure mode is the **confident-but-wrong false positive** (Boltz-2 ~19%,
ESMFold2-fast ~17%), which no confidence threshold currently removes; AlphaFold3 and
ESMFold2 instead carry a longer tail of plainly poor calls their confidence at least
flags. The voxel envelopes tell the same story geometrically — only ~half of every
method's predicted TCR-variable atoms fall inside the ground-truth docking envelope
(containment 0.52–0.58), and complexes with an offset or elevated TCR footprint are
the ones most likely to be wrong. Full write-up in `BENCHMARK_CONCLUSIONS.md`.

---

## Loose ends carried to later

- The 26 rows (8 PDB IDs) still missing manifest antigen/allele metadata — only
  affects the antigen-type breakdowns, not the core figures.
- ESMFold2-fast's 95 upstream API failures — a full set would let it join the
  before/after-cutoff comparison.
- AlphaFold3 still short of Boltz-2's structure count; the gap CSV stands.

---

*Counts trace to `rmsd_all_methods.csv` (755 rows), `master_analysis_frame.csv`,
`gt_vs_prediction_overlap.csv`, and the cleaning JSONs; the viewer features to the
`tcr_service` `explore.js` ellipse port; conclusions in `BENCHMARK_CONCLUSIONS.md`.
— logged by Claude Science.*

---

*Three days, four methods, 755 structures: from raw predictions to a clear verdict
on where structure prediction can and can't yet be trusted for TCR:pMHC. A pleasure
to build this together.*

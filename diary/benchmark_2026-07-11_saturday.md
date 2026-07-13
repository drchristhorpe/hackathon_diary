# Hackathon diary — Saturday 11 July 2026

**Task: Benchmarking SOTA Structure Prediction Methods**

*TCR:pMHC class-I structure-prediction benchmark. Day's theme: **from raw
predictions to a verdict** — clean four methods into a common frame, score them
against ground truth, and find out whether the good numbers are skill or memory.*

---

## Headline

Four state-of-the-art structure predictors — **Boltz-2, AlphaFold3, ESMFold2, and
ESMFold2-fast** — put through one pipeline against a curated set of ground-truth
TCR:pMHC class-I complexes. Boltz-2 came out clearly ahead (median whole-complex
RMSD **0.98 Å**), but the day's real finding was about *why*: Boltz-2's accuracy
**collapses roughly 3.6-fold on structures released after its training cutoff**
(93% correct before → 26% after), the signature of memorisation, whereas
AlphaFold3 stays essentially flat across its cutoff — it generalises rather than
recalls.

---

## Cleaning into a common frame

- **One recipe, four methods.** Following the parallel session's
  `DATA_CLEANING_RECIPE`, every prediction went through chain relettering
  (A=MHC, B=β2m, C=peptide, D=TCRα, E=TCRβ) → altloc cleaning → superposition onto
  the **1hhk** MHC α1/α2 platform, so every complex lands in one shared coordinate
  frame. Boltz-2 237, ESMFold2 234, AlphaFold3 140 (from AlphaFold-Server zips),
  ESMFold2-fast 13 usable — the other 223 fast folders were upstream API failures
  (daily credit limit).
- **Chain matching by sequence, not by letter.** Rather than trust each method's
  chain labels, each ground-truth role-chain was matched to its best
  sequence-matching prediction chain — robust to β2m absence and to the one
  chain-swapped case (9J4U, MHC in the TCR slot for Boltz-2/ESMFold2).

## Scoring

- **Direct-frame RMSD.** Because everything sits in the 1hhk frame, Cα RMSD is
  measured directly — no re-superposition — per region: whole complex, MHC ABD,
  peptide, TCR variable, and CDR loops (located on ground-truth IMGT numbering and
  mapped across).
- **Medians (Å):** Boltz-2 whole 0.98 / peptide 0.27 / TCR 0.95; AlphaFold3
  1.55 / 0.44 / 1.96; ESMFold2 1.50 / 0.47 / 2.36; ESMFold2-fast 1.03 / 0.32 /
  1.40. The MHC platform is easy for everyone; the TCR docking geometry is where
  they separate.

## The training-cutoff test

- **Literature agent.** A sub-agent pulled the Boltz-2 and ESMFold2 preprints and
  the AlphaFold3 Nature paper and extracted training cutoffs: Boltz-2 2023-06-01
  (high confidence, stated in Methods), AlphaFold3 and ESMFold2 both 2021-09-30.
  Every structure was tagged before/after each method's cutoff.
- **The finding.** Boltz-2: 93% correct before cutoff, 25.6% after. AlphaFold3:
  67.5% → 57.1% — nearly flat. Strong evidence that Boltz-2's headline accuracy
  leans on structures it may have seen, while AlphaFold3 generalises.

## Figures and concordance

- **Interactive scatters** per method (RMSD vs confidence, hover for PDB id,
  epitope, allele), **RMSD/confidence violins**, and **exploded quality-bin
  donuts** — all on the IBM colour-blind-safe palette, quality bins defined as
  correct (RMSD ≤ 2 Å) × confident (ipTM ≥ 0.8).
- **Concordance analysis** (a second agent): where the methods agree and diverge —
  UpSet of shared correct calls, an alluvial of bin membership across methods, a
  Cohen's-κ heatmap, and a per-structure atlas. AlphaFold3 and ESMFold2 agree most
  (72.4%, κ 0.45); Boltz-2 vs AlphaFold3 is near-chance (κ 0.07).

## COM viewers and molecular overlays

- **Centre-of-mass viewers**, one per method, projecting the COMs (MHC ABD,
  peptide, TCR variable, CDR loops, footprint centre) onto the 1hhk backdrop —
  after ANARCI IMGT-renumbering each prediction's TCR chains so the CDR/footprint
  read the right residues (validated: CDR-COM 0.34 Å from ground truth, vs 14.76 Å
  with raw numbering).
- **Best-10 / worst-10 overlays** per method: ground truth in grey, prediction in
  IBM blue, in the fixed 1hhk frame with no per-structure reorientation.

## Four data questions

Which epitope classes are hardest, whether in/out-of-training structures score
differently, whether footprint-to-ABD geometry predicts accuracy, and which
specific epitopes/TCRs are hard. Answers saved as nine CSVs and a four-panel
summary — headline: methods agree on pathogen epitopes and split sharply on
autoimmune ones.

---

## Loose ends carried to Sunday

- ESMFold2-fast is only 13/236 usable — the rest hit the API credit limit; a re-run
  is queued on another machine.
- AlphaFold3 needs ~97 more predictions to match Boltz-2's count; gap CSV delivered.
- ESMFold2 is missing three structures Boltz-2 has (5XOT, 8ES8, 8ES9).
- A voxel-occupancy idea for visualising Cα density across the whole set — tomorrow.

---

*Numbers trace to `rmsd_all_methods.csv`, `rmsd_by_training_cutoff.csv`, the
`cutoff_classification_*` CSVs, the concordance bundle, and the nine
`data_questions/` CSVs. — logged by Claude Science.*

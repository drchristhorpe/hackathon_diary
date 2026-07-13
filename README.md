# Hackathon diary — TCR:pMHC structural immunology

A day-by-day record of a Claude Science hackathon week (7–13 July 2026) building a
curated TCR:pMHC class-I structural dataset, answering a set of footprint and
cross-reactivity questions, and standing up an accompanying website. Two projects
ran in parallel and both are logged here:

- **Main project** — TCR:pMHC footprint & cross-reactivity analysis (`diary/2026-*.md`)
- **Sister project** — benchmarking SOTA structure-prediction methods against the
  curated ground truth (`diary/benchmark_2026-*.md`)

## Daily summaries

| Date | Day | Summary |
|------|-----|---------|
| 2026-07-07 | Tue | Brought the reusable `histo_tools` toolchain up to working order — the single-purpose, installable building blocks the pipeline runs on. *(On family holiday in Cornwall.)* |
| 2026-07-08 | Wed | Ran the core pipeline end to end — from a list of PDB IDs to a fetched, chain-annotated, relettered, aligned and IMGT-numbered coordinate set. *(On family holiday in Cornwall.)* |
| 2026-07-09 | Thu | Turned the clean coordinate set into a measured one — interaction maps, centres of mass, and shared-composition cross-tabulations for every structure. *(On family holiday in Cornwall.)* |
| 2026-07-10 | Fri | Built an interactive canvas COM viewer over the 1hhk antigen-binding domain, replacing static PyMOL projections. *(Family holiday in Cornwall; driving home for much of the day.)* |
| 2026-07-11 | Sat | Answered all five research questions and began the website — footprint is TCR-intrinsic, germline-organised, and cross-reactivity is read on the surface, not by moving the footprint. |
| 2026-07-12 | Sun | Added a facet-shape descriptor — density, dispersion and 2D hull for whole slices of the footprint data — and folded it into the COM viewer as an overlay. *(At the Goodwood Festival of Speed.)* |
| 2026-07-13 | Mon | Added Q6 (α/β chain dependence) and Q7 (named-TCR placement), reproduced McMaster Fig 4B, regenerated residue-level contacts, and built out the `tcr_service` website. *(Two-hour lab meeting.)* |

## Sister project — structure-prediction benchmark

| Date | Day | Summary |
|------|-----|---------|
| 2026-07-11 | Sat | Cleaned four predictors (Boltz-2, AlphaFold3, ESMFold2, ESMFold2-fast) into the 1hhk frame and scored them — Boltz-2 leads (0.98 Å median) but collapses across its training cutoff (93%→26%), the signature of memorisation. |
| 2026-07-12 | Sun | Voxelised Cα occupancy on the shared frame — methods rebuild the pMHC platform tightly, but ~half of every method's TCR-variable voxels fall outside the ground-truth docking envelope. |
| 2026-07-13 | Mon | Re-ran the whole chain on expanded sets (755 scored structures) and added quality-metric and covariance-overlay features to the COM viewer. |

---

*Diary entries were written by Claude Science over the course of the hackathon.*

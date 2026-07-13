# Hackathon diary — Sunday 12 July 2026

**Task: Benchmarking SOTA Structure Prediction Methods**

*TCR:pMHC class-I structure-prediction benchmark. Day's theme: **occupancy, not
just error** — a voxel map of where every Cα actually sits, for the ground truth
and for each method, so the docking envelope can be compared as a shape.*

---

## Headline

A move from per-structure RMSD to a population picture: the **Cα occupancy of the
whole set, voxelised** on the shared 1hhk frame. For 214 ground-truth complexes
and each method's predictions, every Cα is dropped into a 1 Å grid and the
frequency of occupancy is mapped across five regions. The comparison is stark —
methods reproduce the anchored pMHC platform tightly, but **about half of every
method's predicted TCR-variable voxels fall outside the ground-truth docking
envelope**.

---

## Building the box

- **Based on histofyi/voxels.** The reference pipeline (generate → process voxel
  sets) was adopted for consistency, then the box was extended upward to capture
  the full complex: MHC antigen-binding domain (residues 1-180), peptide, and the
  TCR variable domains, ignoring β2m and MHC α3.
- **Iterated to fit.** Grown until it captured all Cα of one TCR, then padded 5 Å
  on the upper bound → final box **56 × 72 × 54**, 228,855 voxels. One real
  outlier (9NDS, an α1 that hangs below the platform) excluded, per the "exclude
  real outliers for now" call.

## Five occupancy maps

Per the brief: **antigen-binding domain, peptide, TCR α+β variable (combined), TCR
α+β variable only, and the CDR loops only** (IMGT CDR1 27-38 / CDR2 56-65 /
CDR3 105-117). One structure per PDB ID. A dedup key of (chain, residue) fixed a
TCR-map halving bug where IMGT numbering collided across the D and E chains.

## Ground truth vs predictions

- **Applied to all four methods.** After the ground-truth maps, the same
  voxelisation was run on each method's predictions (Boltz-2, AlphaFold3, ESMFold2,
  ESMFold2-fast). 9J4U was excluded from Boltz-2/ESMFold2 (the chain-swap case, a
  spurious plume above the platform); AlphaFold3 and the fast set were unaffected.
- **Overlap metrics.** Jaccard, containment (fraction of predicted voxels inside
  the ground-truth envelope), and core-recall per region per method. Anchored
  regions are high (ABD containment 0.85-0.96, peptide 0.71-0.79); TCR and CDR
  containment drop to ~0.48-0.59 — the docking geometry spills outside the
  observed envelope. Boltz-2 has the best overlap throughout; AlphaFold3 is the
  most conservative (tightest envelope, high containment, low Jaccard).

## Getting the rendering right

- **Side-on, no rotation.** The maps are rendered in the aligned frame with no
  reorientation — the platform seen edge-on, which is where the docking-height
  information lives.
- **Faithful to the reference renderer.** After a couple of iterations (a
  cross-shaped seam artifact from screen-aligned cubes, briefly tried as spheres),
  the final render returned to the histofyi transparent-cube style: touching 1 Å
  cubes with **per-voxel transparency** (rare = see-through → conserved = solid) on
  the rainbow occupancy scale, with the grey MHC ABD cartoon behind as a structural
  reference.

---

## Loose ends carried to Monday

- The prediction maps were rendered in the earlier style; a faithful-renderer pass
  for them is optional and can wait until the sets are final.
- A shared absolute colour scale across methods (so green means the same count in
  the n=13 and n=236 maps) or a method-minus-ground-truth difference map — offered.
- The expanded AlphaFold3 and ESMFold2-fast sets are expected imminently, which
  will trigger a full re-run of the RMSD/figure deliverables.

---

*Numbers trace to `box_definition.json`, `gt_vs_prediction_overlap.csv`, the
`voxel_occupancy_maps`/`voxel_predictions_maps` bundles, and `render_voxels.py`.
— logged by Claude Science.*

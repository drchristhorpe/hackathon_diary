# Hackathon diary — Wednesday 8 July 2026

*TCR:pMHC class-I footprint & cross-reactivity project. Day's theme: **from a
list of PDB IDs to a clean, standardised, aligned dataset** — plus the tool
work that made it possible.*

---

## Headline

The core data pipeline ran end to end. Starting from a list of MHC class-I
ternary complexes, the day produced a fetched, chain-annotated, relettered,
aligned, altloc-cleaned coordinate set with a master annotation table behind it.
This is the day the raw PDB became *our* dataset.

---

## The pipeline, in order

Each step a `histo_tool`, each consuming the previous step's output:

1. **Fetch & scope.** Class-I structures pulled and filtered to human; single-chain
   constructs and non-classical HLA-E set aside into their own lists
   (`single_chain_constructs.json`, exclusions recorded, not deleted).
2. **Chain annotation.** `histo_hmm` assigned the MHC heavy chain, `histo_match`
   the allele, `histo_b2m_hmm` the β2-microglobulin; the peptide taken as the
   smallest chain; TCR α/β filled from the source metadata. Output as a table.
3. **Resolution/method backfill.** A background agent filled missing resolutions
   and methods from the PDBe API (catching the Cryo-EM structures), normalised to
   slugged values (`x_ray`, `cryo_em`).
4. **Relettering.** `histo_chain_relettering` → the standard scheme
   (A=MHC, B=β2m, C=peptide, D=TCRα, E=TCRβ), saved as `{pdb}_relabelled_{n}`.
5. **Alignment.** `histo_aligner` superposed everything onto the **1hhk frame** —
   the project invariant since histo.fyi began — with per-complex RMSDs added to
   the table.
6. **Altloc cleaning.** `histo_altloc_cleaner` split alternate conformers into
   individual files for analysis.

Alongside: a 300-dpi PyMOL overlay of all aligned complexes, an `EXCLUSIONS.md`
publication-style write-up, and the first IEDB peptide annotations.

---

## histo_tools work

Wednesday was also a tool-building day. Two packages were completed and their
behaviour pinned with real-fixture tests:

- **`histo_tcr_annotator`** (STCRpy-backed) — assigns TRAV/TRAJ/TRBV/TRBJ and the
  six CDR loops (CDR1/2/3 of both chains) from structure. This became the source
  of truth for the TCR gene/loop columns, replacing the weaker metadata calls.
- **`histo_tools`** meta-package — ties the toolchain together.
- A `histo_b2m_hmm` CLI fix (passing `training_stats` through to `save_models`)
  and the shared `run_tool.sh` invocation pattern (run from source via
  `python -m <module>.cli`) were settled here.

The house rule was reaffirmed in code: tools are self-contained and installable,
tested against committed structure fixtures, so they can drop straight into a
repo and be reused.

---

## Data conventions locked

- **Two-field HLA allele names** (protein level) are enough for structural work;
  `allele_full` dropped, and the choice recorded in `PROJECT_CONVENTIONS.md` for
  future non-genetics projects.
- Manual allele/annotation overrides captured with reasons (e.g. a rare-allele
  mismatch corrected to the common HLA-A\*02:01).

---

## Loose ends carried to Thursday

- Run the interaction (neighbours/contacts) and centre-of-mass analyses on the
  aligned set.
- Build the shared-composition tables (same peptide / HLA / TCR / CDR loops).
- Chase the unnamed TCRs through the literature.

---

*Numbers and steps here trace to the master table and the pipeline manifests;
tool state from the `histo_tools` repos. — logged by Claude Science.*

# MSH6 p.(Arg772Trp) — structural analysis of pathogenic missense variants in MutSα

Code, data and figures behind the ISBR Research Article *"Most pathogenic MSH6 missense
variants are buried: p.(Arg772Trp) in the conserved loop of MutSα"*
(A. A. Novikov, ITMO University, course *Structural Bioinformatics in the Aspect of
Medical Genetics*, 2026).

The manuscript and its supplementary information are in `manuscript/`.

## Question

Through which structural route do pathogenic MSH6 missense variants act, and how far does
structure reach towards the Lynch syndrome 5 phenotype? The main case is
NM_000179.3:c.2314C>T p.(Arg772Trp) (ClinVar VCV000089267), contrasted with
p.(Arg1076Cys).

## What was done

* 42 ClinVar pathogenic/likely pathogenic missense variants at 35 MSH6 residues
  (≥2 review stars, inside a PAE block, at least one linked PubMed record) were
  classified in PDB 2O8B as DNA / MSH2 / nucleotide contacts (heavy atoms ≤4.5 Å,
  solvent and other heteroatoms excluded), buried core (relative solvent accessibility
  <0.25, Shrake–Rupley, Tien 2013 maxima, MSH6 alone) or surface.
* The same classification was repeated in 2O8C–2O8F and 8AG6, and in 2GFU and 6OQM for
  the PWWP domain.
* Two controls: benign/likely benign ClinVar residues, and every MSH6 residue modelled
  in 2O8B.
* An AlphaFold 3 model of the MSH2–MSH6 complex was compared with the crystal interface
  under two contact definitions (heavy atoms ≤4.5 Å; Cβ, or Cα for glycine, ≤8 Å).
* p.(Arg772Trp) was followed through the six determinants of pathogenicity, together
  with the published functional data.

## Headline results

28 of the 34 variant residues resolved in 2O8B are buried (82.4%), against 7 of 17
benign residues (41.2%) and 458 of the other 896 modelled residues (51.1%). Arg772 is
buried (relSASA 0.07–0.11) inside the conserved loop 757–782, about 28 Å from DNA, and
ties the connector to the lever. Full numbers, statistics and their sources are in the
manuscript.

## Layout

```
analysis/         notebook.ipynb — recomputes the tables and figures, stored with its output
data/             result tables behind Tables 1–2 and S1–S7, the saved database answers and
                  the inputs collected by hand (both listed below)
figures/          the three figures; pymol/ holds the rendered panels and the PyMOL sessions
                  of the structure figure
manuscript/       PDFs, LaTeX sources, the markdown the LaTeX was generated from,
                  md2tex.py, and the figure files as included
alphafold3/       AlphaFold Server job request, five models, five confidence summaries,
                  and the AlphaFold DB monomer model with its PAE and AlphaMissense scores
structures/       PDB entries, downloaded on the first run — see structures/README.md
requirements.txt  Python packages; environment.yml adds PyMOL
```

## Reproducing

With Python 3.13:

```sh
python -m venv .venv
.venv\Scripts\activate            # Linux and macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analysis/notebook.ipynb
```

The notebook can also be opened in JupyterLab and run from top to bottom. It takes one
to two minutes; the first run downloads eight PDB entries (14 MB) into `structures/`. It rewrites
the result tables in `data/` and the figures in `figures/`, and its last cell compares
the recomputed numbers with the headline results above.

The panels of the structure figure are stored in `figures/pymol/`. Ray-tracing them
again needs PyMOL and `RENDER = True` in the first code cell, and takes about five minutes:

```sh
conda env create -f environment.yml
conda activate msh6-arg772trp
```

### Database requests

The notebook queries the public APIs of RCSB, gnomAD, ClinGen, Ensembl, the Human Protein Atlas and
GTEx and saves each answer in `data/`. The answers behind the results are in the repository, so a
normal run reads them and sends no request. With `REFRESH = True` in the first code cell, or when a
file is missing, the request is sent again. The databases change, so refreshed numbers may differ from
the ones above.

| Saved answer | Source | Accessed |
|---|---|---|
| `msh6_pdb_entries.json` | RCSB search, entries with UniProt P52701 | 22 December 2026 |
| `msh6_gnomad_clingen.json` | gnomAD API (v4), ClinGen gene validity and dosage | 22 December 2026, same values as on 21 December |
| `msh6_clinvar_from_gnomad.csv` | gnomAD API, ClinVar release of 11 October 2026 | 22 December 2026 |
| `msh6_ensembl_transcript.json` | Ensembl REST, exons and coding sequence of ENST00000234420.11 | 22 December 2026 |
| `msh6_vep_hpa.json` | Ensembl VEP, Human Protein Atlas release 25 | 22 December 2026, same values as on 21 December |
| `msh6_gtex_v8_tissue_medians.csv` | GTEx Portal API, GTEx v8 | 21 December 2026 |

Collected by hand:

| File | Source | Accessed |
|---|---|---|
| `msh6_variant_set.csv`, `clinvar_filter_steps.csv` | ClinVar selection made in the course homework (NCBI E-utilities) | 20 December 2026 |
| `gnomad_browser_ancestry.csv`, `msh6_constraint_v2_v4_flags.csv` | gnomAD browser, v4.1.2 and v2.1.1 | 21 December 2026 |
| `msh6_phenotype_rows.csv` | patient rows read from the cited papers | – |

All other files in `data/` are written by the notebook, except the two AlphaFold 3 tables described next.

### AlphaFold 3 comparison

`af3_vs_crystal_interface.csv` and `variants_af3_vs_crystal_msh2.csv` need the contact
probabilities and the PAE of model 0, which are not in git (see below). With
`fold_msh6_msh2_full_data_0.json` in `alphafold3/`, the notebook recomputes both tables and
saves the values it needs as `data/af3_interface_pairs.csv` and
`data/af3_max_contact_probability.csv`; later runs work from those two. Without any of these
files it shows the stored tables and checks only their crystal side.

## Not in this repository

* **PDB coordinate files** — public, downloaded by the notebook.
* **AlphaFold Server `full_data_*.json`** (five files, ~46 MB each) — these hold the
  full PAE and contact-probability matrices. They are too large for git; they come in
  the AlphaFold Server download for the job in `alphafold3/fold_msh6_msh2_job_request.json`
  and can be regenerated by resubmitting that request.
* **Course homework PDFs** and the papers read for the manuscript.

## Data sources

ClinVar (NCBI E-utilities, accessed 20 December 2026); gnomAD v4.1.2 and its ClinVar
copy (release 11 October 2026); Ensembl REST and VEP; PDB 2O8B–2O8F, 8AG6, 2GFU, 6OQM;
AlphaFold DB AF-P52701-F1 model version 6; AlphaFold Server (AlphaFold 3);
AlphaMissense; ClinGen gene validity and dosage sensitivity; GTEx v8; Human Protein
Atlas release 25; Human Phenotype Ontology (phenotype.hpoa, 9 December 2026).
Other databases were accessed on 21 December 2026 unless stated otherwise.

Use of the AlphaFold Server output is subject to `alphafold3/terms_of_use.md`.

## AI use

Claude (Anthropic) was helped the author write the analysis and figure code and was used to improve the grammar, punctuation, style of the text, to formate the references and also to format the article in LATEX.
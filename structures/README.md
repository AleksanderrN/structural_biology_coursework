# Structures

Coordinate files are not committed: they are public and fetched by accession.
`../analysis/notebook.ipynb` downloads the missing ones into this folder on its
first run.

| Accession | What it is |
|---|---|
| 2O8B | MutSα on G·T-mismatched DNA with ADP, X-ray 2.75 Å — the reference entry |
| 2O8C–2O8F | the same construct with other DNA substrates and nucleotide states |
| 8AG6 | full-length MutSα, cryo-EM 2.8 Å, refined from 2O8B |
| 2GFU, 6OQM | the MSH6 PWWP domain |

To fetch them by hand:

```sh
for id in 2O8B 2O8C 2O8D 2O8E 2O8F 8AG6 2GFU 6OQM; do
  curl -fL -o "$id.cif" "https://files.rcsb.org/download/$id.cif"
done
```

The AlphaFold DB monomer model AF-P52701-F1 (model version 6) and its PAE are in
`../alphafold3/`.

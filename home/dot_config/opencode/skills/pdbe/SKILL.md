---
name: PDBe
description: Query Protein Data Bank in Europe (PDBe) REST and Solr APIs for structure metadata, chains, ligands, assemblies, binding sites, validation, sequences and UniProt mappings. Use for any PDB/PDBe/mmCIF/structure/ligand/cryo-EM question — no authentication needed.
---

# PDBe

Direct HTTP access to PDBe. Public, unauthenticated, no MCP server required.
Use `curl` through the shell (or `webfetch` for JSON), pipe through `jq`.

Base URLs:

```
REST (v2)     https://www.ebi.ac.uk/pdbe/api/v2
Solr search   https://www.ebi.ac.uk/pdbe/search/pdb/select
OpenAPI spec  https://www.ebi.ac.uk/pdbe/api/v2/openapi.json
Search schema https://www.ebi.ac.uk/pdbe/static/files/search_schema.json
Coordinate    https://www.ebi.ac.uk/pdbe/entry-files/download/{pdb_id}.cif
```

197 REST paths exist; read `openapi.json` when you need one not listed here.

## Response conventions

- Top-level object is keyed by the lowercase PDB ID: `{"1cbs": [...]}` — use
  `jq -r '."1cbs"'` or `jq 'to_entries[0].value'`.
- `entity_id` is a **number**, not a chain ID. `.../domains/1cbs/1` works;
  `.../domains/1cbs/A` returns 422 (`string does not match regex ^[0-9]+$`).
- Missing data → HTTP 404 with `{"message":"Requested endpoint does not contain any data"}`
  (e.g. `modified_AA_or_NA` for an entry with no modified residues). Not an error.
- Coordinates are not returned inline; get URLs from `/pdb/entry/files/{id}`.
- Validation paths carry an `/entry/` segment:
  `/validation/summary_quality_scores/entry/{pdb_id}`. Dropping it gives
  `{"detail":"Not Found"}`, which is a routing miss, not missing data.
- `interface_residues` returns 404 for single-chain entries (no interfaces exist).

## Common REST recipes

```bash
B=https://www.ebi.ac.uk/pdbe/api/v2

curl -s $B/pdb/entry/summary/1cbs            # title, dates, method, entities, assemblies
curl -s $B/pdb/entry/experiment/1cbs         # R/Rfree, space group, resolution, temp
curl -s $B/pdb/entry/molecules/1cbs          # entities: name, type, source organism, UniProt
curl -s $B/pdb/entry/ligand_monomers/1cbs    # bound ligands: chem_comp_id, chain, residue
curl -s $B/pdb/entry/assembly/1cbs           # biological assemblies and composition
curl -s $B/pdb/entry/secondary_structure/1cbs
curl -s $B/pdb/entry/polymer_coverage/1cbs   # observed vs modelled residue ranges
curl -s $B/pdb/entry/domains/1cbs/1          # CATH/SCOP domains for entity 1
curl -s $B/pdb/entry/binding_sites/1cbs/1    # ligand binding sites for entity 1
curl -s $B/pdb/entry/uniprot_mapping/1cbs/1  # residue-level UniProt mapping
curl -s $B/pdb/entry/publications/1cbs
curl -s $B/pdb/entry/status/1cbs             # obsolete / replaced-by
curl -s $B/pdb/entry/files/1cbs              # download URLs (cif, pdb, SIFTS, validation)
curl -s $B/pdb/sequence/1cbs/A               # one-letter sequence for chain A
curl -s $B/pdb/entry/interface_residues/1cbs   # 404 when the entry has a single chain
curl -s $B/validation/summary_quality_scores/entry/6m0j
curl -s $B/validation/key_validation_stats/entry/6m0j
curl -s $B/validation/outliers/all/6m0j
curl -s $B/compound/similarity/REA           # compounds similar to a chemical component
curl -s $B/compound/substructures/REA
curl -s $B/uniprot/best_structures/P00698   # best PDB entries for a UniProt accession
curl -s $B/uniprot/ligands/P00698
curl -s $B/mappings/P00698                   # Pfam/CATH/SCOP/InterPro/GO for an accession
```

Typical drill-down: `summary` → `molecules` (get `entity_id` + UniProt) →
`ligand_monomers` / `binding_sites/{id}/{entity_id}` → coordinates via
`entry-files/download/{id}.cif`.

## Search (Solr)

Use search to find entries; use REST to describe one.

```bash
S="https://www.ebi.ac.uk/pdbe/search/pdb/select"
curl -s "$S?q=pdb_id:1cbs&wt=json"
curl -s "$S?q=molecule_name:%22Lysozyme%20C%22&fq=resolution:%5B0.0%20TO%201.2%5D&fl=pdb_id,title,resolution,deposition_date&sort=deposition_date%20desc&rows=5&wt=json"
```

Spaces and quotes must be percent-encoded (`%20`, `%22`). **Brackets in ranges must
be encoded as `%5B` and `%5D`** — `resolution:[0.0 TO 1.2]` sent raw returns an
empty body, not an error, which looks like "no results".

Parameters: `q`, `fq` (repeatable filter), `fl` (field list), `sort`
(`field asc|desc`), `rows`, `start`, `facet=true&facet.field=...`,
`group=true&group.field=...`.

### Two gotchas that produce silent zero results

1. **Field values are case-sensitive and exact.** `organism_scientific_name:"Homo sapiens"`
   → 164 778 hits; `"homo sapiens"` → 0. `molecule_name:Lysozyme` → 28;
   `molecule_name:"Lysozyme C"` → 1 644. A bare `molecule_name:lysozyme` matches
   only the exact token, not "Lysozyme C".
2. **For free-text, use the `text` copy field with wildcards**: `text:*lysozyme*`
   → 4 064 hits. Leading wildcards are expensive — always bound them with `fq`
   (resolution, organism, method) or `rows`.

`text:*term*` also matches abstracts and titles, so a search can return entries
that merely mention the term. Filter on `molecule_name`, `bound_compound_name`
or `uniprot_accession` when you mean the molecule itself.

### Useful fields

`pdb_id`, `title`, `resolution`, `experimental_method`, `deposition_date`,
`release_date`, `organism_scientific_name`, `molecule_name`,
`all_molecule_names`, `molecule_type`, `compound_name`, `bound_compound_name`,
`uniprot_accession`, `pfam_accession`, `go_id`, `spacegroup`, `r_factor`,
`r_free`, `assembly_type`, `assembly_composition`, `number_of_bound_molecules`.

`experimental_method` values: `X-ray diffraction`, `Electron Microscopy`,
`Solution NMR`. Ranges work as `resolution:[0.0 TO 2.0]`.

## Worked examples

Newest human lysozyme structures at ≤ 1.5 Å:

```bash
curl -s "https://www.ebi.ac.uk/pdbe/search/pdb/select?\
q=molecule_name:%22Lysozyme%20C%22&fq=organism_scientific_name:%22Homo%20sapiens%22\
&fq=resolution:%5B0.0%20TO%201.5%5D&fl=pdb_id,resolution,deposition_date\
&sort=deposition_date%20desc&rows=5&wt=json" \
 | jq -r '.response.docs[] | [.pdb_id, .resolution, .deposition_date[:10]] | @tsv'
```

Ligands and their chains for one entry:

```bash
curl -s https://www.ebi.ac.uk/pdbe/api/v2/pdb/entry/ligand_monomers/1cbs \
 | jq -r '."1cbs"[] | [.chem_comp_id, .chain_id, .author_residue_number] | @tsv'
```

Method distribution for a query (facets):

```bash
curl -s "https://www.ebi.ac.uk/pdbe/search/pdb/select?q=text:*kinase*&rows=0&facet=true&facet.field=experimental_method&facet.limit=5&wt=json" \
 | jq '.facet_counts.facet_fields.experimental_method'
```

All PDB entries for a UniProt accession:

```bash
curl -s https://www.ebi.ac.uk/pdbe/api/v2/uniprot/best_structures/P00698 | jq .
```

## Notes

- Be polite: batch with `rows<=100`, avoid leading wildcards on unfiltered
  queries, no API key is required and none should be sent.
- PDBe-KB aggregated annotations (function, interactions) live under
  `/pdbe-kb/` on `www.ebi.ac.uk`, not this API.
- AlphaFold predictions are a different service (`alphafold.ebi.ac.uk`); PDBe
  only holds experimental structures.

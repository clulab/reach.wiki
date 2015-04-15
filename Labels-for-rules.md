# A quick look at our current "ontology"
 Label | Hyponyms | Notes                 
----------------------------------|---------------------------------------|-----------------------------
`BioChemicalEntity` | `MacroMolecule`, `Gene_or_gene_product`, `Protein`, `Protein_with_site`, `Complex`, `Simple_chemical`
`MacroMolecule` |  `Gene_or_gene_product`, `Protein`, `Complex`
`Simple_chemical` | n/a
`Protein` | n/a
`Gene_or_gene_product` | n/a
`Site` | n/a
`Cellular_component` | n/a | _no hypernyms in current ontology_
`Event` | `Phosphorylation`, `Ubiquitination`, `Hydroxylation`, `Hydrolysis`, `Binding`, `Transcription`, `Transport`, `Degradation`, `Exchange`, `Positive_regulation`, `Negative_regulation` | _Catch-all for simple and recursive events_
`Regulation` | `Positive_regulation`, `Negative_regulation`
`Family` | | _TODO: add this guy_


# Writing rules

When a rule takes multiple labels, the convention is order them in decreasing specificity.  We currently use the first label in the sequence to populate the `label` field of the `Mention`.

 I want to write a rule for a ... | Labels you should use                   
----------------------------------|---------------------------------------
`Simple_chemical` | `Simple_chemical`, `BioChemicalEntity`
`Protein` (from `Uniprot`, for example) | `Protein`, `Gene_or_gene_product`, `BioChemicalEntity`
`Phosphorylation` | `Phosphorylation`, `Event`
`Hydroxylation` | `Hydroxylation`, `Event`


# `.tsv` kb => rules

KB | Labels                
----------------------------------|---------------------------------------
`hmdb.tsv` | ??
`tissue-type.tsv` | ??
`ProteinFamilies.tsv` | ??
`uniprot-subcellular-locations.tsv` | ??
`GO-subcellular-locations.tsv` | ??

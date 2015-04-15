# A quick look at our current "ontology"
 Label | Hyponyms | Notes                 
----------------------------------|---------------------------------------|-----------------------------
`BioChemicalEntity` | `MacroMolecule`, `Gene_or_gene_product`, `Protein`, `Protein_with_site`, `Complex`, `Simple_chemical`, `Unresolved`
`MacroMolecule` |  `Gene_or_gene_product`, `Protein`, `Complex`, `Unresolved`
`Simple_chemical` | `Unresolved`
`Protein` | `Unresolved`
`Gene_or_gene_product` | `Unresolved`
`Site` | `Unresolved`
`Cellular_component` | `Unresolved` | 
`Event` | `Phosphorylation`, `Ubiquitination`, `Hydroxylation`, `Hydrolysis`, `Binding`, `Transcription`, `Transport`, `Degradation`, `Exchange`, `Positive_regulation`, `Negative_regulation`, `Unresolved` | _Catch-all for simple and recursive events_
`Regulation` | `Positive_regulation`, `Negative_regulation`, `Unresolved`
`Family` | `Unresolved` | _TODO: add this guy_
`Unresolved` | n/a | Unresolved is a hyponym of everything and a hypernym of nothing.


# Writing rules

When a rule takes multiple labels, the convention is order them in decreasing specificity.  We currently use the first label in the sequence to populate the `label` field of the `Mention`.

 I want to write a rule for a ... | Labels you should use                   
----------------------------------|---------------------------------------
`Simple_chemical` | `Simple_chemical`, `BioChemicalEntity`
`Protein` (from `Uniprot`, for example) | `Protein`, `Gene_or_gene_product`, `BioChemicalEntity`
`Phosphorylation` | `Phosphorylation`, `Event`
`Hydroxylation` | `Hydroxylation`, `Event`
`Unresolved` protein | `Unresolved`, `Protein`, `Gene_or_gene_product`, `BioChemicalEntity`
`Unresolved` positive regulation | `Unresolved`, `Binding`, `Positive_regulation`, `Regulation`, `Event`

# `.tsv` kb => rules

KB | Labels                
----------------------------------|---------------------------------------
`hmdb.tsv` | ??
`tissue-type.tsv` | ??
`ProteinFamilies.tsv` | ??
`uniprot-subcellular-locations.tsv` | ??
`GO-subcellular-locations.tsv` | ??

# A quick look at our current "ontology"
 Label | Hyponyms | Notes                 
----------------------------------|---------------------------------------|-----------------------------
`BioChemicalEntity` | `MacroMolecule`, `Gene_or_gene_product`, `Protein`, `Protein_with_site`, `Complex`, `Simple_chemical`, `Unresolved`
`MacroMolecule` |  `Gene_or_gene_product`, `Protein`, `Complex`, `Unresolved`
`Simple_chemical` | `Unresolved` | _KB id can be included if known_
`Gene_or_gene_product` | `Unresolved` | _KB id can be included if known_
`Site` | `Unresolved` | _KB id can be included if known_
`Cellular_component` | `Unresolved` | _KB id can be included if known_
`Event` | `Phosphorylation`, `Ubiquitination`, `Hydroxylation`, `Hydrolysis`, `Binding`, `Transcription`, `Transport`, `Degradation`, `Exchange`, `Positive_regulation`, `Negative_regulation`, `Positive_activation`, `Negative_activation`, `Unresolved` | _Catch-all for simple and recursive events_
`SimpleEvent` | `Phosphorylation`, `Ubiquitination`, `Hydroxylation`, `Hydrolysis`, `Binding`, `Transcription`, `Transport`, `Degradation`, `Exchange` | _Catch-all for simple events_
`ComplexEvent` | `Positive_regulation`, `Negative_regulation` | _Catch-all for recursive events_
`ActivationEvent` | `Positive_activation`, `Negative_activation` | _Catch-all for high-level activation events_
`Regulation` | `Positive_regulation`, `Negative_regulation`, `Unresolved`
`Family` | `Unresolved` |  _KB id can be included if known_
`Unresolved` | n/a | `Unresolved` _is a hyponym of everything and a hypernym of nothing._


# Writing rules

## Rules with multiple labels
* The convention is order them in decreasing specificity.  
* We currently use the first label in the sequence to populate the `label` field of the `Mention`.


I want to write a rule for a ... | Labels you should use                   
----------------------------------|---------------------------------------
`Simple_chemical` | `Simple_chemical`, `BioChemicalEntity`
`Gene_or_gene_product` | `Gene_or_gene_product`, `BioChemicalEntity `, `MacroMolecule`
`Protein_with_site` | `Protein_with_site`, `BioChemicalEntity`, `MacroMolecule`
`Complex` | `Complex`, `BioChemicalEntity `, `MacroMolecule`
`Simple_chemical` | `Simple_chemical`, `BioChemicalEntity `
`MacroMolecule` | `MacroMolecule`
`BioChemicalEntity` | `BioChemicalEntity` 
`Phosphorylation` | `Phosphorylation`, `Event`
`Hydroxylation` | `Hydroxylation`, `Event`
`Ubiquitination` | `Ubiquitination`, `Event`
`Hydrolysis` | `Hydrolysis`, `Event`
`Binding` | `Binding`, `Event`
`Transcription` | `Transcription` , `Event`
`Transport` | `Transport` , `Event`
`Degradation` | `Degradation` , `Event`
`Exchange` | `Exchange`, `Event`
`Positive_regulation` | `Positive_regulation`, `Event`
`Negative_regulation` | `Negative_regulation`, `Event`
`Unresolved` event | `Unresolved`, `Event`
`Unresolved` protein | `Unresolved`, `Protein`, `Gene_or_gene_product`, `BioChemicalEntity`
`Unresolved` positive regulation | `Unresolved`, `Positive_regulation`, `Regulation`, `Event`

# `.tsv` kb => rules

KB | Labels                
----------------------------------|---------------------------------------
`hmdb.tsv` | ??
`tissue-type.tsv` | ??
`ProteinFamilies.tsv` | ??
`uniprot-subcellular-locations.tsv` | ??
`GO-subcellular-locations.tsv` | ??
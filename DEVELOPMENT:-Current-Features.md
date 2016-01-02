### Bindings
Shouldn't binding rules attempt to identify the result of a binding?  Perhaps we could scaffold using binding event mentions as triggers (i.e. `Protein_with_site` approach)?

### Unicode

BioProcessor (maybe all processors) should normalize unicode characters. We have already had problems with all the different unicode hyphens.

### types

Add syntax to rules to specify the mention type:

```
theme: Protein = dobj | nsubj
```

### operators

Add `^` and `$` operators to surface patterns for matching the start and end of a sentence.

### Named captures

Named captures only capture a single token interval. Ideally they should be able to capture a sequence of intervals.

### Title periods

Make sure that the titles have a period in the generated text file. Titles don't carry a period at the end and this creates noise in the parsing.

Example: 

> Monoubiquitination of Ras Inhibits GAP Mediated Hydrolysis In cells, the nucleotide bound state of Ras is regulated both by GEFs, which increase the rate of GDP dissociation, and GAPs, which enhance the rate of GTP hydrolysis.
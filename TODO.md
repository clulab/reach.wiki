### `RuleShell`
1. add `Try` `Except` for rule reloading
2. add support for local history file `.rulershell`

### Unicode

BioProcessor (maybe all processors) should normalize unicode characters. We have already had problems with all the different unicode hyphens.

### types

Add syntax to rules to specify the mention type:

```
theme: Protein = dobj | nsubj
```

Add syntax for capturing mentions in surface rules:

```
(?<victim> @Person) was kidnapped by (?<terrorist> @Person)
```

### operators

Add `^` and `$` operators to surface patterns for matching the start and end of a sentence.

### Named captures

Named captures only capture a single token interval. Ideally they should be able to capture a sequence of intervals.

### Title periods

Make sure that the titles have a period in the generated text file. Titles don't carry a period at the end and this creates noise in the parsing.

Example: 

```
Monoubiquitination of Ras Inhibits GAP Mediated Hydrolysis In cells, the nucleotide bound state of Ras is regulated both by GEFs, which increase the rate of GDP dissociation, and GAPs, which enhance the rate of GTP hydrolysis.
```
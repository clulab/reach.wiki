### Bindings
Shouldn't binding rules attempt to identify the result of a binding?  Perhaps we could scaffold using binding event mentions as triggers (i.e. `Protein_with_site` approach)?

### Unicode

BioProcessor (maybe all processors) should normalize unicode characters. We have already had problems with all the different unicode hyphens.

### operators

Add `^` and `$` operators to surface patterns for matching the start and end of a sentence.

### Named captures

Named captures only capture a single token interval. Ideally they should be able to capture a sequence of intervals.
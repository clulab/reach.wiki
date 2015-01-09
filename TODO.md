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

### post-processing

Currently the system uses the engine to generate all mentions and then applies a post-processing step to
the mention sequence.

Ideally, it should apply the post-processing step after each engine iteration.

- The engine should collect all mentions found in each iteration without adding them to the state.
- The mentions should be post-processed: `def postprocess(mentions: Seq[Mention]): Seq[Mention]`
- The post-processed mentions should be added to the state

This would allow the rules in next iterations to match the post-processed mentions.

### ActionMirror

action mirror is not thread safe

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

### Unicode

BioProcessor (maybe all processors) should normalize unicode characters. We have already had problems with all the different unicode hyphens.
Currently the system uses the engine to generate all mentions and then applies a post-processing step to
the mention sequence.

Ideally, it should apply the post-processing step after each engine iteration.

- The engine should collect all mentions found in each iteration without adding them to the state.
- The mentions should be post-processed: `def postprocess(mentions: Seq[Mention]): Seq[Mention]`
- The post-processed mentions should be added to the state

This would allow the rules in next iterations to match the post-processed mentions.
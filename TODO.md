Currently the system uses the engine to generate all mentions and then applies a post-processing step to
the mention sequence.

Ideally, it should apply the post-processing step after each engine iteration.

`def postprocess(mentions: Seq[Mention]): Seq[Mention]`

This would allow the rules in next iterations to match the post-processed mentions.
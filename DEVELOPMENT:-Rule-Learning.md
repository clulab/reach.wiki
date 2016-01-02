#Rule Learning
===

##TODO (system)
- add scala script for running eval.  Script should print results and contents of `conf` file, as well as `git` hash.
- support multiple `conf` files
- add sample data set for faster debugging
- add actions to `conf` file.
- start `.ipynb` file

##To Investigate
- Don't use lemmas when you have multiple valency types for a rule;  tense might help tease these apart.
- Look at valency distributions for `Event` types
- Graph distributions (`Events`, rules per `Event`, valency per `Event`, etc)
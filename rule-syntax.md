# string matching

strings can be matched exactly or using regular expressions

## exact matching

a string can be written with single or double quotes, or without quotes if it is a valid java identifier

## regular expression

a regex literal is delimited by forward slashes

# token constraint

a token constraint is a boolean expression that can be evaluated on a token

each token has the fields: `word`, `lemma`, `tag`, `entity`, `chunk`, `incoming`, `outgoing`, `mention`

a field can be matched by writting `<field>=<string matcher>`

boolean operators: `!`, `&`, `|`, `()`

a token constraint must be surrounded by square brackets: `[]`

# token pattern

a token pattern describes a sequence of tokens, where each token can be matched using
a token constraint

if a string matcher is specified instead of a token constraint, it is assumed to be `[word=<string matcher>]`

greedy and lazy quantifiers are available: `?`, `*`, `+`, `{m,n}`, `{m,}`, `{,n}`, `??`, `*?`, `+?`, `{m,n}?`, `{m,}?`, `{,n}?`

exact repetition is also supported: `{n}`

alternation is supported: `|`

parenthesis are supported for grouping

named captures are supported: `(?<name> pattern)`

# dependency pattern

outgoing dependency: `>stringmatcher` or `stringmatcher` (`>` char is implicit)

incoming dependency: `<stringmatcher`

quantifiers: `?`, `*`, `+`

groups: `()`

alternation: `|`

at any point in the pattern you can specify a token constraint

a complete pattern specifies a trigger using a token pattern
and some arguments using dependency patterns

```
trigger: /pat/
theme: nsubj
```

# rules

rules are written in yaml

fields are:

`name`, `priority`, `label`, `action`, `type`, `pattern`

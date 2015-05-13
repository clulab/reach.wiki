## w2v
```
name: "w2v-example"
threshold: 0.5
label: [Dogs]
type: "token"
pattern: |
    [sim="dog" & !sim="wolf"] # allows you to hack away at a semantic space
```

## hyponyms & hypernyms (from wordnet?)
```
name: "wn-example"
threshold: 0.5
label: [Breeds, Dogs]
type: "token"
pattern: |
    [hyper="dog"] # should match Boxer, Chihuahua, etc.
```

## adding a `unit` field
```
name: "tag-pattern"
unit: "tag"
type: "token"
pattern: |
   /^N/ /^V/ "DT"? /^N/ # rather than `word` being the default unit, here we assume it to be `tag`
```

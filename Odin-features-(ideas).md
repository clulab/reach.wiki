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

## add matcher to rewrite annotations
```
name: "fix-tag"
type: "token"
pattern: |
   ???
```
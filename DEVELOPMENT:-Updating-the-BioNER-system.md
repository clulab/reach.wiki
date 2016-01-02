## Adding new entities to the `kb`
Entities (and their synonyms) should be added to one of four corresponding [`manual.tsv`](https://github.com/sistanlp/reach/tree/master/src/main/resources/edu/arizona/sista/odin/domains/bigmechanism/summer2015/kb) files:  
1. `manual-simple_chemical.tsv`  
2. `manual-gene_or_gene_product.tsv`  
3. `manual-family.tsv`  
4. `manual-cellular_component.tsv`    

Each synonym should be on its own line.  ID should be unique to the entity, _but shared by its synonyms (if present)._

IMPORTANT: IntelliJ inserts spaces rather than a true `\t` character. Remember to copy a `\t` character from a previous line when updating the tsv files.

## ID Convention

|__Model file__ | __ID convention__ |
|:-------------|:-------------|
|`manual-simple_chemical.tsv`  | `UA-KB-SC-00001`|
|`manual-gene_or_gene_product.tsv`  | `UA-KB-GGP-00001`|
|`manual-family.tsv`  | `UA-KB-FAM-00001`|
|`manual-cellular_component.tsv` | `UA-KB-CC-00001`|
    

## Updating the BioNER KB files
Updating the BioNER KB currently involves changes to both `reach` and `processors`
##### run `NERInputWriter` from your `reach` directory (assuming `processors` is under `~/github`):

```
sbt "run-main edu.arizona.sista.bionlp.reach.preprocessing.NERInputWriter ~/github/processors/models/src/main/resources/edu/arizona/sista/processors/bionlp/ner"
```

##### commit the changes to `processors` and `publish-local`
```
cd ~/github/processors
git add models/src/main/resources/edu/arizona/sista/processors/bionlp/ner
git commit -m "Updates to BioNER models"
git push
sbt publish-local
```
##### Notify your collaborators of the change!
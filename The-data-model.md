# The data model
All data is stored in a graph. This page describes the existing types of nodes (vertexes) and the types of relationships.
## Entities (nodes)
### TaxEnt
Represents a "taxonomic" entity.

| Field | Type | Description |
|-------|------|-------------|
|name|`String`||
|author|`String`||
|rank|[`TaxonRanks`](https://github.com/miguel-porto/flora-on-server/blob/016d769249341a23f31242ab9d9e69847aab8ae7/webadmin/src/main/java/pt/floraon/driver/Constants.java#L45)||
|annotation|`String`||
|sensu|`String`||
|current|`Boolean`||
|name|`String`||
|worldDistributionCompleteness|`WorldNativeDistributionCompleteness`||
|territoriesWithCompleteDistribution|Array of `String`||

### Territory
Represents a geographical area.
### SpeciesList
### Character
### Attribute
### Author
## Relationships
### PART_OF
### SYNONYM
### HYBRID_OF
### EXISTS_IN
### BELONGS_TO
### HAS_QUALITY
### ATTRIBUTE_OF

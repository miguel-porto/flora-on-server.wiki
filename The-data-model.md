# The data model
All data is stored in a graph. This page describes the existing types of nodes (vertexes) and the types of relationships.
## Entities (nodes)
### TaxEnt
Represents a "taxonomic" entity.

| Field | Type | Description |
|-------|------|-------------|
|name|`String`||
|author|`String`||
|rank|`TaxonRanks`||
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

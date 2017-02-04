*This page, as well as the data model itself, are under construction!*

All data in Flora-On is stored in a graph: taxonomy, distribution and native status, occurrences, morphology, images, etc.

This page describes the existing types of nodes (vertexes) and the types of relationships used to model all types of data.
# Entities (nodes)
## TaxEnt
Represents a "taxonomic" entity. These entities are not names: they represent the biological entity, i.e., groups of populations that are deemed to belong to the same biological entity. See a detailed explanation [here](https://github.com/miguel-porto/flora-on-server/tree/016d769249341a23f31242ab9d9e69847aab8ae7#the-new-taxonomic-concept-in-flora-on).

| Field | Type | Description |
|-------|------|-------------|
|name|`String`||
|author|`String`||
|rank|[`TaxonRanks`](https://github.com/miguel-porto/flora-on-server/blob/016d769249341a23f31242ab9d9e69847aab8ae7/webadmin/src/main/java/pt/floraon/driver/Constants.java#L45)||
|annotation|`String`||
|sensu|`String`||
|current|`Boolean`||
|name|`String`||
|worldDistribution Completeness|[`WorldNative...`](https://github.com/miguel-porto/flora-on-server/blob/016d769249341a23f31242ab9d9e69847aab8ae7/webadmin/src/main/java/pt/floraon/driver/Constants.java#L192)|Whether or not the world **native** distribution is complete, regardless of incompleteness in the exotic distribution.|
|territoriesWith CompleteDistribution|Array of `String`|The IDs of the largest territories for which the distribution of the taxon is complete (**both** native and exotic)|

## Territory
Represents a geographical area.
## SpeciesList
Represents an inventory of taxa at a given location. If the data pertains to occasional observations, the fields relating to the inventory are left blank.

| Field         | Type      | Description                                                     |DWC direct<br/>equivalent|
|---------------|-----------|-----------------------------------------------------------------|---------------------|
|latitude       |`Float`    |Decimal latitude of the inventory. May be exact or approximate (see precision).|[decimal<br/>Latitude](http://rs.tdwg.org/dwc/terms/#decimalLatitude)|
|longitude      |`Float`    |Decimal longitude of the inventory. May be exact or approximate (see precision).|[decimal<br/>Longitude](http://rs.tdwg.org/dwc/terms/#decimalLongitude)|
|SRS            |`String`   |EPSG code of the Spatial Reference System. Defaults to EPSG:4326 (geographic coordinates in WGS 84)|[geodeticDatum](http://rs.tdwg.org/dwc/terms/#geodeticDatum)*|
|elevation      |`Float`    |Mean elevation, in meters.|[verbatimElevation](http://rs.tdwg.org/dwc/terms/#verbatimElevation)*|
|geometry       |`String`   |The geometry representing this inventory, in [Well-Known Text format](https://en.wikipedia.org/wiki/Well-known_text). May contain geometries of types `POINT`, `LINESTRING`, `POLYGON`|[footprintWKT](http://rs.tdwg.org/dwc/terms/#footprintWKT)|
|precision      |`Integer`  |Precision of the coordinates in meters, i.e. approximate radius of a circle where the point is located.|[coordinate<br/>Uncertainty<br/>InMeters](http://rs.tdwg.org/dwc/terms/#coordinateUncertaintyInMeters)|
|gridPrecision  |`Integer`  |If this field is provided, the coordinate is generalized to the (UTM) square that contains it, in which case this field is the size of the grid considered. This field is ignored if the CRS is not projected.||
|year           |`Integer`  |Year of the inventory.|[year](http://rs.tdwg.org/dwc/terms/#year)|
|month          |`Integer`  |Month of the inventory.|[month](http://rs.tdwg.org/dwc/terms/#month)|
|day            |`Integer`  |Day of the inventory.|[day](http://rs.tdwg.org/dwc/terms/#day)|
|complete       |`boolean`  |Did the observer record all taxa he was able to detect in the sampled area? `true` implies that the area of the inventory or a polygon geometry must be given.||
|area           |`Float`    |Area, in square meters, that was sampled, in case this was a complete inventory.||
|habitat        |`String`   |Textual description of the habitat. It may be free text, or text from previously standardized categories.||
|pubNotes       |`String`   |Public comments to be associated with this inventory.||
|privNotes      |`String`   |Private comments to be associated with this inventory.||
|tags           |Array of `String`|List of custom tags to associate with the inventory, for filtering and organization purposes||
|observers      |Array of `String`|List of observers/authors of this inventory. *The first author will be marked as the main author*.||
|colectors      |Array of `String`|List of collectors, in case this is a record form herbarium specimen.||
|dets           |Array of `String`|List of determiners, in case this is a record form herbarium specimen.||
|locality       |`String`   |The most accurate description of the location of this inventory.||
|municipality   |`String`   |Administrative division.||
|province       |`String`   |Administrative division.||
|county         |`String`   |Administrative division.||

## Character
## Attribute
## Author
# Relationships
## PART_OF
## SYNONYM
## HYBRID_OF
## EXISTS_IN
Describes the relationship between a [`TaxEnt`](#taxent) and a [`Territory`](#territory).

| Field | Type | Description |
|-------|------|-------------|
|nativeStatus|[`NativeStatus`](https://github.com/miguel-porto/flora-on-server/wiki/Describing-a-relationship-between-a-taxon-and-a-territory#native-status)|
|occurrenceStatus|[`OccurrenceStatus`](https://github.com/miguel-porto/flora-on-server/wiki/Describing-a-relationship-between-a-taxon-and-a-territory#occurrence-status)|
|introducedStatus|[`IntroducedStatus`](https://github.com/miguel-porto/flora-on-server/wiki/Describing-a-relationship-between-a-taxon-and-a-territory#introduced-status)|
|naturalizationDegree|[`NaturalizationDegree`](https://github.com/miguel-porto/flora-on-server/wiki/Describing-a-relationship-between-a-taxon-and-a-territory#naturalization-degree)|
|abundanceLevel|[`AbundanceLevel`](https://github.com/miguel-porto/flora-on-server/wiki/Describing-a-relationship-between-a-taxon-and-a-territory#abundance-level)|
|uncertainOccurrenceStatus|`Boolean`|If true, the identity of the taxon in this territory is uncertain, but, shall the identification be correct, then it occurs with the reported Status.|

## BELONGS_TO
## HAS_QUALITY
## ATTRIBUTE_OF

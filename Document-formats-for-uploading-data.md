## Base taxonomy
Taxonomy is uploaded from a tab-separated CSV table with as many columns as needed. First line is the header. The first N columns must be the taxonomic ranks in hierarchical order from left to right, up to species. In the species column, the taxon name must be fully qualified (including all infraranks and respective authors).

After taxonomic columns, any number of columns specifying the native status of the species in each territory of interest may be appended. The headers of these are of the form `territory:lu`, `territory:hs`, etc. The acronym following the `:` is the short form of each territory. These columns may be filled with any one of `NATIVE`, `ENDEMIC`, `EXOTIC`, `NEAR_ENDEMIC`, `ASSUMED_NATIVE`, `DOUBTFULLY_NATIVE`, `NATIVE_REINTRODUCED`, `CRYPTOGENIC`, `DOUBTFULLY_EXOTIC`, `ASSUMED_EXOTIC`, `EXOTIC_REINTRODUCED`, `EXISTS`, or may be left blank, in case the species does not occur in the given territory. Note: `ENDEMIC` is not a native status, it is accepted here just for convenience. Check the [explanation of the native status](https://github.com/miguel-porto/flora-on-server/wiki/Describing-a-relationship-between-a-taxon-and-a-territory).

Example table:
<table>
<thead><tr><th>order</th><th>family</th><th>species</th><th>territory:lu</th><th>territory:az</th><th>territory:ma</th><th>territory:ib</th></tr></thead>
<tbody>
<tr><td>Alismatales</td><td>Alismataceae</td><td>Baldellia repens (Lam.) Ooststr. ex Lawalr subsp. baetica Talavera & Casimiro-Soriguer</td><td>NATIVE</td><td></td><td></td><td>NATIVE</td></tr>
<tr><td>Dipsacales</td><td>Valerianaceae</td><td>Valerianella dentata (L.) Pollich f. dentata</td><td>NATIVE</td><td></td><td>NATIVE</td><td>NATIVE</td></tr>
<tr><td>Dipsacales</td><td>Valerianaceae</td><td>Valerianella multidentata Loscos & J.Pardo</td><td>NATIVE</td><td></td><td></td><td>ENDEMIC</td></tr>

</tbody>
</table>

## Occurrence records
Occurrence records are uploaded from a tab-separated CSV table with as many columns as needed. First line is the header. All columns are optional.

### Inventory level fields

<table>
<tr><th colspan="2"></th><th>Field name</th><th>Description</th></tr>
<tr><td rowspan="7">only one of</td><td rowspan="2">&#8277</td><td>latitude</td><td>The latitude of the inventory, in decimal degrees (e.g. `37.54778`) or DMS (e.g. `37º26'13.4'' N`)</td></tr>
<tr><td>longitude</td><td>The longitude of the inventory, in decimal degrees (e.g. `37.54778 -8.34667`) or DMS (e.g. `7º12'56.3'' W`)</td></tr>
<tr><td>&#8277</td><td>coordinates</td><td>The complete coordinates of the inventory in the form latitude, longitude. e.g. `37.54778 -8.34667</td></tr>
<tr><td>&#8277</td><td>wkt_geom</td><td>The geographical expression of the inventory, in WKT format. Currently only pointz is supported.</td></tr>
<tr><td rowspan="2">&#8277</td><td>x</td><td>The X coordinate (easting), in UTM WGS84. This assumes the UTM zone 29</td></tr>
<tr><td>y</td><td>The Y coordinate (northing), in UTM WGS84. This assumes the UTM zone 29</td></tr>
<tr><td>&#8277</td><td>mgrs</td><td>The UTM square in [MGRS format](https://en.wikipedia.org/wiki/Military_Grid_Reference_System), e.g. `29T NG3486`</td></tr>
<tr><td></td><td></td><td>elevation</td><td>The altitude</td></tr>
<tr><td></td><td></td><td>taxa</td><td>The list of taxa observed in this inventory. This can be a single taxon or a list of taxa separated by `+`. e.g. `cistus ladanifer+cistus crispus`. Taxa with doubtful identification can be suffixed with `?` and those in flower suffixed by `#`, e.g. `lavandula multifida#+sideritis hirsuta?`</td></tr>
<tr><td rowspan="4">only one of</td><td>&#8277</td><td>date</td><td>The date of the inventory. This can be a precise date e.g. `12-9-2007` or a vague date using question marks e.g. `23-5-?`</td></tr>
<tr><td rowspan="3">&#8277</td><td>year ano</td><td>The year.</td></tr>
<tr><td>month</td><td>The month.</td></tr>
<tr><td>day</td><td>The day.</td></tr>
<tr><td></td><td></td><td>precision</td><td>The precision of the coordinates. This can be a single number (e.g. `1km`), which denotes a radius around the given coordinate, or a square (e.g. `500x500m`), which denotes the size of the UTM square where the point is located.</td></tr>
<tr><td></td><td></td><td>locality</td><td>The description of the locality.</td></tr>
<tr><td></td><td></td><td>municipality</td><td>The municipality of the locality.</td></tr>
<tr><td></td><td></td><td>province</td><td>The province of the locality.</td></tr>
<tr><td></td><td></td><td>county</td><td>The county of the locality.</td></tr>
<tr><td></td><td></td><td>project</td><td>The acronym of the project where this inventory was conducted.</td></tr>
<tr><td></td><td></td><td>code código inventário</td><td>The short code of the inventory. <b>All records with the same value in this field will be merged in the same inventory.</b></td></tr>
<tr><td></td><td></td><td>habitat</td><td>The habitat applicable to all taxa in this inventory.</td></tr>
<tr><td></td><td></td><td>threats</td><td>The threats applicable to all taxa in this inventory.</td></tr>
<tr><td></td><td></td><td>observers</td><td>The observers, as a comma-separated list of person names.</td></tr>
<tr><td></td><td></td><td>collectors</td><td>The collectors, as a comma-separated list of person names.</td></tr>
<tr><td></td><td></td><td>determiners</td><td>The determiners, as a comma-separated list of person names.</td></tr>
</table>

### Taxon-level fields
<table>
<tr><th colspan="2"></th><th>Field name</th><th>Description</th></tr>
<tr><td></td><td></td><td>gpscode</td><td>The short code of the GPS point of the occurrence.</td></tr>
<tr><td></td><td></td><td>abundance</td><td>The estimation of the number of individuals present of this taxon. Can be a number or an interval (e.g.`1200-1600`). Not to be confused with `coverIndex`.</td></tr>
<tr><td></td><td></td><td>coverIndex</td><td>The cover of this taxon, as text. Can be written in any user-defined scale.</td></tr>
<tr><td></td><td></td><td>typeofestimate</td><td>The type of estimation for the number of individuals. One of: `e` Numerical estimate `c` Exact count `g` Rough estimate</td></tr>
<tr><td></td><td></td><td>comment</td><td>Public notes about this occurrence.</td></tr>
<tr><td></td><td></td><td>privatenote privateComment</td><td>Private notes about this occurrence.</td></tr>
<tr><td></td><td></td><td>phenostate</td><td>The phenological state of this taxon. One of: `f` Flower `d` Dispersion `fd` Flower+Dispersion `v` Vegetative `r` Resting `c` Immature fruit `fc` Flower+Immature fruit</td></tr>
<tr><td></td><td></td><td>confidence</td><td>The confidence in the identification by the observers. One of: `c` Quite certain `a` Almost sure `d` Doubtful</td></tr>
<tr><td></td><td></td><td>naturalization</td><td>If this specimen is wild, cultivated or escaped from culture. One of: `w` Wild `e` Escaped `c` Cultivated</td></tr>
<tr><td></td><td></td><td>excludeReason</td><td>If this occurrence is to be excluded from analyses, for what reason. One of: `d` Destroyed `m` Probably misidentified `w` Wrong coordinates `e` Escaped from cultivation `i` Introduced `o` Other reason</td></tr>
<tr><td></td><td></td><td>hasphoto</td><td>Whether and which photos were taken. One of: `s` Specimen photo `a` Threat photo `sa` Specimen+Threat photo</td></tr>
<tr><td></td><td></td><td>hasspecimen</td><td>How many specimens were collected, if any.</td></tr>
<tr><td rowspan="3">only one of</td><td rowspan="2">&#8277</td><td>observationlatitude</td><td>The latitude of this occurrence, which can be different from the Inventory. In decimal degrees or DMS.</td></tr>
<tr><td>observationlongitude</td><td>The longitude of this occurrence, which can be different from the Inventory. In decimal degrees or DMS.</td></tr>
<tr><td>&#8277</td><td>observationcoordinates</td><td>The complete coordinates of this occurrence, which can be different from the Inventory.</td></tr>
<tr><td></td><td></td><td>labeldata</td><td>The data written in the label of the herbarium voucher.</td></tr>
<tr><td></td><td></td><td>accession codHerbario</td><td>The accession code of the herbarium voucher.</td></tr>
<tr><td></td><td></td><td>specificthreats</td><td>The threats applicable to this taxon only.</td></tr>
</table>

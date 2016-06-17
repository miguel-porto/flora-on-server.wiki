## Base taxonomy
Taxonomy is uploaded from a tab-separated CSV table with as many columns as needed. First line is the header. The first N columns must be the taxonomic ranks in hierarchical order from left to right. Data in the columns `species` and inferior ranks should contain the epithets only. Name authorities are appended in from of the name inside curly braces.

Example table:
<table>
<thead><tr><th>order</th><th>family</th><th>genus</th><th>species</th><th>subspecies</th><th>form</th></tr></thead>
<tbody>
<tr><td>Alismatales</td><td>Alismataceae</td><td>Baldellia</td><td>repens {(Lam.) Ooststr. ex Lawalr}</td><td>baetica {Talavera & Casimiro-Soriguer}</td><td></td></tr>
<tr><td>Dipsacales</td><td>Valerianaceae</td><td>Valerianella</td><td>coronata {(L.) DC.}</td><td></td><td>pumila {(L.) Devesa, J.López & R.Gonzalo}</td></tr>
</tbody>
</table>

## Species list
Species lists are uploaded in JSON format.
#### Fields
<table>
<thead><tr><th>Field</th><th>Description</th><th>Data type</th><th>Default value</th></tr></thead>
<tbody>
<tr><td>latitude*</td><td>Decimal latitude of the inventory. May be exact or approximate (see precision).</td><td>Float</td><td></td></tr>
<tr><td>longitude*</td><td>Decimal longitude of the inventory. May be exact or approximate (see precision).</td><td>Float</td><td></td></tr>
<tr><td>precision*</td><td>Precision of the coordinates in meters, i.e. approximate radius of a circle where the point is located.</td><td>Integer</td><td></td></tr>
<tr><td>year</td><td>Year of the inventory.</td><td>Integer</td><td><code>null</code></td></tr>
<tr><td>month</td><td>Month of the inventory.</td><td>Integer</td><td><code>null</code></td></tr>
<tr><td>day</td><td>Day of the inventory.</td><td>Integer</td><td><code>null</code></td></tr>
<tr><td>complete</td><td>Is this a complete inventory? If <code>true</code>, it is assumed that species not listed were not detected despite the effort, i.e. they may be seen as absences.</td><td>Boolean</td><td><code>false</code></td></tr>
<tr><td>area</td><td>Area, in square meters, that was sampled, in case this was a complete inventory.</td><td>Integer</td><td><code>null</code></td></tr>
<tr><td>habitat</td><td>Textual description of the habitat.</td><td>String</td><td><code>null</code></td></tr>
<tr><td>pubNotes</td><td>Public comments to be associated with this inventory.</td><td>String</td><td><code>null</code></td></tr>
<tr><td>privNotes</td><td>Private comments to be associated with this inventory.</td><td>String</td><td><code>null</code></td></tr>
<tr><td>authors*</td><td>List of authors of this inventory. <em>The first author will be marked as the main author</em>.</td><td>Array of String</td><td></td></tr>
<tr><td>taxa*</td><td>List of <i>taxa</i> observed in this inventory. See <code>taxon observation</code>.</td><td>Array of <code>Taxon observation</code></td><td></td></tr>
</tbody>
</table>
## Taxon observation
#### Fields
<table>
<thead><tr><th>Field</th><th>Description</th><th>Data type</th><th>Default value</th></tr></thead>
<tbody>
<tr><td>taxon*</td><td>Canonical name of the taxon. Can be of any rank.</td><td>String</td><td></td></tr>
<tr><td>phenoState</td><td>Phenological state of the observed individuals.</td><td>String. One of <code>unknown</code> <code>flower</code> <code>vegetative</code> <code>dispersion</code> <code>flower_dispersion</code></td><td><code>unknown</code></td></tr>
<tr><td>nativeStatus</td><td>Status of these individuals.</td><td>String. One of <code>wild</code> <code>naturalized</code></td><td><code>wild</code></td></tr>
<tr><td>confidence</td><td>Confidence of the identification.</td><td>String. One of <code>certain</code> <code>uncertain</code></td><td><code>certain</code></td></tr>
<tr><td>comment</td><td>Comment to be associated with this taxon in the inventory.</td><td>String</td><td><code>null</code></td></tr>
<tr><td>abundance</td><td>Estimation of the abundance of the taxon, either textual or numeric.</td><td>String</td><td><code>null</code></td></tr>
<tr><td>abundanceType</td><td>Units in which the <code>abundance</code> field is.</td><td>String. One of <code>textual</code> <code>count</code> <code>percentArea</code> <code>area</code></td><td><code>null</code></td></tr>
</tbody>
</tbody>
</tbody>
</table>
#### Example of a JSON document
```
{
    "latitude":38.452,
    "longitude":-8.5648,
    "precision":10,
    "year":2015,
    "month":12,
    "day":null,
    "complete":true,
    "area":16,
    "habitat":"Dry scrubland in acidic soil",
    "pubNotes":"Very close to the main road, disturbed",
    "privNotes":"something private",
    "authors":["Someone Else","Another One"],
    "taxa":[
         {"taxon":"cistus ladanifer", "phenoState":"flower", "nativeStatus":"wild"},
         {"taxon":"lavandula stoechas luisieri", "phenoState":"vegetative", "nativeStatus":"wild"},
         {"taxon":"teucrium fruticans", "nativeStatus":"naturalized", "abundance":"25", "abundanceType":"percentArea"},
         {"taxon":"ulex eriocladus", "abundance":"Dominant in this site", "abundanceType":"textual"},
         {"taxon":"hypochaeris glabra", "phenoState":"dispersion", "confidence":"uncertain"},
         {"taxon":"Leontodon"},
         {"taxon":"Anemone palmata [white flower]", "phenoState":"flower", "abundance":"2", "abundanceType":"count"},
         {"taxon":"Brassicaceae", "comment":"yellow flowers, glabrous fruit"}
     ]
}
```
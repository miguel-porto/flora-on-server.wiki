### Example of a JSON document for uploading a species list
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
    "pubNotes":"Dry scrubland in acidic soil",
    "privNotes":"something private",
    "authors":["Someone Else","Another One"],
    "taxa":[
         {"taxon":"cistus ladanifer", "phenoState":"flower", "nativeStatus":"wild"},
         {"taxon":"lavandula stoechas luisieri", "phenoState":"vegetative", "nativeStatus":"wild"},
         {"taxon":"teucrium fruticans", "nativeStatus":"introduced"},
         {"taxon":"ulex eriocladus", "comment":"Dominant in this site"},
         {"taxon":"hypochaeris glabra", "phenoState":"dispersing", "confidence":"uncertain"},
         {"taxon":"Leontodon"},
         {"taxon":"Anemone palmata [white flower]", "phenoState":"flower"}
     ]
}
```
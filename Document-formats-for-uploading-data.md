### Example of a JSON document for uploading a species list
```
{
    "year":2015,
    "month":12,
    "day":null,
    "complete":true,
    "pubNotes":"Dry scrubland in acidic soil",
    "authors":["Someone Else","Another One"],
    "taxa":[
         {"taxon":"cistus ladanifer", "phenoState":"flower", "nativeStatus":"wild"},
         {"taxon":"lavandula stoechas luisieri", "phenoState":"vegetative", "nativeStatus":"wild"},
         {"taxon":"teucrium fruticans", "nativeStatus":"introduced"},
         {"taxon":"ulex eriocladus", "comment":"Dominant in this site"},
         {"taxon":"hypochaeris glabra", "phenoState":"dispersing", "uncertainty":"uncertain"},
         {"taxon":"Leontodon"},
         {"taxon":"Anemone palmata [white flower]", "phenoState":"flower"}
     ]
}
```
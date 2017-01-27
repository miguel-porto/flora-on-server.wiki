The following fields characterize a relationship of a taxon with a territory. The same taxon can have distinct Status in different territories, no matter if they are countries or regions within a country.

## Native Status
| NativeStatus | Definition |
|--------------|------------|
| NATIVE | Taxon is native |
| ASSUMED_NATIVE | Assumed to be native, but there is no unequivocal evidence. |
| DOUBTFULLY_NATIVE | It might be native, but there are also reasons to suspect the opposite. |
| NATIVE_REINTRODUCED | Taxon was once native, but all the native populations have gone extinct. Current extant populations are the result of introduction from populations of similar origin. |
| CRYPTOGENIC | The origin of the taxon is obscure. |
| DOUBTFULLY_EXOTIC | It might be introduced, but there are also reasons to suspect the opposite. |
| ASSUMED_EXOTIC | Assumed to be exotic, but there is no unequivocal evidence. |
| EXOTIC | Taxon is exotic. The type of introduction and other details are covered in the fields below. |
| EXOTIC_REINTRODUCED | Taxon was once native, but all the native populations have gone extinct. Current extant populations are the result of introduction from populations of exotic origin. |
| NEAR_ENDEMIC | Taxon is native and quasi-endemic (say, more than 80% of its native populations in this territory). NOTE: endemism is not a NativeStatus, it is treated in another field. |

## Occurrence Status
| OccurrenceStatus | Definition |
|------------------|------------|
| PRESENT | Taxon is currently present |
| DOUBT_OVER_PRESENCE | There is doubt over the presence of this taxon due to geographic issues (NOTE: doubt because of taxonomic issues is treated in another field). |
| POSSIBLE_OCCURRENCE | Taxon might occur in the territory given its distribution and habitat elsewhere, but there is **no** evidence **at all** of its occurrence. |
| ASSUMED_PRESENT | Taxon has not been observed recently but there are past unequivocal evidences of its occurrence and there are no reasons to suppose that it might have gone extinct. |
| POSSIBLY_EXTINCT | Taxon is possibly extinct: there are no recent observations, and, according to expert's opinion, it is somewhat likely that it might be extinct. |
| EXTINCT | Taxon is extinct: there are no recent observations, and it is very unlikely that it might still exist, according to expert's opinion. |
| ABSENT_BUT_REPORTED_IN_ERROR | Taxon is absent, but it has been erroneously reported earlier (e.g. because of mis-identifications) |

## Introduced Status
| IntroducedStatus | Definition |
|------------------|------------|
| APOPHYTE | Native but dispersed by humans, thus having at present a distribution larger than the natural. |
| ARCHAEOPHYTE | Exotic permanently established, introduced before 1500. |
| NEOPHYTE | Exotic permanently established, introduced after 1500. |
| DIAPHYTE | Casual, adventitious, nearly not established in nature yet. |
| ARCHAEOAPOPHYTE | Native but dispersed by humans before 1500. |
| NEOAPOPHYTE | Native but dispersed by humans after 1500. |
| ARCHAEOEPECOPHYTE | Introduced before 1500 and living exclusively in ruderal communities. |
| ARCHAEOAGRIOPHYTE | Introduced before 1500 and living in natural or semi-natural communities. |
| NEOEPECOPHYTE | Introduced after 1500 and living exclusively in ruderal communities. |
| NEOAGRIOPHYTE | Introduced after 1500 and living in natural or semi-natural communities. |

## Naturalization Degree
| IntroducedStatus | Definition |
|------------------|------------|
| CASUAL | Exotic that may flourish and even reproduce occasionally in an area, but which do not form self-replacing populations, and which rely on repeated introductions for their persistence. In some situations it may keep small populations beyond the areas where it was introduced or cultivated. |
| NATURALIZED_OCCASIONAL | Exotic that reproduce consistently and sustain populations, more or less, over many life cycles without direct intervention by humans (or in spite of human intervention); they often recruit offspring freely, usually, but not necessarily, close to adult plants, and do not necessarily invade natural, semi-natural or human-made ecosystems, i.e. do not dominate over the native vegetation. |
| NATURALIZED_DANGEROUS | Similar to previous field, but locally these taxa can be more or less abundant or dominant over the native vegetation. This subcategory includes taxa potentially invasive, with ecological risk known in other areas of similar ecological characteristics, but often the populations are not well known. E.g. taxa with large-scale cultivation, or with taxonomic issues. |
| INVASIVE | **Naturalized** that produce reproductive offspring, often in very large numbers, or have a vegetative dispersion, at considerable distances from parents, and thus have the potential to spread over a considerable area. |
| TRANSFORMER | A subset of **invasive** which change the character, condition, form or nature of ecosystems over a substantial area relative to the extent of that ecosystem. |

## Abundance Level
| AbundanceLevel | Definition |
|----------------|------------|
| VERY_COMMON | Taxon very abundant and that usually dominates the communities where it occurs, may have even landscape importance. |
| COMMON | Taxon present throughout the territory, but not enough to dominate the communities where it occurs. |
| OCCASIONAL | Taxon observed in numerous locations but never gets to be abundant. |
| RARE | Taxon with multiple locations, but with few individuals in their populations, or a few locations but with relatively abundant populations. |
| VERY_RARE | Taxon with few populations which include few individuals. |


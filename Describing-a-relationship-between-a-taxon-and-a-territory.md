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
| ARCHAEOPHYTE | |
| NEOPHYTE | |
| DIAPHYTE | Casual, adventitious, nearly not established in nature yet. |
| ARCHAEOAPOPHYTE | Native but dispersed by humans before 1500. |
| NEOAPOPHYTE | Native but dispersed by humans after 1500 |
| ARCHAEOEPECOPHYTE | Introduced before 1500 and living exclusively in ruderal communities. |
| ARCHAEOAGRIOPHYTE | Introduced before 1500 and living in natural or semi-natural communities. |
| NEOEPECOPHYTE | Introduced after 1500 and living exclusively in ruderal communities. |
| NEOAGRIOPHYTE | Introduced after 1500 and living in natural or semi-natural communities. |

## Naturalization Degree
| IntroducedStatus | Definition |
|------------------|------------|
| CASUAL | |
| NATURALIZED_OCCASIONAL | |
| NATURALIZED_DANGEROUS | |
| INVASIVE | |
| TRANSFORMER | |

## Abundance Level
| AbundanceLevel | Definition |
|----------------|------------|
| VERY_COMMON | |
| COMMON | |
| OCCASIONAL | |
| RARE | |
| VERY_RARE | |


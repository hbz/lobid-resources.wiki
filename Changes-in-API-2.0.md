- No ZDB-ID-based URIs anymore (see https://github.com/hbz/lobid/issues/292)
- `isbn10` -> `isbn`


## Replace bibo properties and classes

| Bibo            |                 Bibframe             |       RDA       |      Other      |                                    Comment                                        |
|-----------------|--------------------------------------|-----------------|-----------------|-----------------------------------------------------------------------------------|
| doi             |          identifiedBy + type Doi     |                 |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| edition         | editionEnumeration, editionStatement |                 |                 |                                                                                   |
| editor          |     bf:relator + marcrel:edt         |                 |                 | see also https://github.com/hbz/lobid-resources/issues/38                         |
| eissn           |                 ?                    |                 |                 | Do we use these at all in the data?                                               |
| issn            | identifiedBy + type Issn             |                 |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| lccn            | identifiedBy + type Lccn             |                 |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| oclcnum         | identifiedBy + type ?                |                 |                 |                                                                                   |
| shortTitle      | title + type AbbreviatedTitle        |                 |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-titles-apr2016.pdf              |
| translator      | bf:relator  + marcrel:trl            |                 |                 | see also https://github.com/hbz/lobid-resources/issues/38                         |
| volume          |                -                     |        -        |         -       | We can remove the property altogether having implemented https://github.com/lobid/lodmill/issues/497. (We only kept bibo:volume to not break API 1.0.) |
| Article         |                ?                     |                 |                 |                                                                                   |
| Book            |                ?                     |                 |                 |                                                                                   |
| Collection      |           Collection                 |                 |                 |                                                                                   |
| Journal         |                ?                     |                 |                 |                                                                                   |
| MultiVolumeBook |                ?                     |                 |                 |                                                                                   |
| Newspaper       |                ?                     |                 |                 |                                                                                   |
| Periodical      |                ?                     |                 |                 |                                                                                   |
| Proceedings     |                ?                     |                 |                 |                                                                                   |
| ReferenceSource |                ?                     |                 |                 |                                                                                   |
| Report          |                ?                     |                 |                 |                                                                                   |
| Series          |                ?                     |                 |                 |                                                                                   |
| Thesis          |                ?                     |                 |                 |                                                                                   |
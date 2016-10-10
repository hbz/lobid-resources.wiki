- No ZDB-ID-based URIs anymore (see https://github.com/hbz/lobid/issues/292)
- `isbn10` -> `isbn`


## Replace bibo properties and classes

| Bibo            |                 Bibframe             |                      GND                    |      Other      |                                    Comment                                        |
|-----------------|--------------------------------------|---------------------------------------------|-----------------|-----------------------------------------------------------------------------------|
| doi             |          identifiedBy + type Doi     |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| edition         | editionEnumeration, editionStatement |                                             |                 |                                                                                   |
| editor          |     bf:relator + marcrel:edt         |                                             |                 | see also https://github.com/hbz/lobid-resources/issues/38                         |
| eissn           |                 ?                    |                                             |                 | Do we use these at all in the data?                                               |
| issn            | identifiedBy + type Issn             |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| lccn            | identifiedBy + type Lccn             |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| oclcnum         | identifiedBy + type ?                |                                             |                 |                                                                                   |
| shortTitle      | title + type AbbreviatedTitle        |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-titles-apr2016.pdf              |
| translator      | bf:relator  + marcrel:trl            |                                             |                 | see also https://github.com/hbz/lobid-resources/issues/38                         |
| volume          |                -                     |        -                                    |         -       | We can remove the property altogether having implemented https://github.com/lobid/lodmill/issues/497. (We only kept bibo:volume to not break API 1.0.) |
| Article         |                ?                     |                                             |                 |                                                                                   |
| Book            |                ?                     |                                             |                 |                                                                                   |
| Collection      |           Collection                 |                                             |                 |                                                                                   |
| Journal         |                ?                     | [4067488-5](http://d-nb.info/gnd/4067488-5) |                 |                                                                                   |
| MultiVolumeBook |                ?                     |                                             |                 |                                                                                   |
| Newspaper       |                ?                     | [4067510-5](http://d-nb.info/gnd/4067510-5) |                 |                                                                                   |
| Periodical      |                ?                     |                                             |                 |                                                                                   |
| Proceedings     |                ?                     |[1071861417](http://d-nb.info/gnd/1071861417)|                 |                                                                                   |
| ReferenceSource |                ?                     |[Wörterbuch](http://d-nb.info/gnd/4066724-8), [Enzyklopädie](http://d-nb.info/gnd/4014986-9)|                 |                                                                                   |
| Report          |                ?                     |[4128022-2](http://d-nb.info/gnd/4128022-2)                                             |                 |                                                                                   |
| Series          |                ?                     |                                             |                 |                                                                                   |
| Thesis          |                ?                     |[4113937-9](http://d-nb.info/gnd/4113937-9)                                             |                 |                                                                                   |
- No ZDB-ID-based URIs anymore (see https://github.com/hbz/lobid/issues/292)
- `isbn10` -> `isbn`


## Prefer schema.org and Bibframe over Bibo et al?

----
**This page is not updated. For up-to-date information see comments ib the current API 2.0 context document (2016-12-07) as hjson file: https://gist.github.com/acka47/74f24ec7a23a152f30575d64fb23fa44**

----

| lobid JSON key  |                 Bibframe             |                      GND                    |      Other      |                                    Comment                                        |
|-----------------|--------------------------------------|---------------------------------------------|-----------------|-----------------------------------------------------------------------------------|
| abstract        |               bf:summary             |                                             |http://schema.org/description| see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| alternativeTitle|     bf:title + bf:CollectiveTitle    |                                             |                 |                                                                                   |
| callNumber      |     bf:identifiedBy + bf:ShelfMark   |                                             |                 |                                                                                   |
| collectedBy     |                    ?                 |                                             |                 |                                                                                   |
| containedIn     |                    ?                 |                                             |                 |                                                                                   |
|corporateBodyForTitle|                ?                 |                                             |                 |                                                                                   |
| dateCreated     |             ?                        |                                             |                 |                                                                                   |
| dateModified     |             ?                       |                                             |                 |                                                                                   |
| describedBy     |             ?                        |                                             |                 |                                                                                   |
| description     |             ?                        |                                             |                 |                                                                                   |
| doi             |          identifiedBy + type Doi     |                                             |                 |                                                                                   |
| edition         | editionEnumeration, editionStatement |                                             |                 |                                                                                   |
| editor          |     bf:relator + marcrel:edt         |                                             |                 | see also https://github.com/hbz/lobid-resources/issues/38                         |
| eissn           |                 ?                    |                                             |                 | Do we use these at all in the data?                                               |
| exemplar        |        bf:hasItem                    |                                             |                 |                                                                                   |
| exemplarOf      |        bf:itemOf                     |                                             |                 |                                                                                   |
| extent          |              ?                       |                                             |                 |                                                                                   |
| frequency       |              ?                       |                                             |                 |                                                                                   |
| fulltextOnline  |              ?                       |                                             |                 |                                                                                   |
| hasFormat       |              ?                       |                                             |                 |                                                                                   |
| hasPart         |              ?                       |                                             |                 | Do we currently use this at all?                                                   |
| hasSupplement   |              ?                       |                                             |                 |                                                                                   |
| hasVersion      |              ?                       |                                             |                 |                                                                                   |
| hbzId           |              ?                       |                                             |                 |                                                                                   |
| inDataset       |              ?                       |                                             |                 | Do we currently use this at all in the data?                                      |
| inSeries        |              ?                       |                                             |                 |                                                                                   |
| isDescribedBy   |              ?                       |                                             |                 | Do we currently use this at all in the data?                                      |
| isFormatOf      |              ?                       |                                             |                 |                                                                                   |
| isPartOf        |              ?                       |                                             |                 |                                                                                   |
| isPartOfName    |              ?                       |                                             |                 | Do we currently use this at all?                                        |
| isPrimaryTopicOf|              ?                       |                                             |                 |                                                                                   |
| isSupplementTo  |              ?                       |                                             |                 |                                                                                   |
| isbn            | identifiedBy + type Isbn             |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| ismn            | identifiedBy + type Ismn             |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| issn            | identifiedBy + type Issn             |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| lccn            | identifiedBy + type Lccn             |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-identifiers-apr2016.pdf         |
| issued          |              ?                       |                                             |                 |                                                                                   |
| label           |                                      |                                             |                 |                                                                                   |
| language        |         bf:language                  |                                             |                 |                                                                                   |
| longitudeAndLatitude|                                      |                                             |                 |                                                                                   |
| medium          |                                      |                                             |                 |                                                                                   |
| multiVolumeWork |                                      |                                             |                 |                                                                                   |
| note            |                                      |                                             |                 |                                                                                   |
| numbering       |                                      |                                             |                 |                                                                                   |
| nwbibspatial    |                                      |                                             |                 |                                                                                   |
| nwbibssubject   |                                      |                                             |                 |                                                                                   |
| oclcnum         | identifiedBy + type ?                |                                             |                 |                                                                                   |
| otherTitleInformation|                                      |                                             |                 |                                                                                   |
| owner           |                                             |                 |                                                                                   |
| placeOfPublication|                                             |                 |                                                                                   |
| primaryTopic    |                                             |                 |                                                                                   |
| publicationStatement|                                             |                 |                                                                                   |
| publisher       |     bf:provisionActivity + ?         |                 |                                                                                   |
| rpbSubject      |                                             |                 |                                                                                   |
| sameAs          |                                             |                 |                                                                                   |
| seeAlso         |                                             |                 |                                                                                   |
| shortTitle      | title + type AbbreviatedTitle        |                                             |                 | see also http://www.loc.gov/bibframe/docs/pdf/bf2-titles-apr2016.pdf              |
| similar         |                                             |                 |                                                                                   |
| source          |                                             |                 |                                                                                   |
| spatial         |                                             |                 |                                                                                   |
| statementOfResponsibility|                                             |                 |                                                                                   |
| subject         |                                             |                 |                                                                                   |
| translator      | bf:relator  + marcrel:trl            |                                             |                 | see also https://github.com/hbz/lobid-resources/issues/38                         |
| volume          |                -                     |        -                                    |         -       | We can remove the property altogether having implemented https://github.com/lobid/lodmill/issues/497. (We only kept bibo:volume to not break API 1.0.) |
| ArchivalResource|              Archival                |                                             |                 |                                                                                   |
| ArchivedWebPage |                  -                   |                   -                         |                 |                                                                                   |
| Article         |                ?                     |                                             |http://schema.org/ScholarlyArticle|                                                                                   |
| Book            |                                      |                                             |[rdami:1001](http://rdaregistry.info/termList/ModeIssue/1001), http://schema.org/Book|  in RDA: "single unit"                                                                                |
| Collection      |           Collection                 |                                             |http://schema.org/Collection|                                                                                   |
| Game            |           ?                          |                      -                      |http://schema.org/Game|                                                                                   |
| Item            |           bf:Item                    |                      -                      |                 |                                                                                   |
| Journal         |                ?                     | [4067488-5](http://d-nb.info/gnd/4067488-5) |                 |                                                                                   |
| MultiVolumeBook |                         |                                             |[rdami:1002](http://rdaregistry.info/termList/ModeIssue/1002)|                                                                                   |
| Newspaper       |                ?                     | [4067510-5](http://d-nb.info/gnd/4067510-5) |http://schema.org/Newspaper|                                                                                   |
| Periodical      |                ?                     |                                             |http://schema.org/Periodical|                                                                                   |
| Proceedings     |                ?                     |[1071861417](http://d-nb.info/gnd/1071861417)|                 |                                                                                   |
| PublishedScore  |                ?                     |[1071861417](http://d-nb.info/gnd/1071861417)|http://vivoweb.org/ontology/core#Score|                                                                                   |
| ReferenceSource |                ?                     |[Wörterbuch](http://d-nb.info/gnd/4066724-8), [Enzyklopädie](http://d-nb.info/gnd/4014986-9)|                 |                                                                                   |
| Report          |                ?                     |[4128022-2](http://d-nb.info/gnd/4128022-2)|http://schema.org/Report|                                                                                   |
| Series          |                  ?                   |                                             |https://schema.org/Series|[rdami:1003](http://rdaregistry.info/termList/ModeIssue/1003) is a broader concept, isn't it?|
| Thesis          |                ?                     |[4113937-9](http://d-nb.info/gnd/4113937-9)|https://schema.org/Thesis|       
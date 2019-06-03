This table should answer questions like "where does this json comes from?". It builds partly on https://github.com/hbz/lobid/issues/161#issuecomment-272420198. → stands for "mapped on". Nearly identical titles were put together to shorten the table. Status: 22th March 2017

Number MAB2 | if & how transformed
---------- | -------------- | ------------------------
001 | Contains subject URI / volume number
002 | Mapped on dc/terms/created if matches format, used for ns-lobid-resource/about
003 | → dc/terms/modified
004 | -
005 | -
006 | -
010 | Used for isPartOfHbzId if matches with a lobid-resource.
011 | -
012 | -
015 | -
016 | -
020 | -
021 | Combined with 619a and mapped to dc/terms/issued if latter matches a format.
022 | -
023 | -
025 | a → http://purl.org/lobid/lv#zdbId, o → bibo/oclcnum, z → dc/terms/isPartOf
026 | -
027 | -
028 | -
029 | -
030 | -
031 | -
036 | -
037 | Mapped on LoC-ISO-639-2
038 | -
039 | -
040 | -
041 | -
050.0 | → bibo/Manuscript
050.3 | → RDAMediaType/1002
050.4 | → purl.org/library/BrailleBook and RDAproductionMethod/1010
050.5 | 5.ad → purl.org/library/CassetteTape, 5.b and 5.c → bibo/AudioVisualDocument and RDACarrierType/1050 [Video carriers], 5.d → bibo/Image
050.6 | 6.aj → mo/Vinyl and bibo/AudioDocument
050.7 | → RDAproductionMethod/1010 [printing] and http://iflastandards.info/ns/isbd/terms/mediatype/T1008 [multiple media]
050.8 | → http://rdvocab.info/termList/RDACarrierType/1010
050.9 | → schema.org/Game
050.10 | → bibo/Map. Used for bibo/book if other publication types don't fit.
50| 5-6.a[abcefghijklmn][CD-DA (Compact Disc Digital Audio, Single Compact Disc)/ CD-Bildplatte/ Tonband/ Micro-Cassette (Diktier- oder Stenocassette)/ Digital Audio Tape (DAT-Cassette)/ Digital Compact Cassette (DCC-Cassette)/ Cartridge (8-Track Cartridge)/ Drahtton (Stahlband)/ Walze (Zylinder)/ Klavierrolle (Mechanisches Klavier)/ Filmtonspur/ Tonbildreihe], 5-6.uu/yy/zz [unbekannt/nicht spezifiziert/sonstige audiovisuelle Medien], 8 RDAMediaType/1003 (Computer), 11-13 [Anzahl der physischen Einheiten]
051 | Used for bibo/book if 050 fits and other publication types don't. Not used: 1-3.[acgijopqsvz].
051.0 | [nt] → bibo/MultiVolumeBook
051.1-3 | b → bibo/Bibliography, d → bibo/ReferenceSource, e → bibo/ReferenceSource, f → Festschrift, h → bibo/Biography, k → bibo/Proceedings, l → [ns-lobid-vocab]Legislation, m → mo/PublishedScore, , n → bibo/Standard, r → bibo/Report, t → bibo/Article, u → bibo/Thesis, x → bibo/Schoolbook,
051.6 | → [ns-lobid-vocab]OfficialPublication.
052 | Used for bibo/book if 050 fits and other publication types don't. Not used: 1-6.ab/am/az/kt/da/di/es/ft/fz/fb/ha/in/li/lo/me/mg/pa/pt/re/rf/rg/so/st/ub/uu/xj. → bibframe/frequency.
052.1-6 | .aa → [ns-lobid-vocab]OfficialPublication, .ao → bibo/Newspaper, .ag → [ns-lobid-vocab]Legislation, .au → bibo/Article, .bi → [ns-lobid-vocab]Bibliography, .bg → [ns-lobid-vocab]Biography,  .eo → bibo/Newspaper, .ez  → bibo/ReferenceSource, .il → bibo/Periodical, .ko → bibo/Proceedings, .lp → bibo/Newspaper, .mu → .mo/PublishedScore, .no → bibo/Standard, .rp → bibo/Newspaper, sc → bibo/Thesis, .se → bibo/Series, .up → bibo/Newspaper.
053 | -
057 | → RDAMediaType/1002
58| → RDAMediaType/1003 (Computer)
065 | -
066 | -
067 | -
068 | -
070 | -
071 | -
072 | -
073 | -
074 | -
075 | -
076/079/081 | -
78| → purl.org/ontology/holding#collectedBy
080 | -
088 | Used for creating item id. → bibframe/note, → bibframe/heldBy, → bibframe/itemOf, → bibframe/hasItem, → lobid/lv#callNumber
089 | Used for [ns-lobid-vocab]numbering and creating title by concating superordinated title and volume number. One of the alternatives for non-existing 425.
090 | Used for [ns-lobid-vocab]numbering and creating title by concating superordinated title and volume number.
1?? | If something matches a GND-id in the 100s fields then it is put into creatorPersonId to work with it. Is put into marcrelName to test if it matches specific LoC vocabulary of bibo.
100 | Used for creatorLabel and then mapped on dc/terms/creator.
101 |
102 | Used for creatorLabel and then mapped on dc/terms/creator.
103 |
104 | Used for creatorLabel and then mapped on dc/terms/creator. 104f mapped on id.loc.gov/vocabulary/relators/hnr if GND-id.
105 |
106 |
107 |
… 1[02468][048] | Used for creatorLabel and then mapped on dc/terms/creator.
196 |
197 |
198 |
199 |
2?? | If something matches a GND-id in the 200s fields then it is put into creatorCorporateBodyId and contributorCorporateBodyId to work with it.
200 |
201 |
202 |
204 |
205 |
206 |
… |
296 |
297 |
298|
300| -
304| a → dc/terms/alternative
305 | -
310| → Titel
331 | Used for creating title if no other title exists. Or for generating title by concating it with 089 or 090.
333| If no title exists, set as title. Also taken as CorporateBodyTitle.
334| Match with Bibo/AudioDocument, bibo/AudioVisualDocument, bibo/Image, → RDAMediaType/1020 (Microform Carriers). Used for checking if full text is online.
335 | → rdvocab.info/Elements/otherTitleInformation.
340, 344 | → dc/terms/alternative
341/345 | → dc/terms/alternative.
342, 346 | → dc/terms/alternative
343/347 | → dc/terms/alternative.
348, 352 | -
349/353 | -
350, 354 | -
351/355 | -
359 | → bibframe/responsibilityStatement
360 | -
361| -
365 | -
369 | -
370 | -
376 | → bibo/shortTitle.
400 | -
403 | -
405 | -
406 | -
407 | → rdvocab.info/Elements/longitudeAndLatitude.
411, 412, 416, 417, 418 | -
410.a, 415.a | → schema.org/publication
419.a | → schema.org/publication, if 410.a and 415.a don't exist
420 | -
425 | Used for creating dateFix or dateRange which is mapped on dc/terms/issued. → schema.org/startDate, → schema.org/endDate
426 | -
427 | -
429 | -
431 | -
432 | -
433 | → bibframe/extent
434 | -
435 | -
437 | -
451/461/471/481/491 | → purl.org/lobid/lv#numbering, used for dc/elements/1.1/isPartOf.
452/462/472/482/492 | -
453/463/473/483/493 | Used at idTitleSeries and then mapped on [ns-lobid-vocab]SeriesRelation, → purl.org/lobid/lv#series
454, 464, 474, 484, 494 | -
455/465/475/485/495 | -
456/466/476/486/496 | -
501 | → skos/core#note.
502| -
503 | -
504| → dc/terms/alternative
505 | -
507 | -
508 | -
509 | -
510.a | → bibo/edition.
511 | -
512 | -
513 | -
515 | -
516 | -
517| -
518 | -
519| If existing, multiple values are combined as RDA Elements/u/P60489 (has dissertation or thesis information)
522 | -
523 | → bibframe/note.
524 | -
525 | Mapped on dc/terms/bibliographicCitation.
526 | -
527 | -
528 | -
529 | → bibframe/supplement
530 | -
531 | -
532| -
533 | -
534 | -
535 | -
536 | -
537 | -
538 | -
540 | → bibo/isbn.
541 | → mo/ismn.
542 | → bibo/issn.
543 | -
544 | -
546 | -
550 | -
551 | -
552 | If matches DOI or urn format mapped on bibo/doi or $[ns-lobid-vocab]urn respectively.
553 | -
554 | -
556 | -
562 | -
564 | -
566 | -
568 | -
570 | -
574 | -
576 | -
578 | -
580 | -
590 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation.
591 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation.
592 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation.
593 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation.
594.a | → schema.org/publication if 410.a, 415.a and 419.a don't exist.
595 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation. Also used at @dateFix if no other value exists and then later mapped on dc/terms/issued.
596 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation.
597 | -
598 | Concat of 59[0123568] and mapped on dc/terms/bibliographicCitation.
599 | Used at dctIsPartOfHbzIdArticle if matches a lobid-resource. Later used for dc/elements/1.1/isPartOf.
600/602 | -
601/603 | -
610 – 645 | 619a (Erscheinungsjahr(e) in Vorlageform) matched with 021 (Identifikationsnummer der Primaerform)
610.a | → dc/terms/description
611.a | → schema.org/location
613.a | → schema.org/publishedBy
619| → schema.org/startDate, → schema.org/endDate
646 | -
647 | -
651 | -
652| a (stands for RAK-NBM) → Online ressource, → RDAMediaType/1003 (Computer), → RDACarrierType/1018 (Online resource)
653| -
654 | -
655 | Used for checking if fulltext is online. Shown if no description is available. Used to define type → http://purl.org/lobid/lv#webPageArchived
659 | -
661 | -
662 | -
663 | -
664 | -
669 | -
670 | -
671 | -
672 | -
673 | -
674 | -
675 | → [ns-lobid-vocab]titleKeyword.
680 | -
681 | -
682 | -
683 | -
700 | → dc/terms/subject if matches dewey class. 700n → [ns-lobid-vocab]nwbibsubject.
705 | → dc/terms/subject if matches dewey class.
710 | → purl.org/lobid/lv#subjectLabel.
711 | → purl.org/lobid/lv#subjectLabel.
720 | -
730 | -
740 | -
750 | Mapped on dc/terms/abstract.
751/754/757 | -
752/755/758 | -
753/756 | -
8XX | Matches with some GND-id?
9XX | Matches with some GND-id?
902/907/912/927/922/927/932/937/942/947 |

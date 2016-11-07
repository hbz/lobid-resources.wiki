# Hintergrund

Hier geht es um die Frage, ob die lobid-Daten für API 2.0 weiter angepasst werden müssen, um eine für Endnutzer.innen sinnvolle Facettierung von Suchergebnissen anzubieten.

Die derzeitige Umsetzung orientiert sich weitestgehend an einem Ansatz aus der DigiBib. Als Beispielanwendung kann die [NWBib](http://nwbib.de) betrachtet werden. In diesem Kontext geht es vor allem um die Facetten "Medientyp" und "Publikationstyp". Zum  Hintergrund siehe das [hbz-Wiki: Facetten ueber hbz01-Daten](https://wiki1.hbz-nrw.de/display/SEM/Facetten+ueber+hbz01-Daten) oder auch die [Morph-Datei für die Transformation von hbz01-Daten nach RDF](https://github.com/hbz/lobid-resources/blob/master/src/main/resources/morph-hbz01-to-lobid.xml).

# Relevante Felder

## 050

### Druck- vs. Handschrift

050.0 a -> Druckschrift
050.1 a -> Handschrift

## 051.0 Erscheinungsform begrenzter Werke

Informationen:

- Handelt es sich um ein unselbständiges Werk oder ein selbständiges Werk?
- Handelt es sich um ein einändiges oder ein mehrbändiges begrenztes Werk?
- Bestehen Relationen zu anderen Werken ("Teil eines Gesamtwerks") oder nicht ("nicht Teil eines
    Gesamtwerks")?

Im [Wiki](https://wiki1.hbz-nrw.de/display/SEM/Facetten+ueber+hbz01-Daten) heißt es, `bibo:Book` werde in der NWBib zur Facettierung verwendet, weil die NWBib einen großen Artikelanteil hat.

```
a = unselbstaendig erschienenes Werk
f = Fortsetzung
m = einbaendiges Werk - nicht Teil eines
    Gesamtwerks
n = mehrbaendiges begrenztes Werk - nicht Teil
    eines Gesamtwerks
s = einbaendiges Werk  u n d  Teil (mit
    Stuecktitel) eines Gesamtwerks
t = mehrbaendiges begrenztes Werk  u n d
    Teil (mit Stuecktitel) eines Gesamtwerks
```

## 052.0 Erscheinungsform fortlaufende Sammelwerke

```
a = unselbstaendig erschienenes Werk
f = Fortsetzung
j = zeitschriftenartige Reihe
p = Zeitschrift
r = Schriftenreihe (Serie)
z = Zeitung
```

# RDA

## Erscheinungsweise

- einzelne Einheit (z.B. Buch, Audio-CD, PDF-Datei)
- mehrteilige Monografie (besteht aus einzelnen Einheiten, deren Anzahl von vornherein begrenzt ist)
- fortlaufende Ressource (mehrere Einheiten, die nacheinander erscheinen, meist eine Zählung besitzen, wobei Ende nicht von vornherien geplant ist)
- integrierende Ressource (z.B. Loseblattsamlung, Website)

kontrolliertes Vokabular: http://www.rdaregistry.info/termList/ModeIssue/

## Beschreibungsarten

- umfassende Beschreibungsarten -> einzelne Einheit, Zeitung, Zeitschrift, integrierende Ressource
- hierarchische Beschreibung: mehrteilige Monografie, monografische Reihe, 
- analytische Beschreibung: sollte im hbz-VK kaum zu finden sein (Beispiele: Artikel ohne zugehörige Zeitschrift, Bände einer ungezählten monografischen Reihe)

## Relevante Felder

## 060 (Content)

Mögliche Werte (siehe [LoC](https://www.loc.gov/standards/valuelist/rdacontent.html) & [RDA registry]):

- cartographic dataset
- cartographic image
- cartographic moving image
- cartographic tactile image
- cartographic tactile three-dimensional form
- cartographic three-dimensional form
- computer dataset
- computer program
- notated movement
- notated music
- performed music
- sounds
- spoken word
- still image
- tactile image
- tactile notated music
- tactile notated movement
- tactile text
- tactile three-dimensional form
- text
- three-dimensional form
- three-dimensional moving image
- two-dimensional moving image
- other
- unspecified

## 061 (Media)

Mögliche Werte (siehe [LoC](http://id.loc.gov/vocabulary/mediaTypes) & [RDA registry](http://www.rdaregistry.info/termList/RDAMediaType/)):

- audio
- computer
- microform
- microscopic
- other
- projected
- stereographic
- unmediated
- unspecified
- video

## 062 (Carrier)

062 ist eine Spezifizierung der Angaben unter 061.

Mögliche Werte (Auswahl, volle Liste  bei [LoC](https://www.loc.gov/standards/valuelist/rdacarrier.html) & [RDA  registry](http://www.rdaregistry.info/termList/RDACarrierType)):

- Audio Carriers:
  - audio cartridge
  - audio cylinder
  - audio disc
  - ...
- Computer carriers:
  - computer card
  - computer chip cartridge
  - online resource
  - ...
- Microform carriers
  - aperture card
  - microfiche
  - microfiche cassette
  - ...
- Microscopic carriers:
  - microscope slide
  - other
- Projected image carriers:
  - film cartridge
  - film cassette
  - film reel
  - ...
- Stereographic carriers:
  - stereograph card
  - stereograph disc
  - other
- Unmediated carriers:
  - card	 
  - flipchart	 
  - roll	 
  - sheet	 
  - volume	 
  - object
  - other
- Video carriers:
  - video cartridge
  - videocassette	
  - videodisc
  - videotape reel
  - other
- Unspecified carriers:
  - unspecified


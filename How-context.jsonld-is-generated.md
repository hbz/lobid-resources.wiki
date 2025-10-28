[lobid-resources](http://lobid.org/resources/context.jsonld) uses http://lobid.org/resources/context.jsonld as context for the json to enable it to be RDF.


Since https://github.com/hbz/lobid-resources/commit/07d7cac25a60484c92430df6296d2edb5a770df5 the **JSON-LD context** is no longer build using the [Etikett Maker](https://github.com/hbz/lobid-resources/blob/master/src/main/java/de/hbz/lobid/helper/EtikettMaker.java).

Now the context needs to be updated/manipulated directly, for that add properties or otherwise change the file _./web/conf/context.jsonld_ (i.e. [the JSON-LD context](http://lobid.org/resources/context.jsonld).
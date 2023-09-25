[lobid-resources](http://lobid.org/resources/context.jsonld) uses http://lobid.org/resources/context.jsonld as context for the json to enable it to be RDF.
This **JSON-LD context** is build using the [Etikett Maker](https://github.com/hbz/lobid-resources/blob/master/src/main/java/de/hbz/lobid/helper/EtikettMaker.java) which loads the files from _src/main/resources/labels/_ directory and generates from their content the _./web/conf/context.jsonld_ (i.e. [the JSON-LD context](http://lobid.org/resources/context.jsonld) following some conventions, namely using `name` instead of `label` makes the labels exported to _context.json_.

The file _./web/conf/context.jsonld_ is commited to the repo to have nice diffs but **should never be manipulated directly**.

See https://github.com/hbz/lobid-resources/issues/1119 and https://github.com/hbz/lobid-resources/pull/899 for more background.
How to find particular XML records

1. place the XML file to "src/test/resources/alma/almaMarcXmlTestFiles.xml.tar.bz2"
2. adapt the AlmaTest in [AlmaMarc21XmlToLobidJsonTest.java](https://github.com/hbz/lobid-resources/blob/a7794a371ddb0eee8425e1b0ff366e9c8d8ea5a5/src/test/java/org/lobid/resources/AlmaMarc21XmlToLobidJsonTest.java#L57) to something like this: 

``  private static final String PATTERN_TO_IDENTIFY_XML_RECORDS = "tag=\"647\"";``

It's even possible to fish for more than one field with an OR pattern "`|`" like:

``  private static final String PATTERN_TO_IDENTIFY_XML_RECORDS = "tag=\"654\"|tag=\"656\"|tag=\"657\"|tag=\"662\"|tag=\"69X\""; ``


3. build and execute the AlmaTest: ``mvn clean install -DskipTests=true; mvn failsafe:integration-test -Dit.test=AlmaMarc21XmlToLobidJsonTest``
4. look in `src/test/resources/alma/` to see the single filtered XML records
5. if you have fished enough, break the AlmaTest by pressing `ctrl + c`, or wait till the end

(see https://github.com/hbz/lobid-resources/issues/1222 for details)

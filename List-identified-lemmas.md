# List identified lemmas

## List all identified lemmas

A report listing all lemmas (and their CITE URN) connected with text segments (and their CTS URN addresses). List the CITE URN, the word, its lemma, its CITE URN, ORCID identifier of the annotator, date of annotation.

+ **URL**: [croala.ffzg.unizg.hr/basex/cp/cp-lemmata](http://croala.ffzg.unizg.hr/basex/cp/cp-lemmata)
+ **RESTXQ script**: [scripts/restxq/restxq/pelagios-list-citelemmatized.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-list-citelemmatized.xq)
+ **XQuery function**: `cite:listlemmata(cite:getlemmata())` in [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm)

## Report count of identified lemmas in the corpus and individual documents

+ **URL**: [croala.ffzg.unizg.hr/basex/cp-cite-lemmata-summa](http://croala.ffzg.unizg.hr/basex/cp-cite-lemmata-summa)
+ **RESTXQ script**: [scripts/restxq/restxq/pelagios-list-lemmata-counts.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-list-lemmata-counts.xq)
+ **XQuery function**: `cp:count-lemmata()` in [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm)


## List all identified lemmas in a document, with counts of word forms

+ **URL**: [croala.ffzg.unizg.hr/basex/cp-cite-lemmata/urn:cts:croala:crije02.croala292491.croala-lat2w](http://croala.ffzg.unizg.hr/basex/cp-cite-lemmata/urn:cts:croala:crije02.croala292491.croala-lat2w) - for the document `urn:cts:croala:crije02.croala292491.croala-lat2w` (Ilija Crijević, Carmina)
+ **RESTXQ script**: [scripts/restxq/restxq/pelagios-list-lemmata-doc.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-list-lemmata-doc.xq)
+ **XQuery function**: `cp:group_lemmata($urn)` in [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm)


Follow the `LEMMA` link to see the CITE URN for the lemma. Follow the number to see occurrences of word forms in the document:

+ **URL**: [croala.ffzg.unizg.hr/basex/cpciteindex/urn:cts:croala:crije02.croala292491.croala-lat2w/urn:cite:croala:latlexent.lex515403744](http://croala.ffzg.unizg.hr/basex/cpciteindex/urn:cts:croala:crije02.croala292491.croala-lat2w/urn:cite:croala:latlexent.lex515403744) -- for the CITE URN `urn:cite:croala:latlexent.lex515403744`
+ **RESTXQ script**: [scripts/restxq/restxq/pelagios-index-lemma-doc.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-index-lemma-doc.xq)
+ **XQuery function**: `cp:index_lemmata($cts, $lemma_cite)` in [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm)

## Database and scripts

+ **DB**: `cp-cite-lemmata`; **calls DBs**: `cp-2-texts`, `cp-latlexents`
+ **XQuery to produce the db**: [cp-create-cite-lemmata.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cp-create-cite-lemmata.xq) (prototype, for Modruški, create from CSV); [cp-create-cite-lemmata-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cp-create-cite-lemmata-server.xq) (for server, create from XML); additional entries added by [add-croala-to-cp-latlexents-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/add-croala-to-cp-latlexents-server.xq)
+ **XQuery to test the db**: does it point towards the right information? [cite-lemma-get-context-and-lemma.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cite-lemma-get-context-and-lemma.xq)
+ A BaseX script to create (or update) dbs `cp-latlexents`, `cp-cite-lemmata`, `cp-latmorph` (for morphology features), using Github repository sources: [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs)
+ **Function to display table** `cite:listlemmata(cite:getlemmata())` - see the [scripts/repo/croalacite.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalacite.xqm) module
+ **RESTXQ function** to display the HTML page: [scripts/restxq/restxq/pelagios-list-citelemmatized.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-list-citelemmatized.xq)

## Format of the cp-latlexents DB

TBA

## Format of the cp-cite-lemmata DB

TBA

## Validation

TBA

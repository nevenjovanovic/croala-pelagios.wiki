# List identified lemmas

## List all identified lemmas

A report listing all lemmas (and their CITE URN) connected with text segments (and their CTS URN addresses). List the CITE URN, the word, its lemma, its CITE URN, ORCID identifier of the annotator, date of annotation.

+ **URL**: [croala.ffzg.unizg.hr/basex/cp/cp-lemmata](http://croala.ffzg.unizg.hr/basex/cp/cp-lemmata)

## Report count of identified lemmas

TBA

## List all identified lemmas in a document

TBA

## Report count of identified lemmas in a document

TBA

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

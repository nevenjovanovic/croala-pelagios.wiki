# List identified lemmas

**Objective**: prepare a report listing all CITE URN lemmas connected with CITE URN annotations. List the CITE URN, lemma, short description, number of CITE annotations connected. Make the number a link to all connected CITE URN annotations.

+ **URL**: `croala.ffzg.unizg.hr/basex/cp/cp-lemmata`
+ **DB**: `cp-cite-lemmata`; **calls DBs**: `cp-2-texts`, `cp-latlexents`
+ **XQuery to produce the db**: [cp-create-cite-lemmata.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cp-create-cite-lemmata.xq) (prototype, for Modruški, create from CSV); [cp-create-cite-lemmata-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cp-create-cite-lemmata-server.xq) (for server, create from XML); additional entries added by [add-croala-to-cp-latlexents-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/add-croala-to-cp-latlexents-server.xq)
+ **XQuery to test the db**: does it point towards the right information? [cite-lemma-get-context-and-lemma.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cite-lemma-get-context-and-lemma.xq)
+ A BaseX script to create (or update) dbs `cp-latlexents`, `cp-cite-lemmata`, `cp-latmorph` (for morphology features), using Github repository sources: [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs)
+ **Function to display table** TODO
+ **RESTXQ function** to display the HTML page TODO

## Format of the cp-latlexents DB

TBA

## Format of the cp-cite-lemmata DB

TBA

# Annotating system -- description of files

## Spreadsheets

For actual annotating work, we use Google Sheets. Each aspect (place, period, fictional status, linguistics) has a separate sheet.

The sheet for identifying **places referred to** has the following fields:

+ **Node ID**: number of word node in the XML database (could be hidden, as it is connected to the CTS URN)
+ **CITE Body URN** ending in *ana-nota-locus.NUMBER*: the address of the annotation which contains a URI of the identified place (one CTS URN can be connected with several CITE Body URNs)
+ **Label**: a string containing the word in the word node
+ **Context**: the sentence or the verses containing the node
+ [Place Qualifier](Place-qualifiers): *estlocus* with indices from X to 4
+ **CTS URN** address of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ **CITE Ana URN** of the text node in the analytical edition, ending in *loci.ana.NUMBER* (unique for each record; parts of multi-word place reference will be pointing to the same CITE Body URI)
+ **Date** when the annotation was created
+ **ORCID number** of the annotator
+ **Date** when the annotation was changed
+ **ORCID number** of the person which made the change
+ **Edit Summary** briefly describing reason for change
+ **Date** when the annotation was reviewed and approved
+ **ORCID number** of the reviewer
+ **Review Summary** briefly describing status of the note

The sheet for identifying **periods to which the place referred to belongs** has a setup which is almost identical:

+ **Node ID**
+ **CITE Body URN** ending in *ana-nota-period.NUMBER* (the address of the annotation which contains URI of the identified period of the place; one CTS URN can be connected with several CITE Body URNs)
+ **Label** (string containing the word in the word node)
+ **Context** (the sentence or the verses containing the node)
+ **CTS URN** of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ **CITE Ana URN** of the text node in the analytical edition, ending in *period.ana.NUMBER* (unique for each record; parts of multi-word place/period reference will be pointing to the same CITE Body URI)
+ **Date** when the annotation was created
+ **ORCID number** of the annotator
+ **Date** when the annotation was changed
+ **ORCID number** of the person which made the change
+ **Edit Summary** briefly describing reason for change
+ **Date** when the annotation was reviewed and approved
+ **ORCID number** of the reviewer
+ **Review Summary** briefly describing status of the note

The sheet for the **fictional status**:

+ **CITE Body URN** ending in *ana-nota-status.NUMBER* (the address of the annotation which contains URI of the identified fictional status of the place; one CTS URN can be connected with several CITE Body URNs)
+ **Label** (string containing the word in the word node)
+ **Context** (the sentence or the verses containing the node)
+ **CTS URN** of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ **CITE Ana URN** of the text node in the analytical edition, ending in *status.ana.NUMBER* (unique for each record; parts of multi-word place/period reference will be pointing to the same CITE Body URI)
+ **Date** when the annotation was created
+ **ORCID number** of the annotator
+ **Date** when the annotation was changed
+ **ORCID number** of the person which made the change
+ **Edit Summary** briefly describing reason for change
+ **Date** when the annotation was reviewed and approved
+ **ORCID number** of the reviewer
+ **Review Summary** briefly describing status of the note


The sheet for **linguistic features** contains morphological analysis prepared using Perseids:

TBA

## Indices

All indices can be consulted as sortable tables; they are populated from spreadsheets, updated daily. A separate page informs about the *sources* from which machine-actionable categories (with URNs) are taken.

### Index of CTS URNs

+ **DB name**: `cp-cts-urns`
+ **Create on server with script**: [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs); calls script [cp-cts-index-placename-into-db.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-cts-index-placename-into-db.xq)
+ **Structure**: top element `list`, contains elements `w`:
  + **@xml:id**: node-id number in the BaseX database
  + **@n**: the CTS URN of node in the edition
  + **@aex**: the CTS URN of the [analytical exemplar](http://cite-architecture.github.io/citemgr/specs/citeMgr/textAnalyzer/TextAnalyzer.html) of the edition
  + **text() node**: the word being commented on (for reasons of control)
  
### Index of CITE URNs

+ **DB name**: `cp-cite-urns`
+ **Create on server with script**: [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)
+ **Structure**: top element `list`, contains elements `w`:
  + **@n**: the CTS URN of node in the edition
  + **@citeurn**: the CITE URN of annotation
  + **@citeaex**: the CTS URN of the [analytical exemplar](http://cite-architecture.github.io/citemgr/specs/citeMgr/textAnalyzer/TextAnalyzer.html) of the edition (this one, or the `@aex` in the database above, is probably redundant)
  + **text() node**: the word being commented on (for reasons of control)


### Index of places

+ **DB name**: `cp-loci`

### Index of periods

+ **DB name**: `cp-aetates`

### Index of fictional statuses

### Indices of grammatical categories

+ **DB name**: `cp-latlexents`; holds lemma entries and short definitions for Latin words in the collection (and others)
+ **Create on server with script**:  [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs); calls [create-cp-latlexent-from-perseus-csv-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/create-cp-latlexent-from-perseus-csv-server.xq) and [add-croala-to-cp-latlexents-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/add-croala-to-cp-latlexents-server.xq)
+ **Structure**: `csv / record / entry`; there are two files in the db, one from the Perseus Lexical Inventory, another from CroALa
+ **Entries**:
    + CITE URN of the record
    + lemma
	+ short definition
	+ status (*proposed, review*)
	+ redirect
	+ created by
	+ reviewed by
    + date created
	+ date reviewed

+ **DB name**: `cp-latmorph`; holds codes and descriptions of morphological features of Latin words (mostly nominal forms)
+ **Create from XML**: latmorph.xml
+ **Create on server with script**:  [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)
+ **Structure**: `csv / record / entry`
+ **Entries**:
    + CITE URN of the feature combination (for example, "noun, singular, feminine, accusative")
    + morphology code according to the [Perseus / Arethusa tagset](https://github.com/PerseusDL/treebank_data/blob/master/v2.1/Latin/TAGSET.txt)
	+ Latin description of the feature combination (for example, "nomen, singularis, femininum, accusativus")


+ **DB name**: `cp-cite-lemmata`; holds lemmatizing annotations of individual segments (words) in our editions
+ **Create from XML**: cite-lemmata.xml
+ **Create on server with script**: [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)

+ **DB name**: `cp-cite-morphs`; holds morphological annotations of individual segments (words) in our editions
+ **Create from XML**: cp-morphs-annotations.xml
+ **Create on server with script**:  [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)



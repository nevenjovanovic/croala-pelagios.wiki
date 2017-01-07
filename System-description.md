# Annotating system: description of files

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

## The main text collection

+ **DB name**: `cp-2-texts`
+ **Create with script**: [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs) (works both locally and on the server); at the same time calls the script [cp-cts-index-placename-into-db.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-cts-index-placename-into-db.xq) to create an index of the CTS addresses (see below)
+ **Structure**: TEI XML documents, tokenized into words; some are contained in `w` elements, others in `name` and `placeName`. Some analyses are in `ana` attributes

## Indices

All indices can be consulted as tables. They are populated from spreadsheets, updated regularly. A separate page informs about the *sources* from which machine-actionable categories (with URNs) are taken.

### Index of CTS URNs

+ **DB name**: `cp-cts-urns`
+ **Create on server with script**: [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs); creation of the CTS index happens with script [cp-cts-index-placename-into-db.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-cts-index-placename-into-db.xq)
+ **Structure**: top element `list`, contains elements `w`:
  + **@xml:id**: node-id number in the BaseX database
  + **@n**: the CTS URN of node in the edition
  + **@aex**: the CTS URN of the [analytical exemplar](http://cite-architecture.github.io/citemgr/specs/citeMgr/textAnalyzer/TextAnalyzer.html) of the edition
  + **text() node**: the word being commented on (for reasons of control)
+ **Test with**: 
+ **Validate with**: 

Example:

```xml

<wlist>
  <w xml:id="699" 
  n="urn:cts:croala:crije01.croala789994.croala-lat2w:front1.div1.opener1.s1.w7" 
  aex="urn:cts:croala:crije01.croala789994.croala-lat2w.lexis:front1.div1.opener1.s1.w7" 
  ana="estlocus4" 
  creator="http://orcid.org/0000-0003-1457-7081">Colociensium</w>

```
  
### Index of CITE URNs

+ **DB name**: `cp-cite-urns`
+ **Validate XML with**: [schemas/cpciteurns.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cpciteurns.rng)
+ **Create with script**: [scripts/xq/cp-db/cp-createciteana.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/cp-createciteana.xq) (from data in collections `cp-cts-urns` and `cp-2-texts`)
+ **Structure**: top element `list`, contains elements `w`:
  + **attribute xml:id**: unique identifier of node
  + **attribute citeurn**: unique CITE URN of annotation
  + **attribute locusurn**: unique CITE URN of placeness annotation
  + **n attribute**: the CTS URN of node in the edition
  + **ana attribute**: qualification of "placeness" of the text segment
  + **citeaex attribute**: the CTS URN of the [analytical exemplar](http://cite-architecture.github.io/citemgr/specs/citeMgr/textAnalyzer/TextAnalyzer.html) of the edition (this one, or the `@aex` in the database above, is probably redundant)
  + **creator**: the ORCID identifier of the annotator
  + **form node**: the word being commented on (for reasons of control)
  + **context node**: context from the edition (to optimize speed)

Example:

```xml

<list>
<w xml:id="ana699" 
citeurn="urn:cite:croala:loci.ana699" 
locusurn="urn:cite:croala:loci.estlocus699" 
n="urn:cts:croala:crije01.croala789994.croala-lat2w:front1.div1.opener1.s1.w7" 
ana="estlocus4" 
citeaex="urn:cts:croala:crije01.croala789994.croala-lat2w-toponym:front1.div1.opener1.s1.w7" 
creator="http://orcid.org/0000-0003-1457-7081">
    <form>Colociensium</form>
    <context>Ludouicus Tubero Dalmata abbas Gregorio Fregepani Colociensium pontifici salutem dicit</context>
  </w>

(...)

</list>

```

### Index of places

Unique identifications of places being referred to in the CroALa texts, with URIs to linked open data information elsewhere on the internet (Pleiades, Wikipedia).

+ **DB name**: `cp-loci`
+ **XML source**: [cpplaces2.xml](https://github.com/nevenjovanovic/croala-pelagios/raw/master/csv/loci/cpplaces2.xml)
+ **Validate XML with**: [schemas/cpplaces.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cpplaces.rng)
+ **Create db with script**: [scripts/bxs/create-cp-loci.bxs](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/bxs/create-cp-loci.bxs) (pull from Github repo)
+ **Test with**: [scripts/xq/testing/test-cp-places.xqm](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/xq/testing/test-cp-places.xqm)
+ **Structure**: `list / record/@citeid / nomen , label , uri/@citeurn , creator , datecreated`;
  + `@citeid`: unique ID starting with `locid`: `locid12214`  (primary key, five-digit number)
    + `nomen`: Latin lemma of the place name
    + `label`: main standard name used in the linked open data source
    + `uri`: URI of the linked open data source (foreign key)
    + `citebody`: five-digit unique ID reference, part of the CITE URN
       + `@citeurn`: full CITE URN identifying our annotation about the place, for example `urn:cite:croala:loci.locid12214`
	+ `creator`: full URL of the annotator's ORCID identifier: `http://orcid.org/0000-0002-9119-399X`
	+ `datecreated`: creation date, in international date format: `2016-09-03`

Example:

```xml

<list>
  <record citeid="locid00435">
    <nomen>Sanctus Sixtus</nomen>
    <label>San Sisto Vecchio (Roma)</label>
    <uri>http://www.wikidata.org/wiki/Q2736770</uri>
    <citebody citeurn="urn:cite:croala:loci.locid00435">00435</citebody>
    <creator>http://orcid.org/0000-0002-9119-399X</creator>
    <datecreated>2016-09-03</datecreated>
  </record>

(...)

</list>

```

### Index of periods

Unique identifications of periods being referred to in the CroALa texts, with URIs to linked open data information elsewhere on the internet (Perio.do, Wikipedia, CroALa).

+ **DB name**: `cp-aetates`
+ **XML source**: [aetates-id-novae-2.xml](https://github.com/nevenjovanovic/croala-pelagios/raw/master/csv/aetates/aetates-id-novae-2.xml)
+ **Validate XML with**: [schemas/cpperiods.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cpperiods.rng)
+ **Create db with script**: [scripts/bxs/create-cp-aetates.bxs](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/bxs/create-cp-aetates.bxs) (pull source XML from the Github repo)
+ **Test with**: [scripts/xq/testing/test-cp-places.xqm](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/xq/testing/test-cp-places.xqm)
+ **Structure**: `list / record/@xml:id / label , uri/@citeurn , creator , datecreated`;
  + `@xml:id`: unique ID starting with `aetas`: `aetas09901`  (primary key, five-digit number)
    + `label`: main standard name
    + `citebody`: five-digit unique ID reference, part of the CITE URN
       + `@citeurn`: full CITE URN identifying our annotation about the place, for example `urn:cite:croala:loci.aetas09901`
    + `description`: brief definition of the period
	+ `uri`: URI of the linked open data source (foreign key)
	+ `creator`: full URL of the annotator's ORCID identifier: `http://orcid.org/0000-0002-9119-399X`
	+ `datecreated`: creation date, in international date format: `2016-09-03`

Example:

```xml

<list>
<record xml:id="aetas09901">
    <label>Classical mythology 1 (from Chaos to the Titans)</label>
    <citebody citeurn="urn:cite:croala:loci.aetas09901">09901</citebody>
    <description>Chaos; The formation of the earth; Ouranos and Gaia give birth to the Titans.</description>
    <uri>http://croala.ffzg.unizg.hr/basex/aetates/urn:cite:croala:aetates.aetas09901</uri>
    <creator>http://orcid.org/0000-0001-5515-6545</creator>
    <datecreated>2016-11-21</datecreated>
  </record>

(...)

</list>

```

### Indices of grammatical categories

+ **DB name**: `cp-latlexents`; holds lemma entries and CITE URNs for Latin words; homonyms, names are not distinguished; one canonical form is chosen, orthographical variants are not noted
+ **Validate XML with**: [schemas/cplatlexents.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cplatlexents.rng)
+ **Create DB with script**:  [create-cp-latlexents.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexents.bxs)
+ **Structure**: `list / record/@citeid / lemma/@citeurn , creator , datecreated`; some 50,000 entries come from the Perseus Lexical Inventory, others from CroALa
+ **XML source**: [csv/croala-latlexents-2.xml](https://github.com/nevenjovanovic/croala-pelagios/raw/master/csv/croala-latlexents-2.xml)
+ **Entries**:
    + `@citeid`: unique ID, `lex515398740` (primary key)
	+ `lemma`: lemma (all upper-case), format `SUCCESSIO`
	  + `@citeurn`: unique ID in the form of CITE URN, `urn:cite:croala:latlexent.lex515398740`
	+ `creator`: URL of the annotator's ORCID identifier, if known; format `http://orcid.org/0000-0001-5515-6545`
    + `datecreated`: date created, if known; international date format `2016-10-31`

Example:

```xml

<list>
  <record citeid="lex515398740">
    <lemma citeurn="urn:cite:croala:latlexent.lex515398740">'ST</lemma>
    <creator>https://www.wikidata.org/wiki/Q639661</creator>
    <datecreated>2016-10-24</datecreated>
  </record>

(...)

</list>

```

+ **DB name**: `cp-latmorph`; holds codes and descriptions of morphological features of Latin words (mostly nominal forms)
+ **Validate XML with**: [schemas/cplatmorph.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cplatmorph.rng)
+ **XML source**: [csv/latmorph.xml](https://github.com/nevenjovanovic/croala-pelagios/raw/master/csv/latmorph.xml)
+ **Create the DB with script**:  [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)
+ **Structure**: `list / record/@citeid / morphcode/@citeurn , label`
+ **Entries**:
    + `record/@citeid`: unique ID of the morphology combination, last part of the CITE URN, format `morph4857901` (primary key)
    + `morphcode`: morphology code according to the [Perseus / Arethusa tagset](https://github.com/PerseusDL/treebank_data/blob/master/v2.1/Latin/TAGSET.txt), format `n-s---fa-`
    + `morphcode/@citeurn`: CITE URN identifier of the feature combination (for example, "noun, singular, feminine, accusative"), format `urn:cite:croala:latmorph.morph4857901.1`
	+ `label`: Latin description of the feature combination, format `nomen, singularis, femininum, accusativus`
	+ `creator`: ORCID identifier
	+ `datecreated`

Example:

```xml

<list>
  <record citeid="morph1">
    <morphcode citeurn="urn:cite:croala:latmorph.morph1.1">n-s---fa-</morphcode>
    <label>nomen, singularis, femininum, accusativus</label>
    <creator>http://orcid.org/0000-0002-9119-399X</creator>
    <datecreated>2016-09-03</datecreated>
  </record>

(...)

</list>

```

## Annotations of textual segments

### Annotations of lemmata

+ **DB name**: `cp-cite-lemmata`; holds lemmatizing annotations of individual segments (words) in our editions
+ **Create from XML**: [csv/cite-lemmata.xml](https://github.com/nevenjovanovic/croala-pelagios/raw/master/csv/cite-lemmata.xml)
+ **Create on server with script**: [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)

### Annotations of morphological analysis

+ **DB name**: `cp-cite-morphs`; holds morphological annotations of individual segments (words) in our editions
+ **XML source**: cp-morphs-annotations.xml
+ **Create on server with script**:  [create-cite-dbs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cite-dbs.bxs)

### Annotations of place identifications

+ **DB name**: `cp-cite-loci`; holds annotations identifying places mentioned in individual segments (words) in our editions
+ **XML source**: [cp-cite-loci.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/loci/cp-cite-loci.xml)
+ **Update XML source from CSV** with script: [scripts/xq/cp-db/update-cp-cite-loci.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/update-cp-cite-loci.xq) (pull CSV files from Github repo)
+ **Create DB with script** (pulling the XML source file from Github repo): [scripts/bxs/create-cp-cite-loci.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-cite-loci.bxs)
+ **Validate with**: [schemas/cpciteloci-record.rng](https://github.com/nevenjovanovic/croala-pelagios/blob/master/schemas/cpciteloci-record.rng)
+ **Test with**: [test-cp-cite-loci.xqm](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/xq/testing/test-cp-cite-loci.xqm)
+ **Create on server with script**: `cp-cite-loci.sh`, calls script `create-cp-cite-loci.bxs`

Structure of place identifications file:

```xml

<list>
  <record xml:id="ana967754">
    <citeurn>urn:cite:croala:loci.ana967754</citeurn>
    <citelocus>urn:cite:croala:loci.locid56070</citelocus>
    <ctsurn>urn:cts:croala:bunic02.croala1761880.croala-lat2w:front.app2.rdg2.div.head.app.rdg1.w8</ctsurn>
    <creator>http://orcid.org/0000-0001-5515-6545</creator>
  </record>
  (...)
</list>

```

`Citeurn` field identifies the annotation (a CITE URN). `Citelocus` points to the identified place (a CITE URN). `Ctsurn` points to the text segment (a CTS URN). `Creator` identifies the annotator.

How to update place identifications:

1. Run Bash script `convert-xlsx-loci.sh` (for example, `./convert-xlsx-loci.sh /home/neven/rad/croalapelagiosxml/csv /home/neven/rad/croalapelagiosxml/oznaceno/`); the script pulls XLSX files with identifications of places from our Google Spreadsheet directory
2. Copy the CSV files from the target directory (`.../oznaceno` in the example above) to the `csv/loci` directory in the repository; for example, `rsync -avzP /home/neven/rad/croalapelagiosxml/oznaceno/*-loci-id.csv /home/neven/rad/croala-pelagios/csv/loci/`
3. Pull, Commit, Push to update the Github version of the repository
4. Run `scripts/xq/cp-db/update-cp-cite-loci.xq`, which writes results to file `csv/loci/cp-cite-loci.xml`
5. Pull, Commit, Push
6. Validate and test



### Annotations of period identifications

TBA

## Annotations of phrases (multiword expressions)

TBA

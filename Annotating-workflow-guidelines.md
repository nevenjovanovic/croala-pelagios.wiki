# CroALa index locorum: annotating workflow

## Preparing for annotation

### Annotators

Annotators will be identified by their [ORCID number](http://orcid.org/). The ones which don't yet have an ORCID account should [register there](https://orcid.org/register).

Also, much of the annotating work will be done in [Google Docs](https://www.google.com/docs/about/), especially in [Google Sheets](https://www.google.com/sheets/about/), so the annotators should have a Google account too.

### Texts

We use CTS URNs to point at segments (passages etc.) of specific texts. The first step is to check whether a string found automatically -- from the index to the printed book -- is really a place name. If it is so, the `w` element at the CTS URN can be replaced with a `placeName` element. A special problem are the multi-word place names such as "Alba Iulia".

### Producing an edition tokenized into sentences and words

This step can be done automatically, via a number of XQuery scripts. TBA

### Checking whether found strings are really place names

To increase accuracy, the passage where a potential place name occurs should be read by a human annotator. We aid the annotator by displaying the sentence in which the place name occurs.

### Displaying context of a place name

The context for a place name (the sentence in which it occurs) is displayed by a RESTXQ script, as a web page; for example, [urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10](http://croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10).

### Updating the "loci" edition

Three outcomes are possible: a simple, one-to-one correspondence of a word and a place name; a word which is not a place name; and a place name which actually consists of two (or more) words.

### Adding the finished "loci" edition to the collection

### Populating a Google Spreadsheet for annotation from the "loci" edition

# Annotating place names

The [list of CTS URNs](http://croala.ffzg.unizg.hr/basex/cp/list) shows which URNs of possible place names are available. The RESTXQ displaying the page is produced by [pelagios-list-urn.xq](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/scripts/restxq/restxq/pelagios-list-urn.xq) script.

From any CTS URN, for example from [urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10](http://croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10), a passage containing the possible place name can be reached.

## Phase 1: decide whether a word is a place name

A [Google Spreadsheet](https://docs.google.com/spreadsheets/d/18gPOBCoZlY4vuQyXiQilUIvAQNuO74AP1_Y02WZ98oQ/edit?usp=sharing), produced by several XQueries, displays (1) the word which is a potential place name; (2) value of the `estLocus` attribute, stating whether the word is a place name or not; (3) the context of the word; (5) the CTS of the segment in a `loci` edition.

See an example, for Marko Marulić's *Carmina*: [marulic-carmina-loci](https://docs.google.com/spreadsheets/d/1Q10zj3KurkSSxjumaThp2Cj9_xNyHQ0Bla1E7Eu8iPs/edit?usp=sharing).

A sample, as CSV:

```csv

Spalati,estlocusX,Domino Ioanni Baptistę de Molino Spalati prętori bene merito,urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text4.body.div.div9.head.w6
Spalatina,estlocusX,"Gaudeat felix Spalatina plebes,",urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text8.body.div.div3.l13.w3
Spalatinę,estlocusX,Gloria non leuior Spalatinę contigit urbi:,urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text3.body.div.div12.l5.w4
Stymphalidas,estlocusX,"Stymphalidas domat arcus aues tinnitus et ęris,",urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text2.body.div.div2.l9.w1
Tartara,estlocusX,Diffindens terras Tartara et ima ciens.,urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text8.body.div.div1.sp14.l36.w3
Tempe,estlocusX,Hęc illis iocunda domus: non Tempe lacusque,urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text5.body.div.div4.l5.w6
Thalia,estlocusX,"Et recinet dulci nostra Thalia sono,",urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text5.body.div.div24.l10.w5
Thalia,estlocusX,Hactenus hęc. Ipsos nunc nostra Thalia salutat,urn:cts:croala:marulic-m.carmina.croala-lat.loci:text.group.text7.body.div.div1.l81.w6

```

In this phase, **the task** of the annotator is to read the context (consulting the source edition and relevant literature if necessary), to decide whether the word is a place name, and change the `estlocusX` value as appropriate.

Because of various ambiguities which may be encountered in the texts, we will be using the following scale for `estlocus`:

* 0: not a place name -- actually a name of an agent in the text (for example, *Adriano* or *Alphei* in Marulić's list), or a false positive -- a wrongly identified common word (for example, *Idem* in Marulić)
* 1: a clear reference to a named place
* 2: reference a place name which consists of several words (for example, *Valle*, part of *Valle Surda*, but also *Spalatinę* which has to be connected with *urbi*)
* 3: an indirect reference which nevertheless clearly denotes a place (for example, a metonymy: persons for place -- *Transit ad Hispanos*, or an allusion or antonomasia -- *postquam Insubrum... peruenit ad urbem*)
* 4: all unclear, ambiguous cases (e. g. toponymics or attributes denoting place of origin: *Hieronymi de Lucaris Spalatensis*, *Stymphalidas aues*, *Phlegreę pugnę*; or denotations of offices: *archiepiscopi Spalatensis*; or references to entities which are places and persons at the same time -- as often happens in Ovid's *Metamorphoses*: *In scopulos Chirona tibi fuge, nauita, uersum*)

## Phase 2: produce a CITE object for a place name

The list annotated with `estlocus` references will be downloaded, timestamped, the annotator will be identified. The list will be reviewed, and the necessary changes made in the `loci` XML edition.

Then a new Google Sheet will be created, containing, this time:

* the word to be annotated
* its context
* a CITE Object URN for the annotation
* a CITE Body URN for the annotation content
* a label (string, a word or words) identifying the place being referred to
* a URI of the place; see [How to choose a place URI](Choose-place-URI)

Annotators will first check whether a place appears in existing annotations, using the [List of identified places](List-identified-places). If a place **has already been identified**, the existing CITE Body URN should replace the CITE Body URN in the record.

If a place **has not yet been identified**:

+ the existing CITE Body URN should be kept
+ a label for the place should be added
+ a URI for the place should be added

If you are **not sure what to do** (it's OK not to be sure, and scholarly):

+ the existing CITE Body URN should be kept
+ instead of the label, the word `REVIEW` should be added
+ the cell for the URI should be left empty

## Phase 3: identify the period of the place reference

TBA

## Phase 4: identify the fictional status of the place reference

TBA

## Phase 5: identify the linguistic features of the place reference

TBA

## From the Pelagios 3 Principles

Source: [Pelagios 3 Google Doc](https://docs.google.com/document/d/14_cUJ7nNK__eFldeqsomgDpIhDjoDdpg0mUhbbT-fpM/edit).

1. Tag names but not categories:  
e.g. Mount `Aetna`   (NOT  `Mount Aetna`)


2. Don’t tag articles or prepositions UNLESS the toponym cannot be properly understood without it.  
e.g. the `Brigantes`, OR  `al-Andaluz`, (NOT `the Brigantes`, al-`Andaluz`)
 
3. Don’t tag place references inserted by modern translators or editors, such as footnotes, clarifications or summary titles.


4. Descriptive place names (including those containing prepositions or definite articles) are OK :
e.g. `ad aras`, `the Stone Tower`


5. Tag multiple parts of a single name as one place reference, but alternative names as multiple references:  
e.g. `Segida also surnamed Augurina`, 
       BUT `Troy`, also called `Ilion`.


6. Ethnoi SHOULD be tagged where they are used as shorthand for the territory they occupy. They SHOULD NOT be tagged where they are being referred to as an agent in a narrative.  
e.g. Beyond the River `Ister` are the `Marcomanni`
BUT the Marcomanni crossed the `Ister`.




# CroALa index locorum: annotating workflow

## Preparing for annotation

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

A [Google Spreadsheet](https://docs.google.com/spreadsheets/d/18gPOBCoZlY4vuQyXiQilUIvAQNuO74AP1_Y02WZ98oQ/edit?usp=sharing), produced by several XQueries, displays (1) ID of node in the `cp` database (used to order the entries in sequence); (2) the word which is a potential place name; (3) a Boolean field for deciding whether the word is a place name (1, `true`) or it is not (0); (4) the context of the word; (5) the CTS of the segment in the `loci` edition; (6) the CITE URN of the analysis.

A sample, as CSV:

```csv

591,Colociensium,=TRUE(),Ludouicus Tubero Dalmata abbas Gregorio Fregepani Colociensium pontifici salutem dicit,urn:cts:croala:tubero.commentarii.croala-loci:front1.div1.opener1.s1.placeName7,urn:cite:croala:loci.591
1480,Dalmatae,=TRUE(),Ludouici Tuberonis Dalmatae abbatis Commentariorum de temporibus suis liber primus,urn:cts:croala:tubero.commentarii.croala-loci:body1.1.head1.s1.placeName3,urn:cite:croala:loci.1480
1648,Europae,=TRUE(),"Felicioribus ingeniis ad exequendam historiam materiam subiecturus, scribendique facultatem praebiturus, statui amicorum hortatu, quae temporibus meis memoratu digna euenere in hac maxime parte Europae, quam Pannonii et Turcae, eorumque accole ac finitimi incolunt, carptim assumpta literis mandare, quamquam aliarum quoque nationum res, ubicunque nos locus admonuerit, silentio non praetermittemus.",urn:cts:croala:tubero.commentarii.croala-loci:body1.1.div1.p1.s1.placeName24,urn:cite:croala:loci.1648
1660,Pannonii,=TRUE(),"Felicioribus ingeniis ad exequendam historiam materiam subiecturus, scribendique facultatem praebiturus, statui amicorum hortatu, quae temporibus meis memoratu digna euenere in hac maxime parte Europae, quam Pannonii et Turcae, eorumque accole ac finitimi incolunt, carptim assumpta literis mandare, quamquam aliarum quoque nationum res, ubicunque nos locus admonuerit, silentio non praetermittemus.",urn:cts:croala:tubero.commentarii.croala-loci:body1.1.div1.p1.s1.placeName26,urn:cite:croala:loci.1660

```

**The task** of the annotator is to read the context, decide whether the word is a place name, and change the Boolean field value accordingly.

Various ambiguities may arise. A preliminary analysis suggests this scale:

* 0: not a place name (name of an agent in the text)
* 1: a place name
* 2: a place name consisting of several words (should be changed in the edition)
* 3: a metonymy clearly denoting place (persons for place)
* 4: unclear, ambiguous (borderline metonymy)

## Phase 2: produce a CITE object for a place name

## Phase 3: identify the place name in space, time, and language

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




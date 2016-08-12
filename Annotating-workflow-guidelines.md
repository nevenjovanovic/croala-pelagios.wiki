# CroALa index locorum: annotating workflow

## Preparing for annotation

We use CTS URNs to point at segments (passages etc.) of specific texts. The first step is to check whether a string found automatically -- from the index to the printed book -- is really a place name. If it is so, the `w` element at the CTS URN can be replaced with a `placeName` element. A special problem are the multi-word place names (such as "Alba Iulia" or "Aegaeum mare").

### Producing an edition tokenized into sentences and words

This step can be done automatically, via a number of XQuery scripts.

### Checking whether found strings are really place names

To increase accuracy, the passage where a potential place name occurs should be read by a human annotator. We aid the annotator by displaying the sentence in which the place name occurs.

### Displaying context of a place name

The context for a place name is displayed by a RESTXQ script, as a web page.

### Updating the "loci" edition

Three outcomes are possible: a simple, one-to-one correspondence of a word and a place name; a word which is not a place name; and a place name which actually consists of two (or more) words.

### Adding the finished "loci" edition to the collection

### Populating a Google Spreadsheet for annotation from the "loci" edition

# Annotating place names

The [list of CTS URNs](http://croala.ffzg.unizg.hr/basex/cp/list) shows which URNs of possible place names are available. The RESTXQ displaying the page is produced by [pelagios-list-urn.xq](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/scripts/restxq/restxq/pelagios-list-urn.xq) script.

From any CTS URN, for example from [urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10](http://croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10), a passage containing the possible place name can be reached.

## Phase 1: decide whether a word is a place name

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




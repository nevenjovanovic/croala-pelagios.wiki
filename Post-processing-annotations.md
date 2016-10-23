# Post-processing annotations with scripts

## After the Phase 1

The completed annotations spreadsheet will be exported as CSV, and the `estlocus` annotations will be transferred to the `loci` XML edition. The nodes marked as `estlocus0` will be removed from the collection of places. The nodes marked as `estlocus2` will have to be examined by a human, because another word in the sentence has to be marked as a place reference as well.

The ambiguous cases, marked as `estlocus4`, will have to be reinterpreted later.

From nodes marked as `estlocus1, estlocus3, estlocus4` a new spreadsheet will be prepared, to be annotated with CITE Object URNs for places, periods, fictional status, and linguistic features.

A similar spreadsheet will be prepared from the `estlocus2` nodes, but after marking the additional words.

We will deal first with linguistic features.

### Google Spreadsheet for morphological annotations

Data in these spreadsheets will be used to connect with the `cp-latlexents` (combined from `cp-latlexent` and `cp-croala-latlexents`) and `cp-latmorph` databases.

Sheet **Radna verzija**

The fields:

+ estLocus (place reference qualification); protected
+ Nomen (the word); protected -- use to sort in alphabetical order
+ Textus (context); protected
+ LEMMA (yellow) -- to be edited by annotators
+ LEMMA CITE URN (green) -- to be edited by annotators (connection to the `cp-latlexents` db)
+ MORPH CITE URN (blue grey) -- to be edited by annotators (connection to the `cp-latmorph` db)
+ ANNOTATOR INITIALS (blue) -- to be edited by annotators
+ CTS URN; protected
+ SEQUENCE; protected -- use to sort in document order

The timestamp (date) will be added when the annotations are converted into a database table.

Sheet **Uvoz**

To be populated from the Github repository, using the formula such as `=IMPORTDATA("https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/csv/bunic-loci-morphology.csv")`.

## After the Phase 2

TBA

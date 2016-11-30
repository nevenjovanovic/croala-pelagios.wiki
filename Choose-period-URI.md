# How to choose a URI for a period

Contrary to places, for periods there are not many URI sources. We rely mainly on the PeriodO dataset. [PeriodO](http://perio.do/) is "is a gazetteer of scholarly definitions of historical, art-historical, and archaeological periods", intending to ease "the task of linking among datasets that define periods differently".

As periods in PeriodO are regionally dependent, there are no particularly good solutions for certain regions (for example, for what is today Croatia). Some creativity is required.

The periods **already used in CroALa Pelagios** can be consulted here: [croala.ffzg.unizg.hr/basex/cp-aetates](http://croala.ffzg.unizg.hr/basex/cp-aetates).

## Periods of the mythical time

To the PeriodO dataset we have added two sets of "imaginary" periods. The first one, prepared by Alexander Simrell, covers ages of Greek and Roman mythology; the second, compiled by Neven Jovanović, deals with the part of Biblical history which is today, by consensus, considered legendary. Both sets of periods can be seen in [croala.ffzg.unizg.hr/basex/cp-aetates](http://croala.ffzg.unizg.hr/basex/cp-aetates).

# Choosing a URI for a period, more detailed instructions

## Annotating a segment with a period URI

Each annotator has a spreadsheet, in which two fields should be filled out for each row:

1. `AETATIS CITE URN` -- add just the five-digit number (without the `aetas` prefix) from the [croala.ffzg.unizg.hr/basex/cp-aetates](http://croala.ffzg.unizg.hr/basex/cp-aetates), or from the `aetates-id-novae` spreadsheet (see below)
2. `ANNOTATOR INITIALS` -- as usual, AS or AŽ or NČ or NJ or ZS

Please, *do not add anything else to these fields* (asterisks, comments, combinations of initials). This is a problem for later automatic processing. If an internal comment is needed, use column "J" to add it.

## Adding a new URI to the collection

If a period should be added to the `aetates-id-novae` spreadsheet, there are two possible approaches.

### A period exists in PeriodO and should be added to our list

+ Add a new row, filling out the following fields:
    1. `citebody` -- it should begin with `aetas` and the number should be unique. The annotators can use the same sets of numbers which were assigned to them for places
    2. `label` -- add a short description of the period, in English
	3. `uri` -- copy the URI from PeriodO; their URIs have the form `http://n2t.net/ark:/99152/p03wskdf7wk` (they start with `http://n2t.net/ark:/`, and in PeriodO they follow the word "Permalink")
	4. `creator` -- the annotator's ORCID identification URI
	5. `date created` -- current date

### A period does not exist in Period0

+ Add a new row as above, supplying your own short description (`label`). The description should include, if possible, years for beginning and end of the period.
+ For `citebody` and `uri`, choose a number from your assigned range as you would do for a PeriodO period; start with `aetas`, too
+ The `uri` should have the format `http://croala.ffzg.unizg.hr/basex/aetates/urn:cite:croala:aetates.aetasNNNNN` (NNNNN is a five-digit number), for example, `http://croala.ffzg.unizg.hr/basex/aetates/urn:cite:croala:aetates.aetas09901`. Do not worry because the URL currently points nowhere, that is, there is nothing at that address; we will add the content there as soon as possible


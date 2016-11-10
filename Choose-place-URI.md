# Add an annotation identifying a place

## Introduction

Places are usually denoted by names. However, different places may have same names, or a place may be referred to by several names. To unambiguously state *which* place is being referred to in the passage we are commenting on, we want to use a URI of a place -- its [Uniform Resource Identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). URIs make it easier to refer to places (and other resources) by machines, and outside the original context of reference. For example, using URIs we may collect references to a certain place from different documents, even from different document collections, regardless of the *linguistic form* such references take. We may discover URIs ourselves, by reading and comparing them.  But, of course, it is much easier, quicker, and accurate when computers do that for us.

## Annotation procedure

1. Open the Google Spreadsheet you have been assigned
2. Select a `estlocus1` record for the first round, `estlocus3` for the second one
2. Identify the place mentioned in the record
2. In the "LOCI CITE URN" column (the fifth one), enter **just the five-digit number** from the CITE URN of the place identification; for example, if the *Basilica di Sant'Ambrogio, Milano* has been assigned our CITE URN `urn:cite:croala:loci.id.loc14996`, you enter only the `14996` part
5. Repeat with the next `estlocus1`

Example of a row before annotation:

estlocus | verbum | textus  | lemma |  Loci CITE URN | Annotavit | CTS URN | Sequentia 
----- | ----- | ------ | ------ | ------ | ------ | ----- | -------
estlocus1|Iordanem | Iordanem , loto sacra fluenta Deo ?	 | Jordanes | 99999 | ANNOTATOR |	urn:cts:croala:crije02.croala292491.croala-lat2w:body.div1.div1.l264.w1 | 9214

Example of a row after annotation:

estlocus | verbum | textus  | lemma |  Loci CITE URN | Annotavit | CTS URN | Sequentia 
----- | ----- | ------ | ------ | ------ | ------ | ----- | -------
estlocus1|Iordanem | Iordanem , loto sacra fluenta Deo ?	 | Jordanes | 12345 | NJ |	urn:cts:croala:crije02.croala292491.croala-lat2w:body.div1.div1.l264.w1 | 9214

### Upute za komentiranje (Croatian version)

1. U dokumentu `...loci-id` (npr. `marulic-loci-id`) treba popuniti **Loci nomen**, latinsko ime mjesta koje se spominje na određenom mjestu; za `Sithonio`, lema `Sithonius`, **Loci nomen** *Sithone*
2. Zatim treba popuniti **Loci CITE URN** -- za *Sithone*, dodati onu peteroznamenkastu brojčanu oznaku koja se već nalazi na [croala.ffzg.unizg.hr/basex/citelocus/Si](http://croala.ffzg.unizg.hr/basex/citelocus/Si)... 
   3. Ako takve **ima** (treba provjeriti)
   3. Ako provjera pokaže da je **nema**, treba u svoj spreadsheet unijeti jednu od brojki koje su za vas kao komentatora rezervirane (npr. `38501` - *bez razmaka*)
   4. Ako identifikacije mjesta **nema** na [croala.ffzg.unizg.hr/basex/citelocus/Si](http://croala.ffzg.unizg.hr/basex/citelocus/Si), treba URI potražiti u Pleiades ili Wikidata resursima mjesta
       5. Ako u Pleiades ili Wikidata **ne možete naći** odgovarajući URI... 
	      6. Otvorite "tiket" na [croala-pelagios/issues](https://github.com/nevenjovanovic/croala-pelagios/issues)
       5. Ako je identifikacija mjesta **nađena**, pređete u Google Spreadsheet `loci-id-novi` i popunjavate novi red:
          1. latinsko ime mjesta
	      2. uobičajeno ime mjesta (prvo na Wikidata ili Pelagios)
	      3. `http` URL adresa izvora (stranice s Pleiades/
Wikidata podacima); za Sithone: `https://pleiades.stoa.org/places/507462`
	      4. u rubriku `citebody` unesete **Loci CITE URN** koji ste dodijelili u svome `...loci-id` spreadsheetu
	      5. u rubriku `creator` upišete svoj ORCID broj



## Choosing a place URN

Check whether a place already has a CITE URN assigned in *CroALa index locorum*: use the URL [citelocus/](http://croala.ffzg.unizg.hr/basex/citelocus/ZZZZ). After the `/` slash, add first letters of the Latin place name; for example [citelocus/Pat](http://croala.ffzg.unizg.hr/basex/citelocus/Pat).

Expect the following outcomes:

1. The place already has a CITE URN in our table
2. The place does not have a CITE URN

The first case is simple: select the five-digit numeric part of the CITE URN and paste it into the relevant field of your Google Spreadsheet.

### The place to be annotated does not have a CITE URN

If a CITE URN for the place is missing, you have to choose a URI and add it to our CITE URN Spreadsheet catalog.

### How to choose a URI

There are many repositories of URIs for places. For the *CroALa index locorum*, we look for URIs in the following sources, in the following order:

1. Pleiades for ancient places (see [What are Pleiades URIs?](https://pleiades.stoa.org/help/what-are-pleiades-uris))
2. Wikipedia and Wikidata for places missing in Pleiades and for modern places (see [Wikidata:Data access](https://www.wikidata.org/wiki/Wikidata:Data_access))
3. Other sources: [Library of Congress](http://id.loc.gov/authorities/names.html), etc. (as necessary) Please, **discuss the missing URI with the team** using Github issues!

On Pleiades, a button will help you to copy the **Canonical URI for this page**. Paste the whole URI into the "URI" field.

![Pleiades screenshot - canonical URI](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/pleiades-iordanes.png)

The Wikidata pages are conveniently reachable through the link "Wikidata item" in the left column of the relevant Wikipedia page.

![Zagreb Wikipedia page screenshot - Wikidata link](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/wikipedia-wikidata-zg.png)

On the Wikidata page for the place (in our case, Zagreb), choose the URL of the page.

![Zagreb wikidata page screenshot](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/wikidata-zg.png)

### What to do if a place is not listed in the standard sources

As it is not possible to predict what will be missing, it will be best if we shared knowledge and ideas using [Github issues](https://github.com/nevenjovanovic/croala-pelagios/issues). Describe what you need, how you are looking for it -- and the others will, hopefully, offer further suggestions.

## Add the newly discovered URI to our spreadsheet catalog

Our catalog is also a Google Spreadsheet, similar to the one used for lemmata. Here is a screenshot:

![Index locorum spreadsheet catalog](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cp-loci-novi-spreadsheet.png)

From the catalog spreadsheet we are rebuilding our database of place URNs. The database will be refreshed every day, so you only have to check the last entries in the spreadsheet, those of the day before. If the place identification you are looking for is still missing, you have to add a new entry to the spreadsheet.

Fill out the fields like this:

+ **nomen**: canonical Latin form of the name
+ **label**: main form used in data at the URI you have chosen
+ **uri**: URI (URL address) of the resource you have chosen, starting in `http://`
+ **citebody**: unique five-digits identification number of your new entry, starting from `89173` and growing incrementally - add 1 for each new entry
+ **creator**: your initials (will be replaced by your ORCID ID); one of AŽ, AS, NJ, NČ, ŽS
+ **datecreated**: the field will be filled in automatically, when you add your initials to the **creator** field

![Adding a new entry to the spreadsheet catalog](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cp-loci-add-new.png)

# Summary: the algorithm

In brief:

1. Add place identification for each of your textual segments
2. If an identification exists, select its five digits and paste in the `Loci CITE URN` field
3. If there is no suitable identification, create a new one
4. Add the new one (Latin lemma, standard name, URI, your initials) to the `loci-id-novi` Google Spreadsheet
5. In case of doubt, open an issue!

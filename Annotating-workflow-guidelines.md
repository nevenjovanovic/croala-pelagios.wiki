# CroALa index locorum: annotating workflow

## Preparing for annotation

### Annotators

Annotators will be identified by their [ORCID number](http://orcid.org/). The ones which don't yet have an ORCID account should [register there](https://orcid.org/register).

Also, much of the annotating work will be done in [Google Docs](https://www.google.com/docs/about/), especially in [Google Sheets](https://www.google.com/sheets/about/), so the annotators should have a Google account too.

### Texts

We use CTS URNs to point at segments (passages etc.) of specific texts. The first step is to check whether a string found automatically -- from the index to the printed book -- is really a place name. If it is so, the `w` element at the CTS URN can be replaced with a `placeName` element. A special problem are the multi-word place names such as "Alba Iulia".

More technical information on manipulating the XML files for CTS compliance can be found in [Produce specialized CTS-compatible editions](Produce-specialized-CTS-editions).

# Annotating place names

## Phase 1: decide whether a word is a place name

A Google Spreadsheet displays (1) the word which is a potential place name; (2) value of the `estLocus` attribute, stating whether the word is a place name or not; (3) the context of the word; (5) the CTS of the segment in a `loci` edition.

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

When the work is done, the annotations will be [post-processed by automated scripts](Post-processing-annotations) to prepare the next phase.

## Phase 2: produce a CITE object for a place name

The list annotated with `estlocus` references will be downloaded, timestamped, the annotator will be identified. The list will be reviewed, and the necessary changes made in the `loci` XML edition.

Then a new Google Sheet will be created, containing, for this phase, cases of `estlocus1`, with the following information:

* the word to be annotated
* its context
* a CITE Object URN for the annotation
* a CITE Body URN for the annotation content
* a label (string, a word or words) identifying the place being referred to
* a URI of the place

Annotators will first check whether a place appears in existing annotations, using the [List of identified places](List-identified-places). If a place **has already been identified**, the existing CITE Body URN should replace the CITE Body URN in the record.

If a place **has not yet been identified**:

+ the existing CITE Body URN should be kept
+ a label for the place should be added
+ a URI for the place should be added; see [How to choose a place URI](Choose-place-URI)

If you are **not sure what to do** (it's OK not to be sure, and scholarly):

+ the existing CITE Body URN should be kept
+ instead of the label, the word `REVIEW` should be added
+ the cell for the URI should be left empty

### Phase 2a: identify types of places

For buildings; TBA.

## Phase 3: identify the period of the place reference

From the list annotated in Phase 2, a list for annotating periods of places will be produced (again as a Google Sheet). Its organization will be similar to the list of places:

* the word to be annotated
* its context
* a CITE Object URN identifying the annotation
* a CITE Body URN for the annotation content
* a label (string, a word or words) identifying the period which is being referred to
* a URI of the period; see [How to choose a period URI](Choose-period-URI)


Annotators will first check whether a period appears in existing annotations, using the [List of identified periods](List-identified-periods). If a period **has already been identified**, the existing CITE Body URN should replace the CITE Body URN in the record.

If a period **has not yet been identified**:

+ the existing CITE Body URN should be kept
+ a label for the place should be added
+ a URI for the place should be added (from [perio.do](http://perio.do/))

If you are **not sure what to do** (it's OK not to be sure):

+ the existing CITE Body URN should be kept
+ instead of the label, the word `REVIEW` should be added
+ the cell for the URI should be left empty

## Phase 4: identify the fictional status of the place reference

TBA

## Phase 5: identify the linguistic features of the place reference

Words signifying places have their linguistic dimension, which we want to annotate as well. Here are some short instructions, and detailed descriptions can be found in the following two chapters:

+ [Choose lemma URI](Choose-lemma-URI.md)
+ [Choose morphology URI](Choose-morphology-URI.md)

### Phase 5a: identify the lemma

Decide what would be a dictionary entry for your Latin word. Then check whether the entry already has a CITE URN assigned. To find out, add the entry, or its first few letters, to the following URL address: `http://croala.ffzg.unizg.hr/basex/cite/`.

For example, if we need the CITE URN for "Romae" (whose lemma is *Roma*), we would use the URL [croala.ffzg.unizg.hr/basex/cite/Roma](http://croala.ffzg.unizg.hr/basex/cite/Roma), or even [croala.ffzg.unizg.hr/basex/cite/Rom](http://croala.ffzg.unizg.hr/basex/cite/Rom) (selecting the appropriate entry, if several were found).

### If there is a CITE URN for a lemma

Just copy the appropriate CITE URN from the results page and paste it in the required field (spreadsheet cell) of your working spreadsheet. Selecting and copying can be done by clicking on the icon beside the URN.

### If lemma does not have a CITE URN

If a word does not have a CITE URN lemma assigned, you have to create one.

There is [a catalog spreadsheet](https://docs.google.com/spreadsheets/d/1JQlXarL8FInepzDdMH1Fehb9BUPVJ50NrbvIX4fMDX4/edit?usp=sharing) designed to hold new lexical entries and their newly assigned CITE URNs (that is, URNs for *lemmata*, for canonical lexical forms, and not for the things, or places, signified by these words).

The CITE URN of lexical entries you will be creating should have the following form (`NUMBER` stands for any number):

```bash

urn:cite:croala:latlexent.lexNUMBER.1

```

A concrete example:

```

urn:cite:croala:latlexent.lex3771.1

```

So, a complete new entry should look like this:

| URN | Latin lemma | Short description | Created by | Created on |
| --- | ----- | ----------------- | -------- | ---------- |
| urn:cite:croala:latlexent.lex4171.1 | Venetiae | Name of a city in Italy | orcid.org/0000-0002-9119-399X | 2016-09-27 |

Again, to make clear that we are describing a *word*, and not a *thing*, always use phrases such as "Name of a city in...", "A personal name...".

The spreadsheet is designed to automatically check whether the URN you have assigned is unique, and report "Invalid content" if it is not. Then you should change the numeric part of the URN (before ".1").

The "Created on" field will be filled in automatically after you add your ORCID identifier to the previous field.

Having entered the record and ensured that the URN is unique, you may copy the new CITE URN into the required field in your working spreadsheet.

#### Questions of orthography and derivation

What to do when our form differs only slightly from the one already in the dictionary?

Orthographical variants do not count, but phonetic ones do. *Ymola* is the same as *Imola* and *Hungaria* is the same as *Vngaria*; we can assume that these words were pronounced in the same way (in the period when they were written down). Differences in sound require a new CITE URN entry: *Vianna* is not the same as *Vienna*, *Rhodus* is not the same as *Rhodos*.

If in doubt, just create a new lexical entry.

Proper nouns derived from adjectives (*Adriaticum*, *Carnicum*) are considered separate lexical entries. In the same way, adjectives derived from proper nouns (*Vissegradensis* and *Vissegradiensis*) should be given separate lexical entries.

### Phase 5b: identify morphological features

After adding the CITE URN for lemma, you should add another URN for morphological features of the word.

Morphological features are part of speech (most often: noun, adjective) and its relevant categories -- in the case of noun and adjective forms: number, gender, case (and degree for adjectives).

We have predefined all possible combination of features and assigned each one its own CITE URN.

The combinations can be selected using the menu at the CroALa Pelagios [Partes orationis page](http://croala.ffzg.unizg.hr/basex/static/citelatmorph.html): "drill down" the menu (follow the arrows pointing to the right, make adequate choices) until you came to the CITE URN such as [urn:cite:croala:latmorph.morph.82.1](http://croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:latmorph.morph.82.1). Use the icon beside the URN to copy it, and paste it into the relevant cell in the spreadsheet.

If there is a problem, report it to NJ.

#### Questions

TBA

### Phase 5c: identify toponomastic features

TBA



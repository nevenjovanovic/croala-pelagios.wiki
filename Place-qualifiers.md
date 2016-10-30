# Place Qualifiers

For each potential place reference in CroALa / Pelagios, there are six levels of annotator's certainty:

+ refers to a place: **1** (*estlocus1*)
+ part of a multi-word reference (*Alba* in *Alba Regia*, *Asia* in *Asia Minor*, *Scythia* in *Scythia Asiatica*, *Italiae* in *urbes Italiae*): **2**
+ a rhetorical (figurative) way of referring to a place, such as metonymy, metaphor, personification: **3**
+ it's complicated: **4**
+ does not refer to a place: **0**
+ an automatically added starting placeholder, not yet annotated by a human: **X**

## Words with multiple references

Examples of multiple references:

+ **Nouae Vrbis arx** refers to the citadel and to the place *Nova Urbs*
+ **Auerni ad amnes** refers to the rivers of Hades and to Hades itself
+ **maritima Dalmatia** refers to the whole region and to its coastal part (similar: *Dalmatiae regio*, referring to a particular region of Dalmatia)
+ **Istriae et Dalmatiae maritimae urbes**: refers to Istria, to Dalmatia, and to their cities (four references in all)

Diagram of the situation:

![Diagram of Averni ad amnes: Averni has multiple references](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios-multiple-references.png)

## Words which are partial references

Words marked as **2** (*Alba* in *Alba Longa* or *Alba Regia*, *Italiae* in *urbes Italiae*) have to be connected with other parts of their phrase -- their CITE URN annotations must point to the same CITE URN place and CITE URN period annotations (while each part of the phrase receives a separate CITE lemma and morphological annotation).

Simple diagram of the situation (taking into account just the place and period identifications):

![Diagram of Albam Longam, simple](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios-partial-simple.png)

A more complex situation, with place, period, lemmas and morphology:

![Diagram of Albam Longam, complex](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios.png)

Annotating of partial references is done with the support of a special CroALa Pelagios page which lists each word from the sentence (or verse) alongside with their CTS URNs.

The workflow:

1. Open the URL of the sentence / line with the *estlocus2* reference, for example, the sentence containing the word *Alba* (which you have marked as *estlocus2*)
2. Read the sentence or the verse, find the remaining parts of the place reference phrase
2. For each word in the phrase with a place reference (for example, *Regia*), select the CTS URN
4. Add the CTS URN and the word as a new row in the *estlocus2* spreadsheet
5. Add the place identification CITE URN which is **the same as the one of the original word** marked with *estlocus2*; all parts of the phrase should point to the same identified place (for lemmatization and morphological analysis, each part of the phrase will be assigned a different CITE URN)

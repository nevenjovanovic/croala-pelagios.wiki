# Place Qualifiers

For each potential place reference in CroALa / Pelagios, there are six levels of annotator's certainty:

+ refers to a place: **1** (*estlocus1*)
+ part of a multi-word reference (*Alba Regia, urbes Italiae*): **2**
+ a rhetorical (figurative) way of referring to a place, such as metonymy, metaphor, personification: **3**
+ it's complicated: **4**
+ does not refer to a place: **0**
+ an automatically added starting placeholder, not yet annotated by a human: **X**

## Words with multiple references

## Words which are partial references

Diagram of the situation:

![Diagram of Albam Longam](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios.png)

Words marked as **2** (*Alba Longa, Alba Regia, urbes Italiae*) have to be connected with other parts of their phrase. This is done using a special page which lists each word from the sentence (or verse) alongside with their CTS URNs.

The workflow:

1. Open the URL of the sentence / line with the *estlocus2* reference, for example, the sentence containing the word *Alba* (which you have marked as *estlocus2*)
2. Read the sentence or the verse, find the remaining parts of the place reference phrase
2. For each word in the phrase with a place reference (for example, *Regia*), select the CTS URN
4. Add the CTS URN and the word as a new row in the *estlocus2* spreadsheet
5. Add the place identification CITE URN which is **the same as the one of the original** *estlocus2* word -- all parts of the phrase should point to the same identified place (for lemmatization and morphological analysis, each part of the phrase will be assigned a different CITE URN)

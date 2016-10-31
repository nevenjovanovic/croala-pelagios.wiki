# Place qualifiers

For each potential place reference in CroALa / Pelagios, there are six levels of annotator's certainty:

+ refers to a place: **1** (*estlocus1*)
+ part of a multi-word reference (*Alba* in *Alba Regia*, *Asia* in *Asia Minor*, *Scythia* in *Scythia Asiatica*, *Asiae* in *urbes Asiae*): **2**
+ a rhetorical (figurative) way of referring to a place, such as metonymy, metaphor, personification: **3**
+ it's complicated: **4**
+ does not refer to a place: **0**
+ an automatically added starting placeholder, meaning "possible place reference, but not yet annotated by a human": **X**

## Two levels of part-whole relations in place references

The category *estlocus2* leads us to consider more closely composite references to places. Here we were helped by the [discussions on RDF ontologies modeling of part-whole relations](https://www.w3.org/2001/sw/BestPractices/OEP/SimplePartWhole/) and by [Ian Davis's experiments with representing time in RDF](http://blog.iandavis.com/2009/08/representing-time-in-rdf-part-5/).

They composite references seem to be of two kinds. The first one is actually a composite **name**, consisting of several parts but denoting a single place (*Alba Longa*). The second kind is a reference to several **things** at once -- to the part and to its whole (*urbes Asiae* refers to the "cities of Asia" on one level, and to Asia as an entity at another). The two can be combined, as in *Asia Minor*, a composite name for a part of the continent.

To annotate these relations, we introduce categories *parsNominis* ("partOfName" or, more freely, "partOfPhrase") and *parsRei* ("partOfThing").

### Multiword names and their parts

The category *parsNominis* enables us to annotate [multiword expressions](https://en.wikipedia.org/wiki/Multiword_expression): lexemes consisting of several individual lexemes. In our case, multiword expressions are either place names or place references composed of several words, either *Alba Longa* or *Asiae urbes*. We can produce the following annotations (the CITE URNs are made up, and the representation is simplified) -- please, bear in mind that each word is uniquely identified by its CITE URN, so the pairs of "Italiae", "Asiam" and "Minorem" always point toward the same segments of the text in our edition:

Nota | Verbum | Pars | Descriptio
---------|--------|------|------
`urn:cite:croala:loci.ana.nota.23334` | Albae | parsNominis | `urn:cite:croala:latlexent.lex55243.1`
`urn:cite:croala:loci.ana.nota.23335` | Longae | parsNominis | `urn:cite:croala:latlexent.lex55243.1`
`urn:cite:croala:latlexent.lex55243.1` | Alba Longa | phrasisTota | -
`urn:cite:croala:loci.ana.nota.41110` | urbes | parsNominis | `urn:cite:croala:latlexent.lex38242.1`
`urn:cite:croala:loci.ana.nota.41111` | Asiae | parsNominis | `urn:cite:croala:latlexent.lex38242.1`
`urn:cite:croala:latlexent.lex38242.1` | urbes Asiae | phrasisTota | -

Note that we treat *Alba Longa* and *urbes Asiae* as individual entities with respective CITE URNs `urn:cite:croala:latlexent.lex55243.1` and `urn:cite:croala:latlexent.lex38242.1`. When necessary, the annotators [add such multiword expressions to our inventory](https://github.com/nevenjovanovic/croala-pelagios/wiki/Annotating-workflow-guidelines#if-lemma-does-not-have-a-cite-urn).

A nested diagram shows what linguistic information is available (and reachable by queries) for each part and for the whole of the phrase *urbes Asiae*.

![Urbes Asiae as parts of phrase, with linguistic annotation](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios-partwhole-3-nested-lexical.png)

In a similar way, when the text offers only a fragmentary, shortened reference -- for example, Ludovik Crijević Tubero sometimes uses "Alba" for "Alba Regia" -- our annotation can point towards the complete multiword expression:

Nota | Verbum | Pars | Totum
---------|--------|------|------
`urn:cite:croala:loci.ana.nota.16661` | Albae | parsNominis | `urn:cite:croala:latlexent.lex11243.1`


The CITE URN `urn:cite:croala:latlexent.lex11243.1` will have among its content the basic lexical description not of "Alba", but of "Alba Regia".

### Whole things and their parts

Once we have annotated the lexical phrases, we can add annotations for things (places) they refer to. In the following example, descriptions of places "Alba Longa", "urbes Asiae", and "Asia" are behind their respective CITE URNs in the *Descriptio* column.

Nota | Verbum | Pars | Descriptio
---------|--------|------|------
`urn:cite:croala:latlexent.lex55243.1` | Alba Longa | resTota | `urn:cite:croala:locusent.loc5656.1`
`urn:cite:croala:latlexent.lex38242.1` | urbes Asiae | parsRei | `urn:cite:croala:locusent.loc2233.1`
`urn:cite:croala:loci.ana.nota.32223` | Asiae | resTota | `urn:cite:croala:locusent.loc4240.1`

In this way, while two text segments *Alba* and *Longa* have been assigned only one CITE URN for place identification (`urn:cite:croala:locusent.loc5656.1`, through the *Alba Longa* lexical entity), the text segment *Asiae* has **two** place identifier annotations pointing towards it -- one via the *urbes Asiae* (`urn:cite:croala:locusent.loc2233.1`), another via the word itself (`urn:cite:croala:locusent.loc4240.1`). A query can be written saying "show me all place identifier annotations which point towards this particular CTS URN at any level" (directly or indirectly).

Again, we illustrate this with the diagram of "urbes Asiae" identified as things.

![Urbes Asiae as parts of a thing, with topographical annotation](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios-partwhole-4-nested-things.png)

The approach enables us to annotate the *less widely established* composite place references. "Maritima Dalmatia" and "Scythia Asiatica" are technical terms in the context of Ludovik Crijević Tubero's *Commentarii* -- they occur repeatedly and the author treats them as self-explanatory. While one CITE URN identification will be connected with "Dalmatia" or "Scythia", another, referring to certain *parts* of these topographical things, will be connected with "maritima Dalmatia" and "Scythia Asiatica" as lexical entities (in the case of "Asiatica", we can even imagine the *third* CITE URN, pointing towards the thing Asia).

### Discussion

A question remains: which places are identified by general references to *urbes* or *amnes* ("cities", "rivers") as parts of multiword expressions (*urbes Asiae*, *amnes Averni*)? At the moment, I believe that they are not *places* in exactly the same sense as *Asia* or *Alba Longa*, so we don't want to provide their *locations* as identification. The locations have already been sufficiently identified by their being *parsRei* of Asia and Avernus.

What has to be identified by our annotation is *the subject represented* by the "cities of Italy" and "rivers of the Underworld".  Here we are lucky to have the [Iconclass classification system](http://www.iconclass.nl/about-iconclass/what-is-iconclass) to rely on. For example. Iconclass has the (unsurprising) categories [ideal city](http://www.iconclass.org/rkd/25II10/) and [river](http://www.iconclass.org/rkd/25H213/), but also, for more adventurous annotators, [hell represented as landscape](http://www.iconclass.org/rkd/11T11/).

Finally, what are these exercises good for? The laborious process of annotating will eventually, when the toil is over, enable us to take a step back and ask of our texts questions as: *what does Italy consist of for Nikola Modruški in his funeral speech for Pietro Riario, and what does it consist of for Ludovik Crijević Tubero in his historiography*? *what is the landscape of hell made of for Jakov Bunić*? As a literary scholar, I consider such questions interesting.

## Words with multiple references

Examples of multiple references:

+ **Nouae Vrbis arx** refers to the citadel and to the place *Nova Urbs*
+ **Auerni ad amnes** refers to the rivers of Hades and to Hades itself
+ **maritima Dalmatia** refers to the whole region and to its coastal part (similar: *Dalmatiae regio*, referring to a particular region of Dalmatia)
+ **Istriae et Dalmatiae maritimae urbes**: refers to Istria, to Dalmatia, and to their cities (four references in all)

Diagram of the situation:

![Diagram of Averni ad amnes: Averni has multiple references](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios-multiple-references.png)

### Workflow for multiple references

TBA

## Words which are partial references

Words marked as **2** (*Alba* in *Alba Longa* or *Alba Regia*, *Italiae* in *urbes Italiae*) have to be connected with other parts of their phrase -- their CITE URN annotations must point to the same CITE URN place and CITE URN period annotations (while each part of the phrase receives a separate CITE lemma and morphological annotation).

A simple diagram of the situation (taking into account just the place and period identifications):

![Diagram of Albam Longam, simple](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios-partial-simple.png)

A more complex view of the situation, taking into account place, period, lemmas and morphology:

![Diagram of Albam Longam, complex](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cite-pelagios.png)

Annotating of partial references is done with the support of a special CroALa Pelagios page which lists each word from the sentence (or verse) alongside with their CTS URNs.

### Workflow

1. Open the URL of the sentence / line with the *estlocus2* reference, for example, the sentence containing the word *Alba* (which you have marked as *estlocus2*)
2. Read the sentence or the verse, find the remaining parts of the place reference phrase
2. For each word in the phrase with a place reference (for example, *Regia*), select the CTS URN
4. Add the CTS URN and the word as a new row in the *estlocus2* spreadsheet
5. Add the place identification CITE URN which is **the same as the one of the original word** marked with *estlocus2*; all parts of the phrase should point to the same identified place (for lemmatization and morphological analysis, each part of the phrase will be assigned a different CITE URN)

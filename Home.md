# CroALa index locorum
An index of place names in Croatian Latin texts, produced as a set of XML databases searchable by XQueries. For current statistics of the system, see the [live report](http://croala.ffzg.unizg.hr/basex/cp-locorum-numeri).

## Rationale and strategy

The goal is to prepare a significant number of annotated index entries to the Croatian Latin texts collected in CroALa.

We are indexing place names.

In a printed book, an index entry consists of a name (with basic disambiguation information, if necessary), and a list of locations -- for example, "Roma, urbs: 123, 456, 789". Entries in our *index locorum* are different in several aspects.

1. They contain very precise linguistic disambiguation information (not only "Roma", but "Roma, noun, feminine, singular, nominative)
2. The information **qualifies** and **identifies** three aspects of a word in a text:
  1. the word as a place name, with a specific level of clarity (or complexity) of reference
  2. the place name as a historical (temporal) reference: place as a cultural construct, dependent on the historical context
  3. the word as a linguistic entity (for example, a noun in the ablative case)
3. Source for all information is consensus of the scholarly community or of the team; source is itself referenceable and citable (as a URL)
4. The scholars who connected the information and reviewed the annotation are themselves identified (for that we are using [Orcid](http://orcid.org/))
5. The annotation is expressed in a machine-actionable format (XML, CSV, eventually also RDF)
6. The annotation is made accessible over the internet
7. The set of annotations is published as Open Data, under a CC license

We consider the procedure outlined above an algorithm of a scholarly interpretation. It is of exactly the same kind that is usually articulated in commentaries or learned notes. Our interpretations are, however, different in form. They are prepared not for the medium of print and for immediate (and flexible) human decoding by reading, but for the medium of the World Wide Web and for primary consumption (and transformation) by machines and their software. We hope that, eventually, these machinic "users" will be developed not by our team and with our goals and contexts in mind, but by other people, and hopefully for purposes unanticipated by this project.


## Sources

We are annotating a test set of five Neo-Latin texts. They are taken from the Croatiae auctores Latini collection. A special edition of each text has been prepared: texts are segmented (tokenized) into individual words, each word of the edition is assigned a [CTS URN](http://cite-architecture.github.io/ctsurn/) reference.

[Croatiae auctores Latini (CroALa)](http://croala.ffzg.unizg.hr) is published by the Faculty of Humanities and Social Sciences, University of Zagreb, from 2009. It is a peer-reviewed, freely available scholarly digital collection of Latin texts by Croatian and other authors connected with people and region of today's Croatia. The collection comprises works from the Middle Age until the Modern Period; the oldest text currently included is the epitaph of Queen Jelena, from 976, while the latest, a collection of Latin poems by Ivan Golub, first appeared in 1984. CroALa publishes both literary and non-literary texts, both prose and poetry, both short works and the longer ones, works of high literary value and trivial documents. Approximately 20,000 pages, 5 million words, and 450 documents make CroALa the largest extant collection of Croatian Latin.

The XML versions of CroALa texts are freely available under a CC-BY license; they are published on Github, in a [TEI XML](https://doi.org/10.5281/zenodo.50692) and, additionally, in a [CTS-compatible TEI XML version](https://doi.org/10.5281/zenodo.159090).

### The texts

The texts for the pilot project were chosen to demonstrate variety in genres and approaches to places.

+ History: Ludovik Crijević Tubero, [Commentarii de temporibus suis](http://croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:crije01.croala789994.croala-lat2w), Dubrovnik, c. 1525
+ Epic: Jakov Bunić, [De raptu Cerberi](http://croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:bunic02.croala1761880.croala-lat2w), Dubrovnik, c. 1490
+ Oratory: Nikola Modruški, [Funerary oration for Cardinal Pietro Riario](http://croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:nikolamodr01.croala1394919.croala-lat2loci), Rome, 1474
+ Poetry: Marko Marulić, [Carmina](http://croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:marul01.croala754085.croala-lat2w), Split, c. 1500 and Ilija Crijević, [Carmina](http://croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:crije02.croala292491.croala-lat2w), Dubrovnik, c. 1500


# How to read and use

Here are some introductory [statistics on annotated segments](http://croala.ffzg.unizg.hr/basex/cp-locorum-numeri) in the pilot corpus of five texts.

A complete annotation looks like this: [croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:loci.ana973041](http://croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:loci.ana973041). Part of the URL after `basex/cite/` is the CITE URN; by changing it, you may navigate to each individual annotation.

Annotations, retrieved by a query, are structured as a table.

+ The first column shows the annotation URN (CITE URN)
+ The second displays the URN of the annotated segment (CTS URN, which is linked to basic information on the context)
+ In the third column there is the actual word that is being annotated
+ The fourth column displays the number of existing annotations
+ The fifth lists the contents of the annotations:
  + certainty level
  + lemma
  + morphology
  + the identified place
  + the identified period

Everywhere the URL links lead to relevant linked data source, if possible.

![Colchon: example of a complete annotation](https://github.com/nevenjovanovic/croala-pelagios/raw/master/img/cp-complete-annotation.png)


## The annotated aspects

I. `estlocus`: "Placeness" of a word referring to a place (similar to the [structured indications of uncertainty](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/CE.html#CECERT) in TEI XML)
  1. A list of segments annotated as [estlocus1](http://croala.ffzg.unizg.hr/basex/cp-loci/corpus/estlocus1) in the whole corpus
  2. A list of segments annotated as [estlocus2](http://croala.ffzg.unizg.hr/basex/cp-loci/corpus/estlocus2) in the whole corpus
  3. A list of segments annotated as [estlocus3](http://croala.ffzg.unizg.hr/basex/cp-loci/corpus/estlocus3) in the whole corpus
  4. A list of segments annotated as [estlocus4](http://croala.ffzg.unizg.hr/basex/cp-loci/corpus/estlocus4) in the whole corpus
  5. A list of segments annotated as [estlocus0](http://croala.ffzg.unizg.hr/basex/cp-loci/corpus/estlocus0) (not a place reference) in the whole corpus

For more on this issue in detail, click [here](https://github.com/nevenjovanovic/croala-pelagios/wiki/Place-qualifiers).

II. Unique identification of the place being referred to (space)

Once we decide that a word we have isolated belongs to one of four types of places, we will be able to venture on into seeing what kind of place it denominated. A real, physical place is what comes naturally to one's mind: river Padus, Mt. Ida, Pierian Mountains or regions of Attica, Aonia and Lykia, to mention some of them. Of course, there is the eternal Rome or Split in Dalmatia. In these cases, we are able to link names of places to particular locations using the [Pleiades](https://pleiades.stoa.org/) tools. For example:

        [Padus](https://pleiades.stoa.org/places/393469)

        [Split](https://pleiades.stoa.org/places/197524)

So far so good. But what about Orcus or Phlegethon? They are places, too, despite the fact that we cannot pinpoint their physical location. Or what to do when Olympus does not name a mountain in Greece, but starry sky above us? This class of place names had led us to consider the notion of imaginary place, and indeed, imaginary places make the second largest group of places in our corpus. It is only logical that in some cases we could not have turned to Pleiades to annotate these place names. We choose to do two things instead: first, we search through the [Wikidata](https://www.wikidata.org/w/index.php?title=Wikidata:Main_Page&oldid=400496920) and use its data, when available. Second, we can create our own place name with URIs and brief descriptions of each of these places. A Wikidata example:

       Olympus [sky (celestial dome)](https://www.wikidata.org/wiki/Q527)

III. Unique identification of the period to which the place belongs (time)

The fact that the places we have to identify and annotate come from the texts created in the Renaissance highlights one very important feature in our analysis: the relation between place and time. Poet Marulic mentions a number of places linked to particular persons that we can identify in time. Thus, we know that when Marulic mentions the island of Pharus, it is not a rather general physical location of an island in the Central Adriatic sea. On the contrary, it is a very specific place, carrying with it very particular features of the age of Renaissance. The same can be said about a number of other places: Rome is neither just a town in Italy or the capital city of the classical ages. With more or less precision we are able to specify particular time frame for each of our physical place. To do that, we have used the [PeriodO](https://test.perio.do) tool. Where PeriodO cannot help us with particular temporal data, we also build our own time [database](http://croala.ffzg.unizg.hr/basex/aetates).

But...many of our place names pertain to places from Greek and Roman mythology. Those places do not exist in real time, but their imaginary time can also be modeled into periods. For example, we know that in the Greek mythology the age of the Titans precedes the period of Olympian gods. Also, we know that the Seven against Thebes came before Odysseus' return home. This kind of knowledge allows us to create labels for imaginary time and structure them as [database](http://croala.unizg.ffzg.hr/basex/aetates) for imaginary time.

A place, in our view, is determined by its _placenes_, its physical location AND time.
 
IV. Linguistic (lexical and morphological) properties of a word referring to a place (vocabulary and grammar)

A look at our morphological annotations shows that here we decided to go for more detail. Instead of only annotating a place name as _nomen_, we opted to specify if the word was a proper noun or adjective, if it was in singular or plural and to determine its case. Our choice of this particular annotation helps us later to be very specific in dealing with category [estlocus2](https://github.com/nevenjovanovic/croala-pelagios/wiki/Place-qualifiers).

## General overviews

Sets of annotations can also be approached "from above", from overviews of items in general categories.

Such general reports are described here:

+ [List identified places](List-identified-places)
+ [List identified periods](List-identified-periods)
+ [List identified lemmas](List-identified-lemmas)
+ [List identified morphological features](List-identified-morphology)

We are preparing some [exploratory data analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) too. The first step is to learn how many occurrences of each category we have annotated. For the "placeness certainty level" this can be seen here: [placeness certainty by document](http://croala.ffzg.unizg.hr/basex/cp-eda/estlocus).

Another approach is through [text visualizations](Text-visualizations): which segments (words) of the text are annotated? Are they grouped or dispersed?

# The system

Spreadsheets and helper indices that we are using for annotation are described on the page [System Description](System-description).



## Updating procedures

+ [Updating workflow](Updating-workflow) (see also [System Description](System-description)).


## Annotating workflow

The annotators work in spreadsheets from which sheets will be exported as CSV files.

For more details, see the [Annotating Workflow Guidelines](Annotating-workflow-guidelines) page.

## Publishing workflow

Each annotation will be recorded first as a row in a table; the CSV file will be transformed to RDF using Python's [rdflib](https://pypi.python.org/pypi/rdflib), to be interconnected with other Pelagios gazetteers according to the [Pelagios Guidelines](https://github.com/pelagios/pelagios-cookbook/wiki/Pelagios-Gazetteer-Interconnection-Format). We will then publish a VoID description of the collection.

For more details, see the [Publishing Workflow Description](publishing-workflow-description) page.

The scripts we are using are described in [scripts](Scripts).

# Interesting problems

We have also encountered some [interesting problems](Interesting-problems).

# Useful links

Theory, practice etc.

See the [Links](links) page.

# The team

University of Zagreb, Faculty of Humanities and Social Sciences, Department of Classical Philology:

* [Neven Jovanović](https://orcid.org/0000-0002-9119-399X)
* [Nina Čengić](https://orcid.org/0000-0002-0438-6049)
* [Željka Salopek](https://orcid.org/0000-0003-1457-7081)
* [Alexander Simrell](https://orcid.org/0000-0001-5515-6545)
* Luka Špoljarić
* [Anamarija Žugić](https://orcid.org/0000-0002-2135-6343)



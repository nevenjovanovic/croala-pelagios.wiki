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
[Croatiae auctores Latini (CroALa)](http://croala.ffzg.unizg.hr), a digital collection

## The system

Spreadsheets and helper indices that we are using for annotation are described on the page [System Description](System-description).

General reports are described here:

+ [List identified places](List-identified-places)
+ [List identified periods](List-identified-periods)
+ [List identified lemmas](List-identified-lemmas)
+ [List identified morphological features](List-identified-morphology)

### Updating procedures

+ [Updating workflow](Updating-workflow) (see also [System Description](System-description)).

## The team

University of Zagreb, Faculty of Humanities and Social Sciences, Department of Classical Philology:

* [Neven Jovanović](https://orcid.org/0000-0002-9119-399X)
* [Nina Čengić](https://orcid.org/0000-0002-0438-6049)
* [Željka Salopek](https://orcid.org/0000-0003-1457-7081)
* [Alexander Simrell](https://orcid.org/0000-0001-5515-6545)
* Luka Špoljarić
* [Anamarija Žugić](https://orcid.org/0000-0002-2135-6343)

## Annotating workflow

The annotators will work in spreadsheets from which sheets will be exported as CSV files.

For more details, see the [Annotating Workflow Guidelines](Annotating-workflow-guidelines) page.

## Publishing workflow

Each annotation will be recorded first as a row in a table; the CSV file will be transformed to RDF using Python's [rdflib](https://pypi.python.org/pypi/rdflib), to be interconnected with other Pelagios gazetteers according to the [Pelagios Guidelines](https://github.com/pelagios/pelagios-cookbook/wiki/Pelagios-Gazetteer-Interconnection-Format). We will then publish a VoID description of the collection.

For more details, see the [Publishing Workflow Description](publishing-workflow-description) page.

The scripts we are using are described in [scripts](Scripts).

## Useful links

Theory, practice etc.

See the [Links](links) page.

We have also encountered some [interesting problems](Interesting-problems).

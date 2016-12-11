# CroALa index locorum
An index of place names in Croatian Latin texts, produced as a set of XML databases searchable by XQueries. For current statistics of the system, see [live report](http://croala.ffzg.unizg.hr/basex/cp-locorum-numeri).

## Rationale and strategy

The goal is to prepare a significant number of annotated index entries to the Croatian Latin texts collected in CroALa.

A typical index entry consists of a name (with basic disambiguation information, if necessary), and a list of locations -- for example, "Roma, urbs: 123, 456, 789". Entries in our *index locorum* are different in several aspects.

1. They contain very precise linguistic disambiguation information
2. The information **qualifies** and **identifies** a reference in a text as a place name, as a historical (temporal) entity, as a linguistic entity (for example, a noun in the ablative case)
3. Source for all information is consensus of the scholarly community or the team, itself referenceable (citable)
4. The scholars who connected the information and reviewed the annotation are themselves be clearly identified (using [Orcid](http://orcid.org/))
5. The annotation is expressed in a machine-actionable format (XML, CSV, eventually also RDF)
6. The annotation is made accessible over the internet

We consider the procedure outlined above an algorithm of a scholarly interpretation, of exactly the same kind that is usually articulated in commentaries or learned notes. Our interpretations are different in form, insofar as they are prepared not for the medium of print and for immediate human decoding by reading, but for the medium of the World Wide Web and for primary consumption (and transformation) by machines and their software. We hope that, eventually, these machinic "users" will be developed not by our team and with our goals and contexts in mind, but by other people, for purposes unanticipated by this project.

### Example of an annotation 1

The annotations will eventually be expressed as RDF. The following record (in Turtle notation) claims that a certain URN (`urn:cite:croala:loci.19`) is an annotation, coming first in its set, that its actual information can be found at the URN `urn:cite:croala:loci.ana.18`, and that it annotates a specific passage in a specific edition of a text: `urn:cts:croala:modr-n.oratio-riar.croala-loci:p2.s1.locus57`. At the same time, the annotation is part of a so-called analytic exemplar, described by the URN `urn:cts:croala:modr-n.oratio-riar.croala-loci.loc:1.18`. The actual word it annotates is the Latin word "Saona".

```ttl

@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix oa: <http://www.w3.org/ns/oa#> .
@prefix olo:     <http://purl.org/ontology/olo/core#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .

<urn:cite:croala:loci.19> a oa:Annotation ;
	olo:index 1 ;
    oa:hasBody <urn:cite:croala:loci.ana.18> ;
    oa:hasTarget <urn:cts:croala:modr-n.oratio-riar.croala-loci:p2.s1.locus57> ;
    owl:sameAs <urn:cts:croala:modr-n.oratio-riar.croala-loci.loc:1.18> ;
    rdfs:label "Saona"@la .

```

Note that here we are relying on existing ontologies: beside the [RDF Schema](https://www.w3.org/TR/rdf-schema/), they are the [Open Annotation](http://www.w3.org/TR/annotation-vocab/), the [Ordered List Ontology](http://purl.org/ontology/olo/core#), and the [Web Ontology Language](http://www.w3.org/TR/owl2-overview/).

### Example of an annotation 2 (CITE object)

The first annotation, shown above, serves as a bridge from a text passage in the edition to the analytical annotation (or comment) itself. A sample annotation is shown below. It says that it is an annotation whose purpose it is to identify (a place name usage); that it refers to the main annotation URN `urn:cite:croala:loci.2`; that it has three textual bodies. The first one identifies the commented word as a place name which refers to a place (this place has its own URN at the [Pleiades Project](http://pleiades.stoa.org/)); our mention of the place is located in time -- it is a reference to a specific place at a specific time -- using the [PeriodO](http://perio.do/) URN for the Rinascimento / Renaissance. Our place name is at the same time a topic -- the text says something about the place -- and the context allows the annotator to claim that this topic (a "propositional object" in the ECRM ontology) is a non-fiction subject. The place name is also a word, a "linguistic object"; as a word, it can be classified as a proper noun in the genitive case (the linguistic ontology used here is the General Ontology for Linguistic Description, [GOLD](http://linguistics-ontology.org/)). At the end of the annotation, its provenance is recorded by saying that it was created by a person with the ORCID identifier `0000-0002-9119-399X`, at the date and time `02/08/2016 01:16:42`. And just for our convenience, we add a label to make it clear that we are annotating the Latin word `Italia`.

```ttl

@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix ecrm: <http://erlangen-crm.org/current/> .
@prefix lawd: <http://lawd.info/ontology/1.0/> .
@prefix oa: <http://www.w3.org/ns/oa#> .
@prefix pleiades: <http://pleiades.stoa.org/places/vocab#> .
@prefix saws: <http://purl.org/saws/ontology> .

<urn:cite:croala:loci.ana.1> a oa:Annotation ;
	oa:motivatedBy oa:identifying ;
	oa:hasTarget <urn:cite:croala:loci.2> ;
	oa:hasBody [
	a lawd:PlaceName ;
	saws:refersTo <http://pleiades.stoa.org/places/1052> ;
	pleiades:during <http://n2t.net/ark:/99152/p0qhb66pk6z> ] ;
	oa:hasBody [
	a ecrm:E89_Propositional_Object ;
	a <http://live.dbpedia.org/ontology/nonFictionSubject> ] ;
	oa:hasBody [
	a ecrm:E33_Linguistic_Object ;
	a <http://purl.org/linguistics/gold/ProperNoun> ;
	a <http://purl.org/linguistics/gold/GenitiveCase> ] ;
	dcterms:creator <http://orcid.org/0000-0002-9119-399X> ;
	dcterms:created "02/08/2016 01:16:42" ;
    rdfs:label "Italia"@la .

```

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

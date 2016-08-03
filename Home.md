# CroALa index locorum
An index of place names in Croatian Latin texts

## Rationale and strategy

The goal is to prepare a significant number of annotated index entries to the Croatian Latin texts collected in CroALa.

A typical index entry consists of a name (with basic disambiguation information, if necessary, and a list of locations -- for example, "Roma, urbs: 123, 456, 789". Entries in our *index locorum* will be different in several aspects.

1. They will contain very precise disambiguation information
2. The information will identify a reference in a text as a place name, as a historical (temporal) entity, as a literary entity (fictional, non-fictional, or ambiguous; a literal or a figurative reference), as a linguistic entity (for example, a noun in the ablative case)
3. Source for all information will be consensus of the scholarly community, itself referenceable (citable)
4. The scholars who connected the information and reviewed the annotation will themselves be clearly identified
5. The annotation will be expressed in a machine-actionable format
6. The annotation will be made accessible over the internet

We consider the procedure outlined above an algorithm of a scholarly interpretation, of exactly the same kind that is usually articulated in commentaries or learned notes. Our interpretations are different in form, insofar as they are prepared not for the medium of print and for immediate human decoding by reading, but for the medium of the World Wide Web and for primary consumption (and transformation) by machines and their software. We hope that, eventually, these machinic "users" will be developed not by our team and with our goals and contexts in mind, but by other people, for purposes unanticipated by this project.

### Example of an annotation 1

The annotations will be expressed as RDF. The following record (in Turtle notation) claims that a certain URN (`urn:cite:croala:loci.19`) is an annotation, coming first in its set, that its actual information can be found at the URN `urn:cite:croala:loci.ana.18`, and that it annotates a specific passage in a specific edition of a text: `urn:cts:croala:modr-n.oratio-riar.croala-loci:p2.s1.locus57`. At the same time, the annotation is part of a so-called analytic exemplar, described by the URN `urn:cts:croala:modr-n.oratio-riar.croala-loci.loc:1.18`. The actual word it annotates is the Latin word "Saona".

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

## The team

University of Zagreb, Faculty of Humanities and Social Sciences, Department of Classical Philology:

* Neven Jovanović
* Nina Čengić
* Luka Špoljarić

## Annotating workflow

See the [Annotating Workflow Guidelines](annotating-workflow-guidelines) page.

## Publishing workflow

See the [Publishing Workflow Description](publishing-workflow-description) page.

## Useful links

Theory, practice etc.

See the [Links](links) page.

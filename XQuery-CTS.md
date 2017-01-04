# XQuery and CTS

The workflow will be described on the example of our pilot text, [Ludovik Crijević Tubero's *Commentarii de temporibus suis*](http://www.worldcat.org/title/komentari-o-mojem-vremenu/oclc/55698053) as edited by Vladimir Rezar.

## Produce an edition tokenized into paragraphs

TBA

## Produce an edition tokenized to the level of sentences, words / punctuation

TBA

## Add @n attribute to each element that will be referred to by a CTS URN

TBA

## Produce an inverted index db with CTS URNs

**Requirements**: a database with XML documents in which each element we want to serve a CTS URN for has an `@n` attribute. The attribute value consists of the name of the element and a number (denoting the element's position among its siblings), for example `<s n="s5">`. We also need the XQuery [t-cts-index-db.xq](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/scripts/xq/t-cts-index-db.xq).

From the XML database `tubero-commentarii`, this XQuery will produce the database `tub-com-idx`, containing all `w` elements with CTS URNs (`@n`) and `ID` values of the `w` nodes in the `tubero-commentarii` database (accessible by the BaseX [db:node-id](http://docs.basex.org/wiki/Database_Module#db:node-id) function):

```xml

<!-- ... -->
<w xml:id="3608" n="urn:cts:croala:tubero.commentarii.croala-verba:body1.1.div2.argument1.p1.s1.w17">Coruinus</w>
  <w xml:id="3612" n="urn:cts:croala:tubero.commentarii.croala-verba:body1.1.div2.argument1.p1.s1.w18">succedit</w>
  <w xml:id="3632" n="urn:cts:croala:tubero.commentarii.croala-verba:body1.1.div2.p1.s1.w1">Post</w>
  <w xml:id="3636" n="urn:cts:croala:tubero.commentarii.croala-verba:body1.1.div2.p1.s1.w2">mortem</w>
  <w xml:id="3640" n="urn:cts:croala:tubero.commentarii.croala-verba:body1.1.div2.p1.s1.w3">regis</w>
<!-- ... -->

```

Now, when we query the `tub-com-idx` database for a `@n` CTS URN, we can retrieve both the ID of the respective `tubero-commentarii` database node and the text string contained by that node's `w` element.

## Query the inverted index for place names

**Requirements**: a CSV file with place name index entries (in the case of Tubero's Commentarii, prepared from Tamara Tvrtković's index to [Vladimir Rezar's 2001 printed edition](http://www.worldcat.org/title/komentari-o-mojem-vremenu/oclc/55698053)); an inverted index database, such as `tub-com-idx`; the XQuery which finds occurrences of index entries in the inverted index db: [t-query-from-csv-2.xq](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/scripts/xq/t-query-from-csv-2.xq). On my laptop, the XQuery for all 762 index entries uses up all memory, so I prepared the list of place names in two batches (1-300, 301-762). The [resulting XML file](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/csv/tuberoidx-placenames3-300.xml) looks like this:

```xml

<list>
<!-- ... -->
<placeName n="urn:cts:croala:tubero.commentarii.croala-verba:body1.4.div10.p2.s4.w2">Vuilacenus</placeName>
<placeName n="urn:cts:croala:tubero.commentarii.croala-verba:body1.5.div7.p4.s1.w1">Vuilacenses</placeName>
<placeName n="urn:cts:croala:tubero.commentarii.croala-verba:body1.5.div7.p3.s4.w29">Wilacum</placeName>
<placeName n="urn:cts:croala:tubero.commentarii.croala-verba:body1.5.div7.p5.s1.w4">Vuilaci</placeName>
<placeName n="urn:cts:croala:tubero.commentarii.croala-verba:body1.5.div7.p3.s4.w29">Wilacum</placeName>
</list>
```

That list of place names has some problems: we are using fuzzy search, so among its 12,399 `placeName` elements there are some duplicate hits -- some of the results for "Adriaticum" (mare) and "Adriaticus" (sinus) will be identical. But, since each `w` node has its unique CTS URN, it is easy to process in the next step only the unique CTS URN values.

## From a list of place names, add placeName elements to the "loci" edition

**Requirements**: a list of place names (for example, [tuberoidx-placenames3-300.xml](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/csv/tuberoidx-placenames3-300.xml)); an inverted index database (`tub-com-idx`); a tokenized CTS edition (`tubero-commentarii`); the XQuery [t-rename-doc-node-from-idx.xq](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/scripts/xq/t-rename-doc-node-from-idx.xq).

From a list of unique `placeName/@n` CTS URN values we open the `tub-com-idx` database at the required node, read the node ID in the `tubero-commentarii`, and there rename the `w` element to `placeName` using the [BaseX updating function rename](http://docs.basex.org/wiki/XQuery_Update#rename).

A fragment from the resulting file:

```xml

<s n="s5">
    <w n="w1">Quod</w>
    <w n="w2">profecto</w>
    <w n="w3">regno</w>
    <placeName n="w4">Hungariae</placeName>
    <w n="w5">pene</w>
    <w n="w6">euenire</w>
    <w n="w7">uidimus</w>
    <pc n="pc1">,</pc>
    <w n="w8">dum</w>
    <w n="w9">singuli</w>
    <w n="w10">ferme</w>
    <w n="w11">principum</w>
    <w n="w12">regem</w>
	<!-- ... -->
</s>
	
```

In the `tubero-commentarii` database now there are 5,667 `placeName` elements to be reviewed and annotated.

# Add the "loci" edition to the CTS database

From the `tubero-commentarii` database, we export the XML file, and place it in the `editions/XML` directory, as [tubero-commentarii-rezar-p-s-w-placename-n.xml](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/editions/XML/tubero-commentarii-rezar-p-s-w-placename-n.xml).

# Display context of a place name

# RDF notes

From an older version of the system.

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

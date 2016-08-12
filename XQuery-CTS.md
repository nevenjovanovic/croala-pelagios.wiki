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


# Add an annotation identifying a place

## Introduction

Places are usually denoted by names. However, different places may have same names, or a place may be referred to by several names. To unambiguously state *which* place is being referred to in the passage we are commenting on, we want to use a URI of a place -- its [Uniform Resource Identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier). URIs make it easier to refer to places (and other resources) by machines, and outside the original context of reference. For example, using URIs we may collect references to a certain place from different documents, even from different document collections, regardless of the *linguistic form* such references take. We may discover URIs ourselves, by reading and comparing them.  But, of course, it is much easier, quicker, and accurate when computers do that for us.

## Annotation procedure

1. Open the Google Spreadsheet you have been assigned
2. Select a `estlocus1` record for the first round, `estlocus3` for the second one
2. Identify the place mentioned in the record
2. In the "LOCI CITE URN" column, enter **just the five-digit number** from the CITE URN of the place identification; for example, if the *Basilica di Sant'Ambrogio, Milano* has been assigned our CITE URN `urn:cite:croala:loci.id.loc14996`, you enter only the `14996` part
5. Repeat with the next `estlocus1`

## Choosing a place URN

Check whether a place already has a CITE URN assigned in *CroALa index locorum*: use the URL [citelocus](http://croala.ffzg.unizg.hr/basex/citelocus/). Add first letters of the Latin place name after the `/` slash.

Expect the following outcomes:
1. The place already has a CITE URN in our table
2. The place does not have a CITE URN

The first case is simple: select the five-digit numeric part of the CITE URN and paste it into the relevant field of your Google Spreadsheet.

### The place to be annotated does not have a CITE URN

If a CITE URN for the place is missing, you have to choose a URI and add it to our CITE URN Spreadsheet catalog.

### How to choose a URI

There are many repositories of URIs for places. For *CroALa index locorum*, we look for URIs in the following sources, in the following order:

1. Pleiades for ancient places (see [What are Pleiades URIs?](https://pleiades.stoa.org/help/what-are-pleiades-uris))
2. Wikidata for places missing in Pleiades and for modern places (see [Wikidata:Data access](https://www.wikidata.org/wiki/Wikidata:Data_access))
3. [Library of Congress](http://id.loc.gov/authorities/names.html), etc. (as necessary)

## What to do if a place is not listed in the standard sources

TBA

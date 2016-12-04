# Report counts of identified places and occurrences

+ **URL**: [croala.ffzg.unizg.hr/basex/cp-locorum-numeri](http://croala.ffzg.unizg.hr/basex/cp-locorum-numeri)
+ **RESTXQ script** which produces the page: [scripts/restxq/restxq/pelagios-report-counts-loci.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-report-counts-loci.xq)
+ **XQuery function** which reports counts: `cp:report_count_places()` in [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm)
+ **XML DB** which holds the data: `cp-cite-loci`
+ **XML source** of the db: [csv/loci/cp-cite-loci.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/loci/cp-cite-loci.xml)

# Display index of places with occurrences, for corpus and individual documents

The indices can be reached from the page with counts of places and occurrences (see above).

+ **URL**: [croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:nikolamodr01.croala1394919.croala-lat2loci](http://croala.ffzg.unizg.hr/basex/cp-loci-id/urn:cts:croala:nikolamodr01.croala1394919.croala-lat2loci) for the document `urn:cts:croala:nikolamodr01.croala1394919.croala-lat2loci`; try `cp-loci-id/corpus` for the whole corpus
+ **RESTXQ script** which produces the page: [scripts/restxq/restxq/pelagios-index-loci-id.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-index-loci-id.xq)
+ **XQuery function** which reports counts: `cp:loci-id-index($urn)` in [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm)
+ **XML DB** which holds the data: `cp-cite-loci` and `cp-loci`
+ **XML source** of the db: [csv/loci/cp-cite-loci.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/loci/cp-cite-loci.xml) and [csv/cpplaces.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/cpplaces.xml)



# Consult the list of identified places (for annotators)

A service of the CroALa Pelagios project listing places that have already been identified can be consulted at the following address:

[croala.ffzg.unizg.hr/basex/citelocus/M](http://croala.ffzg.unizg.hr/basex/citelocus/M) (to see all already available places beginning with M; change the letter, or the beggining of the string, as necessary)

Contents of the first field (CITE Body URN) from a pertinent record should be copied and pasted into the `CITE Body URN` cell in the Google Sheet; you may use the button to copy the contents.


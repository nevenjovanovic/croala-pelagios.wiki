# Add a CITE URN for morphological description

All possible combinations of morphological (grammatical) features have been defined and have their entries in one of our database tables. An entry looks like this:

| CITE URN | Name | Short definition |
| -------- | ---- | --------- |
| urn:cite:croala:latmorph.morph.49.1 | n-s---fgc | adiectivum, pluralis, femininum, genitivus, comparativus |

The "Name" part is actually a shorthand code used for computational morphological annotations by the Perseus Project, the [Perseids (Arethusa)](http://perseids.org/), and the [Alpheios Project](http://alpheios.net/). A convenient list of these codes (the tagset) can be found in the Perseus [treebank data repository](https://github.com/PerseusDL/treebank_data/blob/master/v2.1/Latin/TAGSET.txt).

The predefined combinations are reachable through a "drill-down" menu in which you make a series of decisions (is the form singular or plural? if plural, is it masculine, feminine, or neuter? if neuter, which case?).

## Notes on technology

The CSV source for our table of morphological combinations is [citeposlist.csv](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/citeposlist.csv). The database was produced by the BaseX script [create-cp-latmorph-from-csv-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/create-cp-latmorph-from-csv-server.xq).

The drill-down menu was programmed using the [jquery-drilldown](http://cinamonas.github.io/jquery-drilldown/) Javascript plugin for creating animated drilldown menus, maintained by [Aleksandras Nelkinas (Cinamonas)](https://github.com/Cinamonas).

Additional scripts to populate the database table and the menus (semi-automatically) are [create-morphology-combinations-participle.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/create-morphology-combinations-participle.xq) and [create-morphology-combinations-participle-html.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/create-morphology-combinations-participle-html.xq)

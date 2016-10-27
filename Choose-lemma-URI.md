# How to choose a lemma URI for a place name (or a place reference)

A place name, as a word occurring in the text, should be connected with its dictionary lemma.

For Latin, our authoritative source of lemma URIs is the [Perseus Lexical Inventory](https://sites.tufts.edu/perseusupdates/2014/03/21/announcing-the-perseus-lexical-inventory-an-open-linked-data-set/). Sources for the Perseus Lexical Inventory are available in its [Github repository](https://github.com/PerseusDL/cite_collections). In its basic form, the inventory is also searchable through a [CroALa interface](http://croala.ffzg.unizg.hr/basex/cite/Roma).

In the Perseus Inventory, each lemma is assigned a [CITE Object URN identifier](http://cite-architecture.github.io/citeurn/), in the form `urn:cite:perseus:latlexent.lex7232.1`. Our database instance republishes the short informative list of proper names, available in Perseus's [inventory_import.csv](https://github.com/PerseusDL/cite_collections/blob/master/latlexent/inventory_import.csv). These CITE URNs may be accessed at our URLs of the type [croala.ffzg.unizg.hr/basex/cite/urn:cite:perseus:latlexent.lex7232.1](http://croala.ffzg.unizg.hr/basex/cite/urn:cite:perseus:latlexent.lex7232.1).

The same URL may also be used to check whether a place name exists in the Perseus Lexical Inventory, or in our CroALa Pelagios (CP) Lexical Inventory. In the address bar of your browser, just add the name you want to search for after the `basex/cite/` URL part, for example `croala.ffzg.unizg.hr/basex/cite/Roma`.

You will find that there are entries for [Roma](http://croala.ffzg.unizg.hr/basex/cite/Roma), but not (yet) for [Spalatum](http://croala.ffzg.unizg.hr/basex/cite/Spalatum). Your task will be to add entries which are missing.

URNs of entries from Perseus begin with `urn:cite:perseus:latlexent` (they are in the `perseus` namespace), while our, newly minted entries start with `urn:cite:croala:latlexent`.

## What if something is not right with the Perseus Latin Lexical Inventory entry?

Because Perseus Latin Lexical Inventory is still in its prototype phase, it is quite possible that you will be surprised by content of an entry. Most often, the short definition will be missing or incomplete or inadequate.

Here we have a chance to help Perseus correct such entries. This is also the reason we have in the [csv](https://github.com/nevenjovanovic/croala-pelagios/tree/master/csv) directory of our project a copy of the main Perseus lexical inventory file -- the [inventory_import.csv](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/inventory_import.csv).

To propose corrections, we will be using Github's excellent system for managing [issues](https://guides.github.com/features/issues/) (and [pull requests](https://guides.github.com/activities/forking/#making-a-pull-request) and [forks](https://guides.github.com/activities/forking/), but annotators do not have to bother with that part).

Here are the steps you should take if you want to propose a correction to the lexical inventory.

1. Have a Github account (or [open one](https://github.com/)); sign in
2. Go to the ["issues" section of our croala-pelagios project](https://github.com/nevenjovanovic/croala-pelagios/issues)
3. Open a new issue; describe what should be fixed; [exempla docent](https://github.com/nevenjovanovic/croala-pelagios/issues/4)
4. That's it!
5. You can add the existing CITE URN to your annotation (for example, `urn:cite:perseus:latlexent.lex8.1` for "ababus"); now you know that the entry in the Lexical Inventory will be corrected.

The same procedure can be applied to *any* mistake you find in project files, scripts, and documents -- you can open an issue on anything you find necessary!

## Notes on technology

The CSV source for Perseus Lexical Inventory is in [inventory_import.csv](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/inventory_import.csv). The XML source for our additions to the Lexical Inventory is in [cp-croala-latlexents.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/cp-croala-latlexents.xml). 

The two files were used to create the `cp-latlexents` database. It was created by the [create-cp-latlexent-from-perseus-csv-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/create-cp-latlexent-from-perseus-csv-server.xq) and the [add-croala-to-cp-latlexents-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/add-croala-to-cp-latlexents-server.xq) XQuery scripts.

These XQUeries, together with some others (for the morphology database) are run by the [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs) BaseX script.

A number of other scripts in the [cp-latlexent](https://github.com/nevenjovanovic/croala-pelagios/tree/master/scripts/xq/cp-latlexent) directory was used for experimenting and producing the initial version of our XML.

An XQuery [check on uniqueness of CITE URNs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/croala-latlexents-check-unique.xq) should be rewritten as part of the [unit test suite](https://github.com/nevenjovanovic/croala-pelagios/tree/master/scripts/xq/testing).

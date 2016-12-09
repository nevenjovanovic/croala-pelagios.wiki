# Updating workflow

## Validation

To know what should be in each field of our annotation database tables, and to check whether everything is in place, we use XML schemas written in RELAX NG.

The validating schemas are in [schemas](https://github.com/nevenjovanovic/croala-pelagios/tree/master/schemas). A sample XQuery used for validation can be found in [scripts/xq/validate](https://github.com/nevenjovanovic/croala-pelagios/tree/master/scripts/xq/validate).

### Background

Useful RELAX NG links:

+ [Tutorial](http://relaxng.org/tutorial-20011203.html)
+ [Book](http://books.xmlschemata.org/relaxng/page2.html) (O'Reilly & Associates, ISBN: 0596004214)
+ [oXygen as a RELAX NG Schema editor](https://www.oxygenxml.com/xml_editor/relaxng_schema_editor.html)
+ [BaseX and validation](http://docs.basex.org/wiki/Validation_Module) (we use mostly `validate:rng-info`)

## Tests

TBA

# Updating local databases

## Update the CTS editions and their indices

1. Git pull
2. Recreate `cp-2-texts` database (editions) and `cp-cts-urns` (indices): [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs) (**REMEMBER** to change paths for the local system!)
3. Export updated documents from the `cp-2-texts`: [export-files.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/export-files.bxs)
4. Git commit / push

## Update the `estlocus` analysis field

1. Git pull
2. Sync the Google spreadsheets using the []() Bash script
3. Rsync the CSV files to the [csv/loci](csv/loci) directory
4. Update databases `cp-cts-urns` and `cp-2-texts` by running the [scripts/xq/update-ana-from-csv-estlocus.xq](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/xq/update-ana-from-csv-estlocus.xq) XQuery
5. Export XML editions to the [data/](data/) directory by running the [export-files.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/export-files.bxs) 
6. Git pull, add, commit, push

## Update the lemma annotation and the latlexents db

1. Pull xlsx files from Google Drive, convert to csv using the Bash script [convert-xlsx.sh](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bash/convert-xlsx.sh)
2. Rebuild databases (texts, cts urns indexes, lexical inventory, lemma annotations) locally; **order is important**:
    1. Run the [scripts/xq/cp-latlexent/update-citeurns-from-csv.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/update-citeurns-from-csv.xq) to add new CITE URNs for annotation of textual segments (`urn:cite:croala:loci.anaNUMBER`). The script pulls from Github repository CSV files with lexical and morphological annotations (`AUTHOR-loci-morphologia.csv`) and updates the `cp-cite-urns` database
	   1. Export the DB to file [csv/cp-citeurns.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/cp-citeurns.xml)
	   2. Git commit, push
	   2. Elsewhere, Git pull, then run the [scripts/bxs/create-cp-cite-urns.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-cite-urns.bxs) BaseX script to rebuild the database
	2. Having updated the `cp-cite-urns` DB, run the [scripts/xq/cp-latlexent/update-annotations-from-csv-latlexent.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/update-annotations-from-csv-latlexent.xq) script. It pulls the same CSV files from the repository and (currently) returns a XML document which should be first validated (using the `validate:rng-report` BaseX function), then used to update the lemmatization database `cp-cite-lemmata`:
	   1. Git commit / push [csv/cite-lemmata.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/cite-lemmata.xml)
	   2. Run locally the BaseX script [scripts/bxs/create-cp-cite-lemmata.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-cite-lemmata.bxs)
	3. After updating the `cp-cite-lemmata` db, run the XQuery [scripts/xq/cp-latlexent/update-morph-annotations-from-csv.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/update-morph-annotations-from-csv.xq) to validate the document which should replace `list` node in the `cp-cite-morphs` database
	   1. If the document validates, write it to file `cite-morphs.xml` and update the `cp-cite-morphs` db using Git commit / pull, then [scripts/bxs/create-cp-cite-morphs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-cite-morphs.bxs)
	   2. If the document does not validate, write it to file `cite-morphs2.xml` and use oXygen (with the validation schema [schemas/cpcitemorphs.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cpcitemorphs.rng)) to inspect and remove errors
	   3. Git commit, push, rebuild the database with [scripts/bxs/create-cp-cite-morphs.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-cite-morphs.bxs)
2. Check (locally) whether the databases have been updated on the deployment server by running the [scripts/xq/cp-latlexent/check-for-cp-databases-on-server.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/check-for-cp-databases-on-server.xq)
3. Add new entries to CroALa lexical inventory
  3. Pull xlsx from Google Drive, convert to csv using the Bash script [new-latlexents-csv.sh](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bash/new-latlexents-csv.sh)
  4. Add new entries to the `cp-latlexents` database: [update-latlexents-from-csv.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/update-latlexents-from-csv.xq)

  5. Export the `cp-croala-latlexents.2.xml` file from the database to the repository: [export-updated-croalalatlexents.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/export-updated-croalalatlexents.xq)
  6. Git commit, push
  6. On server, Git pull
  7. On server, run [create-cp-latlexents.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexents.bxs) which pulls the exported file from the repository
4. Add new entries to the lemmatizing annotations database **TBA**
5. Test everything **TBA**


## Update the list of places

The database `cp-loci` is built from the `cpplaces.xml` source file, which should validate with [schemas/cpplaces.rng](https://github.com/nevenjovanovic/croala-pelagios/raw/master/schemas/cpplaces.rng).

The file is created with [scripts/xq/cp-db/cp-create-cpplaces.xq](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/xq/cp-db/cp-create-cpplaces.xq) (phase 1), then with [scripts/xq/cp-db/cp-reformat-cpplaces-new.xq](https://github.com/nevenjovanovic/croala-pelagios/raw/master/scripts/xq/cp-db/cp-reformat-cpplaces-new.xq) (includes validation as condition).

Both XQueries should be combined, that is, run from a single query.

## Update the list of periods

The current list of periods in our database can be consulted at the URL [croala.ffzg.unizg.hr/basex/cp-aetates](http://croala.ffzg.unizg.hr/basex/cp-aetates).

The CITE URN of an individual period can be accessed at the URL [croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:loci.aetas12214](http://croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:loci.aetas12214) (for the CITE URN `urn:cite:croala:loci.aetas12214`).

The database `cp-aetates` is currently built from the XML source [csv/aetates/aetates-id-novae-2.xml](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/aetates/aetates-id-novae-2.xml).

The database is created by the BaseX XQuery script [scripts/bxs/create-cp-aetates.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-aetates.bxs).

The structure of the `cp-aetates` is:

```xml

<list>
<record xml:id="aetas67913">
  <label>Early Modern Period (South-Eastern Europe, 1531-1805)</label>
  <citebody citeurn="urn:cite:croala:loci.aetas67913">67913</citebody>
  <description>South-Eastern Europe in the age of Habsburg-Ottoman imperial rivalry and relatively stable regional borders.</description>
  <uri>http://croala.ffzg.unizg.hr/basex/aetates/urn:cite:croala:aetates.aetas67913</uri>
  <creator>http://orcid.org/0000-0002-9119-399X</creator>
  <datecreated>2016-12-09</datecreated>
</record>
  (...)

</list>

```

The XML source files and the database are validated with [schemas/cpperiods.rng](https://github.com/nevenjovanovic/croala-pelagios/blob/master/schemas/cpperiods.rng) RNG schema file.

### Updating procedure

1. Pull XLSX from Google Drive, convert to CSV
2. Git commit, push
2. Format into XML
3. Git commit, push
4. Rebuild the cp-aetates database
5. On server: git pull
6. On server: rebuild the cp-aetates database

## Update collection of period annotations

Annotations of periods to which individual mentions of place names belong are recorded in the database `cp-cite-aetates`. The database is built from the CSV files (synced from the annotators' Google Spreadsheets) ending in `-aetates-id.csv`. The `xlsx` files are pulled from our Google Drive and transformed into CSV with the Bash script [scripts/bash/convert-xlsx-aetates.sh](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bash/convert-xlsx-aetates.sh).

In two intermediate steps, the CSV files are moved into the [csv/aetates](https://github.com/nevenjovanovic/croala-pelagios/blob/master/csv/aetates) directory and the repository is updated.

The XML for the database is created with the script [scripts/xq/cp-db/update-cp-cite-aetates.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-db/update-cp-cite-aetates.xq).

The database itself is created with the BaseX script [scripts/bxs/create-cp-aetates.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-aetates.bxs), which pulls the XML source files from the Github repository.

Both XML source and the database can be validated with the RNG schema file [schemas/cpciteaetatis-record.rng](https://github.com/nevenjovanovic/croala-pelagios/blob/master/schemas/cpciteaetatis-record.rng).

The format of the database is:

```xml

<list>
  <record xml:id="ana967754">
    <citeurn>urn:cite:croala:loci.ana967754</citeurn>
    <citeaetas>urn:cite:croala:loci.aetas12214</citeaetas>
    <ctsurn>urn:cts:croala:bunic02.croala1761880.croala-lat2w:front.app2.rdg2.div.head.app.rdg1.w8</ctsurn>
    <creator>http://orcid.org/0000-0002-9119-399X</creator>
  </record>

(...)

</list>
  
```

## On the development server

1. Git pull repository
2. Update the XML DBs with texts and CTS URN indices (`cp-2-texts`, `cp-cts-urns`): [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs)
3. Update the lemma and morphology CITE annotation DBs (`cp-latlexents`, `cp-cite-lemmata`, `cp-latmorph`): [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs)
4. Update the place identification CITE annotation DBs: TBA
5. Update the period identification CITE annotation DBs: TBA
6. Update the rhetorical features identification CITE DBs: TBA

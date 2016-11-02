# Updating workflow

## Tests

## Locally

### Update the CTS editions and their indices

1. Git pull
2. Recreate `cp-2-texts` database (editions) and `cp-cts-urns` (indices): [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs) (**REMEMBER** to change paths for the local system!)
3. Export updated documents from the `cp-2-texts`: [export-files.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/export-files.bxs)
4. Git commit / push

### Update the lemma annotation and the latlexents db

1. Pull xlsx files from Google Drive, convert to csv using the Bash script [convert-xlsx.sh](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bash/convert-xlsx.sh)
2. Rebuild databases (texts, cts urns indexes, lexical inventory, lemma annotations) locally
3. Add new entries to CroALa lexical inventory
  3. Pull xlsx from Google Drive, convert to csv using the Bash script [new-latlexents-csv.sh](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bash/new-latlexents-csv.sh)
  4. Add new entries to the `cp-latlexents` database: [update-latlexents-from-csv.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/update-latlexents-from-csv.xq)
  5. Export the `cp-croala-latlexents.xml` file from the database to the repository: [export-updated-croalalatlexents.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/xq/cp-latlexent/export-updated-croalalatlexents.xq)
  6. On server, pull updates from origin
  7. Using updated files, rebuild the `cp-croala-latlexents.xml` with [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs)
4. Add new entries to the lemmatizing annotations database
5. Test everything

## On the development server

1. Git pull repository
2. Update the XML DBs with texts and CTS URN indices (`cp-2-texts`, `cp-cts-urns`): [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs)
3. Update the lemma and morphology CITE annotation DBs (`cp-latlexents`, `cp-cite-lemmata`, `cp-latmorph`): [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs)
4. Update the place identification CITE annotation DBs: TBA
5. Update the period identification CITE annotation DBs: TBA
6. Update the rhetorical features identification CITE DBs: TBA

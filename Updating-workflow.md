# Updating workflow

## Tests

## Locally

### Update the lemma annotation db

1. Pull xlsx files from Google Drive, convert to csv (using the Bash script [convert-xlsx.sh]()
2. Rebuild databases (texts, cts urns indexes, lexical inventory, lemma annotations)
3. Add new entries to CroALa lexical inventory
  3. Pull xlsx from Google Drive, convert to csv
  4. Add new entries to the XML, replace XML in the database
4. Add new entries to the lemmatizing annotations database
5. Test everything

## On the development server

1. Git pull repository
2. Update the XML DBs with texts and CTS URN indices (`cp-2-texts`, `cp-cts-urns`): [create-cp.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp.bxs)
3. Update the lemma and morphology CITE annotation DBs (`cp-latlexents`, `cp-cite-lemmata`, `cp-latmorph`): [create-cp-latlexent-server.bxs](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/bxs/create-cp-latlexent-server.bxs)
4. Update the place identification CITE annotation DBs: TBA
5. Update the period identification CITE annotation DBs: TBA
6. Update the rhetorical features identification CITE DBs: TBA

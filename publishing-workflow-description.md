# CroALa index locorum: publishing workflow

## 1. Prepare CTS editions

Each indexed texts has four original language editions with different TEI XML markup.

1. Archival version: the text as published in CroALa
2. Paragraph version: below the level of paragraphs (and similar elements, such as verse lines) are just text nodes
3. Sentence, word and punctuation version: the text below the level of paragraphs is divided into sentences, the sentences are divided into words (and punctuation marks)
4. Place name version: a version similar to version 3, but the words which are names of places are marked as `placeName`

According to the CTS specification, all elements below the `text` have `@n` attributes (from which a CTS URN is constructed).

Versions 2 and 3 are produced for more contextual reference; the CTS scheme enables pointing from a word expressing a place name to the paragraph or the sentence containing that word. Furthermore, in the basic CroALa editions place names are not explicitly marked -- we use text searches and place name lists to add the place name markup.

The editions are prepared with the help of several XQuery scripts (and some regex tweaks).

Once prepared, the editions are processed by the CITE manager (citemgr); the resulting ttl file is loaded locally into a Fuseki server and queried for CTS URNs of place names.

## 2. Prepare annotations

TBA

## 3. Prepare RDF for CITE objects containing annotations

TBA

## 4. Prepare a display for reading

Enable readers to go from a place name (or another linked topic) in the index to all passages containing it.

## 5. Export the RDF dump file of the gazetteer for interlinking

TBA






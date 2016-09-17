# Annotating system -- description of files

## Spreadsheets

For actual annotating work, we use Google Sheets. Each aspect (place, period, fictional status, linguistics) has a separate sheet.

The sheet for identifying places has the following fields:

+ Node ID (number of word node in the XML database; could be hidden, it is connected to the CTS URN)
+ CITE Body URN ending in *ana-nota-locus* (the address of the annotation which contains URI of the identified place; one CTS URN can be connected with several CITE Body URNs)
+ Label (string containing the word in the word node)
+ Context (the sentence or the verses containing the node)
+ [Place Qualifier](Place-qualifiers) (*estlocus* with indices from X to 4)
+ CTS URN of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ CITE Ana URN of the text node in the analytical edition (unique for each record; parts of multi-word place reference will be pointing to the same CITE Body URI)

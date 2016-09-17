# Annotating system -- description of files

## Spreadsheets

For actual annotating work, we use Google Sheets. Each aspect (place, period, fictional status, linguistics) has a separate sheet.

The sheet for identifying **places referred to** has the following fields:

+ **Node ID**: number of word node in the XML database (could be hidden, as it is connected to the CTS URN)
+ **CITE Body URN** ending in *ana-nota-locus.NUMBER*: the address of the annotation which contains a URI of the identified place (one CTS URN can be connected with several CITE Body URNs)
+ **Label**: a string containing the word in the word node
+ **Context**: the sentence or the verses containing the node
+ [Place Qualifier](Place-qualifiers): *estlocus* with indices from X to 4
+ **CTS URN** address of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ **CITE Ana URN** of the text node in the analytical edition, ending in *loci.ana.NUMBER* (unique for each record; parts of multi-word place reference will be pointing to the same CITE Body URI)
+ **Date** when the annotation was created
+ **ORCID number** of the annotator
+ **Date** when the annotation was changed
+ **ORCID number** of the person which made the change
+ **Edit Summary** briefly describing reason for change
+ **Date** when the annotation was reviewed and approved
+ **ORCID number** of the reviewer
+ **Review Summary** briefly describing status of the note

The sheet for identifying **periods to which the place referred to belongs** has a setup which is almost identical:

+ **Node ID**
+ **CITE Body URN** ending in *ana-nota-period.NUMBER* (the address of the annotation which contains URI of the identified period of the place; one CTS URN can be connected with several CITE Body URNs)
+ **Label** (string containing the word in the word node)
+ **Context** (the sentence or the verses containing the node)
+ **CTS URN** of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ **CITE Ana URN** of the text node in the analytical edition, ending in *period.ana.NUMBER* (unique for each record; parts of multi-word place/period reference will be pointing to the same CITE Body URI)
+ **Date** when the annotation was created
+ **ORCID number** of the annotator
+ **Date** when the annotation was changed
+ **ORCID number** of the person which made the change
+ **Edit Summary** briefly describing reason for change
+ **Date** when the annotation was reviewed and approved
+ **ORCID number** of the reviewer
+ **Review Summary** briefly describing status of the note

The sheet for the **fictional status**:

+ **CITE Body URN** ending in *ana-nota-status.NUMBER* (the address of the annotation which contains URI of the identified fictional status of the place; one CTS URN can be connected with several CITE Body URNs)
+ **Label** (string containing the word in the word node)
+ **Context** (the sentence or the verses containing the node)
+ **CTS URN** of the text node in the source edition (one text node can be connected with several CITE Ana URNs)
+ **CITE Ana URN** of the text node in the analytical edition, ending in *status.ana.NUMBER* (unique for each record; parts of multi-word place/period reference will be pointing to the same CITE Body URI)
+ **Date** when the annotation was created
+ **ORCID number** of the annotator
+ **Date** when the annotation was changed
+ **ORCID number** of the person which made the change
+ **Edit Summary** briefly describing reason for change
+ **Date** when the annotation was reviewed and approved
+ **ORCID number** of the reviewer
+ **Review Summary** briefly describing status of the note


The sheet for **linguistic features** contains morphological analysis prepared using Perseids:

TBA

## Indices

All indices can be consulted as sortable tables; they are populated from spreadsheets, updated daily. A separate page informs about the *sources* from which machine-actionable categories (with URNs) are taken.

### Index of CTS URNs

### Index of CITE URNs

### Index of places

### Index of periods

### Index of fictional statuses

### Index of grammatical categories


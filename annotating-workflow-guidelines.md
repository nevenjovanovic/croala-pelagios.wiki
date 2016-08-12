# CroALa index locorum: annotating workflow

## Preparing for annotation

We use CTS URNs to point at segments (passages etc.) of specific texts. The first step is to check whether a string found automatically -- from the index to the printed book -- is really a place name. If it is so, the `w` element at the CTS URN can be replaced with a `placeName` element. A special problem are the multi-word place names (such as "Alba Iulia" or "Aegaeum mare").

### Producing an edition tokenized into sentences and words

This step can be done automatically, via a number of XQuery scripts.

### Checking whether found strings are really place names

To increase accuracy, the passage where a potential place name occurs should be read by a human annotator. We aid the annotator by displaying the sentence in which the place name occurs.

### Displaying context of a place name

The context for a place name is displayed by a RESTXQ script, as a web page.

### Updating the "loci" edition

Three outcomes are possible: a simple, one-to-one correspondence of a word and a place name; a word which is not a place name; and a place name which actually consists of two (or more) words.

### Adding the finished "loci" edition to the collection

### Populating a Google Spreadsheet for annotation from the "loci" edition

## Annotating place names

Some guidelines TBA

# Editions needed for annotating places

A great advantage of the CTS system is the possibility to publish many specialized editions of a text, and to connect these editions as necessary. For example, one edition may contain markup for sentences, words, and punctuation; in another edition, the prosody may be marked up; the third edition may offer a translation; the fourth, a morphological analysis; the fifth, markup for places and persons; and so on.

## The CTS URNs

In the complete system, from any CTS URN, for example from [urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10](http://croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10), a passage containing the possible place name can be reached.

A [list of CTS URNs](http://croala.ffzg.unizg.hr/basex/cp/list) shows which URNs of possible place names are available. The RESTXQ displaying the page is produced by [pelagios-list-urn.xq](https://raw.githubusercontent.com/nevenjovanovic/croala-pelagios/master/scripts/restxq/restxq/pelagios-list-urn.xq) script.

## Producing an edition tokenized into sentences and words

This step can be done automatically, via a number of XQuery scripts. TBA

## Checking whether found strings are really place names

To increase accuracy, the passage where a potential place name occurs should be read by a human annotator. We aid the annotator by displaying the sentence in which the place name occurs.

## Displaying context of a place name

The context for a place name (the sentence in which it occurs) is displayed by a RESTXQ script, as a web page; for example, [urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10](http://croala.ffzg.unizg.hr/basex/cts/urn:cts:croala:tubero.commentarii.croala-loci:body1.4.div4.p2.s1.placeName10).

## Updating the "loci" edition

Three outcomes are possible: a simple, one-to-one correspondence of a word and a place name; a word which is not a place name; and a place name which actually consists of two (or more) words.

### Adding the finished "loci" edition to the collection

### Populating a Google Spreadsheet for annotation from the "loci" edition

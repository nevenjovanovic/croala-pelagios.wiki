# Display all annotations for a segment

All annotations for a segment point at the same `ana` CITE URN (for "analysis") and at the same CTS URN of the textual segment.

All current annotations for a segment can be accessed by calling its CITE URN in the `cite` namespace. For example, the URL [croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:loci.ana307675](http://croala.ffzg.unizg.hr/basex/cite/urn:cite:croala:loci.ana307675) displays what we have for the CITE URN `urn:cite:croala:loci.ana307675`.

The URL and the HTML page are produced by the RESTXQ function [scripts/restxq/restxq/pelagios-open-citeurn.xq](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/restxq/restxq/pelagios-open-citeurn.xq). The RESTXQ code calls the multi-purpose function `cp:open_citeurn($urn)` in the [scripts/repo/croalapelagios.xqm](https://github.com/nevenjovanovic/croala-pelagios/blob/master/scripts/repo/croalapelagios.xqm) module.

Displaying of the table with annotations is done by the XQuery function `cp:openciteurn_ana($urn)` in the same module.

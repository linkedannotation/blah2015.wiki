# Groups
* [[PubAnnotation system]]
* [[RDFization]]
* [[Corpora]]

# Some links:

## PubAnnotation
* home: http://pubannotation.org
* github: https://github.com/pubannotation/pubannotation
* tools github: https://github.com/pubannotation/pubannotation-tools

## RDFization
* Open Annotation specification http://www.openannotation.org/spec/core/
* JSON-LD: http://json-ld.org/

# Suggestions for improving PubAnnotation's documentation

* The section id is `divid`, not `div_id` (wrongly documented here: http://www.pubannotation.org/docs/submit-annotation/) (corrected!: Jin-Dong)
* Must clearly specify how to write an entity/span that is normalized to 2 or more objects:
  * After discussion in the hackaton, the consensus seems to be to repeat the span object
* Analogously as before, must specify how to write relations of entities (for which at least one has 2 or more normalizations):
  * Following previous possible solution, the solution here would be to repeat the relation objects too? However, what if the 2 entities are normalized to 2 or more objects, in this case we would have n*n relation objects...
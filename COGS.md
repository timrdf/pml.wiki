### What is first

* http://vocab.deri.ie/cogs
* http://lov.okfn.org/dataset/lov/details/vocabulary_cogs.html

### What we will cover

This page provides some comments on the **COGS Vocabulary for describing ETL and data transformation activities**, with an eye towards adopting it for a variety of projects.

### Let's get to it

Typos:
* "A serie of objects placed in line."

Omissions:
* cogs:Query doesn't have a comment.
* cogs:DatetimeConversion is missing a comment.

Questions:
* Is "Loading" a prospective class? It's a plan to do the loading? Then, LoadingProcess would be the retrospective activity. Can ConstructiveMerge be either prospective or retrospective?

Suggestions:
* LoadingType is unnecessary; it's superclass Loading *is* the type.
* cogs:PerformanceIndicator and cogs:ExecutionStatus are not an Executions, so they should not be subclasses.
* Replace cogs:isPartOf with dcterms:isPartOf.
* Replace cogs:RDFGraph with void:Dataset
* Replace cogs:Triple with rdf:Statement
* Alignments with http://lov.okfn.org/dataset/lov/details/vocabulary_nif.html ?
* cogs:ValueCalculation is the *result*, not a subclass of ValueOperation.
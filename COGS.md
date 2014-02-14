### What is first

* http://vocab.deri.ie/cogs
* http://lov.okfn.org/dataset/lov/details/vocabulary_cogs.html

### What we will cover

This page provides some comments on the **COGS Vocabulary for describing ETL and data transformation activities**, with an eye towards adopting it for a variety of projects.

### Let's get to it

I made a diagram of the vocabulary: [pdf](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/ontology-diagrams/cogs.pdf?raw=true).

<a href="https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/ontology-diagrams/cogs.pdf?raw=true"><img src="https://github.com/timrdf/csv2rdf4lod-automation/blob/master/doc/ontology-diagrams/cogs.png?raw=true"/></a>

Nice:
* cogs:isExpressedBy allows us to model the abstract Transformation AND any one of its concrete forms. Related to Leo's [abstract workflows](http://trust.utep.edu/wdo/).

Notes:
* cogs:Transformation's cogs:hasStartPoint and cogs:endStartPoint indicate compositional workflow.

Maintenance hiccups:
* cogs:Query doesn't have a comment.
* cogs:DatetimeConversion is missing a comment.
* Typo: "A serie of objects placed in line."

Questions:
* Is "Loading" a prospective class? It's a plan to do the loading? Then, LoadingProcess would be the retrospective activity. Can ConstructiveMerge be either prospective or retrospective?
* What is the difference between cogs:Transformation and cogs:TransformationProcess? Is the former prospective, and the latter retrospective?
    * A cogs:Transformation is a prov:Activity that prov:uses cogs:Objects and prov:generates cogs:Objects. For example, an instance of cogs:InsertRow activity uses a certain cogs:Table “t1” and generates another cogs:Table “t2", where “t2” has one more row than “t1”. (You can also use prov:specializationOf to say “t1” and “t2” are special cases of the more general cogs:Table that has any number of rows, but lives on a certain server). [Andre-approved]
* What is the difference between cogs:Loading and cogs:LoadingProcess? Is the former prospective, and the latter retrospective?

Suggestions:
* LoadingType is unnecessary; it's superclass Loading *is* the type. LoadingType should be stitched out, so that its subclasses (e.g. cogs:IncrementalLoad ) are instead subclass of its superclass (Loading).
* cogs:PerformanceIndicator and cogs:ExecutionStatus are not an Executions, they are measures of the Execution. They should not be subclasses of Execution.
* Replace cogs:isPartOf with dcterms:isPartOf.
* Replace cogs:RDFGraph with void:Dataset
* Replace cogs:Triple with rdf:Statement
* Alignments with http://lov.okfn.org/dataset/lov/details/vocabulary_nif.html ?
* cogs:ValueCalculation is the *result*, not a subclass of ValueOperation.
* For prospective planning, alignments with http://lov.okfn.org/dataset/lov/details/vocabulary_p-plan.html ?
* If cogs:precededBy is retrospective among activities, it could be replaced by prov:wasInformedBy.

#### Ramblings

```
<tables/people>
   prov:atLocation <odbc/blahblah>;
.



:transform_plan
   a cogs:InsertRow, cogs:Transformation, prov:Plan;
   :foo "<999,joey,45>";
.
```


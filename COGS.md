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

##### Prospective vs. Retrospective cogs:Transformations

The difference between prospective and retrospective has come up a lot, mostly because PROV is only defined as handling retrospective. So I wanted to put together an example of how instances of cogs:Transformation could be modeled as both, and how a prospective instance could become a retrospective instance after it was performed. How can that be done and still be in line with PROV?

```
<tables/people>
   a cogs:Table;
   rdfs:comment "The general table, regardless of contents, i.e. how many rows it has";
   prov:atLocation <odbc/blahblah>;
.

<tables/people/at/2014-Feb-14>
   a cogs:Table;
   prov:specializationOf <tables/people>;
   prov:generatedAtTime "2014-02-14T23:18:24+00:00"^^xsd:dateTime;
   sio:count 100;
.

:joey_row
   a cogs:Row; 
   prov:value "999,joey,45";
.

<plan/101>
   a cogs:InsertRow, cogs:Transformation, prov:Plan;
   :foo <tables/people>;
   :bar :joey_row;
.

<insertion/101>
   a cogs:InsertRow, cogs:Transformation, prov:Activity;
   prov:used <tables/people/at/2014-Feb-14>,
             :joey_row;
   prov:qualifiedAssociation [
      a prov:Association;
      prov:hadPlan <plan/101>;
   ];
   # An alternative to the association is to just type this activity as an instance of the plan:
   a <plan/101>; # this means "successful" execution, <plan/101>'s complement would mean unsuccessful.
   prov:generated <tables/people/at/2014-Feb-15>;
.

<tables/people/at/2014-Feb-15>
   a cogs:Table;
   prov:specializationOf <tables/people>;
   prov:wasDerivedFrom   <tables/people/at/2014-Feb-14>;
   prov:generatedAtTime "2014-02-15T23:55:55+00:00"^^xsd:dateTime;
   sio:count 101;
.
```


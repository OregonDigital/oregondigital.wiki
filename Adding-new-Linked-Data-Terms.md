## Principles
* You should not be constrained by your schema.
* You are not that special. 
* You do not know everything. 
* If your data isn’t reusable, shareable, and machine readable, then you’re not doing good enough.
* Use exemplary behavior and reuse from others so that they may also reuse from you.

## Overview of Steps

* Identify candidate terms
* Create JSONLD Files
* Create Mappings for batch conversion from CONTENTdm
* Add to model in Oregon Digital
* Incorporate in Ingest Form 
* _Make terms resolvable [Future]_
* Update Data Dictionary and Model Documentation
* Map to Dublin Core for OAI-PMH

## Identify Candidate Terms for adding to Opaque Namespace
[https://github.com/OregonDigital/opaque_ns](https://github.com/OregonDigital/opaque_ns)
* Terms, properties (predicates) and values (objects), should not be available elsewhere as linked data terms
* If terms are available in other schemas or ontologies but not linked data, contact schema / ontology owner before creating terms in opaque namespace
* Create new terms if both specialized need and useful for a wider audience

## Creating JSONLD Files
[https://github.com/OregonDigital/opaque_ns](https://github.com/OregonDigital/opaque_ns)


## Mappings for batch conversion from CONTENTdm
Use Existing Terms / Predicates
Use Dublin Core as a base element set
Use additional Linked Open Data (LOD) predicates
Use additional established terms & make LOD
Create New Terms / Predicates
Only if specialized but useful for wider audience
Make available as Linked Open Data
Don’t use Term
Archive term & value in previous version of record
Identify Controlled Vocabularies for Field Values / Objects
Follow principles 1-3 above
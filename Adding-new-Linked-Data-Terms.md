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

### Identify Candidate Terms for adding to Opaque Namespace
* Terms, properties (predicates) and values (objects), should not be available elsewhere as linked data terms
* If terms are available in other schemas or ontologies but not as linked data, contact schema / ontology owner before creating terms in opaque namespace
* If term is not available but open linked data schema is, add to that schema, e.g. [GeoNames](http://www.geonames.org/)
* Create new terms if both specialized need and useful for a wider audience at: [OpaqueNamespace](https://github.com/OregonDigital/opaque_ns)

### Creating JSONLD Files
[https://github.com/OregonDigital/opaque_ns](https://github.com/OregonDigital/opaque_ns)
* If terms belong to a specific controlled vocabulary or schema set, create a .jsonld file for that set
* Start file with {
* Define prefixes for compact URLs (Example)
    "@context": {
	"title": "http://purl.org/dc/terms/title",
	"label": "http://www.w3.org/2000/01/rdf-schema#label",
	"comment": "http://www.w3.org/2000/01/rdf-schema#comment",
	"description": "http://purl.org/dc/terms/description",
       ....
},
* Write graph (Example)
 "@graph": [
	{
	    "@id": "http://opaquenamespace.org/ns/cco/viewDescription",
	    "@type": "Property",
	    "definedBy": {
		"@id": "http://opaquenamespace.org/VOCAB_PLACEHOLDER.nt"
	    },
	    "issued": {
		"@value": "2014-02-25",
		"@type": "date"
	    },
	    "label": "View Description",
	    "comment": "Describes the spatial, chronological or contextual aspect of teh work as captures in the image view.",
	    "modified": {
		"@value": "2014-02-25",
		"@type": "date"
	    }
	},
]
* Close end of file with }
* Use Git best practices and make changes / additions on a branch, then push for merge
* Validate JSON before push / submitting a pull request

### Mappings for batch conversion from CONTENTdm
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
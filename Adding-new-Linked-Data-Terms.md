## Principles
* You should not be constrained by your schema.
* You are not that special. 
* You do not know everything. 
* If your data isn’t reusable, shareable, and machine readable, then you’re not doing good enough.
* Use exemplary behavior and reuse from others so that they may also reuse from you.

## Overview of Steps

* Identify candidate terms
* Create JSONLD Files
* [Mappings for batch conversion from CONTENTdm](https://github.com/OregonDigital/cdm2bag/wiki)
* Add to model in Oregon Digital
* Incorporate in Ingest Form 
* _Make terms resolvable [Future]_
* Update Data Dictionary and Model Documentation
* Add to Advanced Search (optional)
* Map to Dublin Core for OAI-PMH

### Identify Candidate Terms for adding to Opaque Namespace
* Terms, properties (predicates) and values (objects), should not be available elsewhere as linked data terms
* If terms are available in other schemas or ontologies but not as linked data, contact schema / ontology owner before creating terms in opaque namespace
* If term is not available but open linked data schema is, add to that schema, e.g. [GeoNames](http://www.geonames.org/)
* Create new terms if both specialized need and useful for a wider audience at: [Opaque Namespace](https://github.com/OregonDigital/opaque_ns)

### Creating JSONLD Files
[Opaque Namespace](https://github.com/OregonDigital/opaque_ns)
* If terms (objects) belong to a specific controlled vocabulary, create a .jsonld file for that set
* If terms (properties) belong to a specific schema, extend URI with schema before term (e.g. 'cco')
* Make sure you know JSONLD syntax, RDF schema, and SKOS before proceeding
* Start file with `{`
* Define prefixes for compact URLs (Example)
    
```JSONLD
"@context": {
	"title": "http://purl.org/dc/terms/title",
	"label": "http://www.w3.org/2000/01/rdf-schema#label",
	"comment": "http://www.w3.org/2000/01/rdf-schema#comment",
	"description": "http://purl.org/dc/terms/description",
       ....
},
```

* Write graph (Example)

```JSONLD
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
```

* Close end of file with `}`
* Use Oregon Digital Git best practices and make changes / additions on a branch, commit with helpful commit message, then push for merge
* Validate JSON before commit

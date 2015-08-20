Re-Fetch
---------

```ruby
i = Image.find("oregondigital:3f462578h")
p = i.institution.first
p.fetch
p.rdf_label # => [whatyouwant]
p.persist!
i.save
```

You'll have to reindex


Assert Own Label
-----------------

```ruby
i = Image.find("oregondigital:3f462578h")
p = i.institution.first
p << [p.rdf_subject, RDF::SKOS.hiddenLabel, RDF::Literal.new("Oregon State University", :language => :en)]
p.persist!
```
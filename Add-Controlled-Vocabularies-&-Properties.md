## Create New Terms

Follow principles and steps for [OpaqueNamespace](https://github.com/OregonDigital/opaque_ns/wiki)

Use Oregon Digital Git Best Practices.

## Add to configuration / initializer

[Configure controlled vocabularies](https://github.com/OregonDigital/oregondigital/tree/master/config/initializers/controlled_vocabularies.rb)

When `strict => true`, a local copy is generated.

Fetch

## Run rake task

`gen_vocab`

Rake task loads vocabularies

## Add / Modify class
[Oregon Digital Controlled Vocabularies](https://github.com/OregonDigital/oregondigital/tree/master/lib/oregon_digital/controlled_vocabularies)

[Oregon Digital Predicate Vocabularies]
(https://github.com/OregonDigital/oregondigital/blob/master/lib/oregon_digital/vocabularies/)

## Add to class to model

Create a branch
For properties with controlled vocabularies, add :class_name to property in Oregon [Oregon Datastream model](https://github.com/OregonDigital/oregondigital/blob/master/app/models/datastream/oregon_rdf.rb)

```RUBY
  property :rights, :predicate => RDF::DC.rights, :class_name => OregonDigital::ControlledVocabularies::RightsStatement do |index|
    index.as :displayable
  end
```

## Background Information
[Controlled Vocabs in RDF](http://www.slideshare.net/tjohnson_osu/document-30359337)

[T Johnson Gist](https://gist.github.com/no-reply/7803282)
## Create New Terms

Follow principles and steps for [OpaqueNamespace](https://github.com/OregonDigital/opaque_ns/wiki)

## Add to configuration / initializer

Use Oregon Digital Git Best

### Run Rake task
`rake gen_vocabs`

Rake task will automatically create files in [Oregon Digital vocabularies](https://github.com/OregonDigital/oregondigital/tree/master/lib/oregon_digital/vocabularies)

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
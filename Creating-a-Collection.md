# How to Create a New Collection in Oregon Digital

**This is a work in progress!**

Start with the console (`rails c`):

```ruby
[1] pry(main)> col = GenericCollection.new(:pid => "oregondigital:braceros")                         
=> #<GenericCollection:0x3d2eae4>
[2] pry(main)> col.title = "Braceros in Oregon Photography"                                          
=> "Braceros in Oregon Photography"
[3] pry(main)> col.save!
=> true
```

Now add an institutional affiliation to the collection.  Currently, institutions are "Oregon_State_University" and "University_of_Oregon". These are DBpedia terms (see: OregonDigital::ControlledVocabularies::Organization).

```ruby
[4] pry(main)> uo = OregonDigital::ControlledVocabularies::Organization.new("University_of_Oregon")
=> #<OregonDigital::ControlledVocabularies::Organization:0x7135d2e(default)>
[5] pry(main)> col.institution = uo
=> #<OregonDigital::ControlledVocabularies::Organization:0x7135d2e(default)>
```


[Something about how to create a custom collection page should go here.]
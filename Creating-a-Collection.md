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

(I removed lots of wonderful debug messages above, but the end results will be the same)


## Force Generate Derivatives

### From console 

This can be useful for seeing some errors that don't register in Resque.
Long-running derivatives jobs could lead to shell timeouts.

```ruby
item = ActiveFedora::Base.find(pid)
item.create_derivatives
```

### Using Resque and workers

From Rails console:
```ruby
Resque.enqueue(CreateDerivativesJob, pid)
```
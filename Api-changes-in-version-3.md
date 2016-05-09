## -v 2.x

```ruby
expose(name, options={}, &block)
```

* Possible options
```ruby
:ancestor
another exposure to scope from
:model
model to use for that exposure
:params
method to call on the controller to get a params hash
:finder
method used to find the record
:finder_parameter
attribute containing the finder method's unique identifier
```

## -v 3.x

Use `:from` in place of `:ancestor` 




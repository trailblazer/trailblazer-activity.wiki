# Railway / Path

Before

```ruby
module Create
  extend Trailblazer::Activity::Railway()
  module_function

  step :a, Output(:success) => :some_id 
  step :b, Output(:success) => :track
end
```

Now

```ruby
module Create < Trailblazer::Activity::Railway

  step :a, Output(:success) => Id(:some_id )
  step :b, Output(:success) => Track(:track)
end
```

*note*: the `:input` and `:output` DSL currently doesn't have any effect. Ping me if you need it back.
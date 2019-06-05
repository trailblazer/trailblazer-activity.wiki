Since between 2.1.rc1 and 2.1.rc11 there's a significant (but necessary) internal refactoring, we decided to have a rather odd version jump.

The following `Gemfile` works. Note that you don't have to use all listed gems.

```ruby
gem "trailblazer-activity", ">= 0.8.0"
gem "trailblazer-activity-dsl-linear"
gem "trailblazer-macro", github: "trailblazer/trailblazer-macro"
gem "trailblazer-macro-contract", github: "trailblazer/trailblazer-macro-contract"
gem "trailblazer-operation", github: "trailblazer/operation"

group :development, :test do
  gem "trailblazer-test"
  gem "trailblazer-developer"
end
```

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
class Create < Trailblazer::Activity::Railway

  step :a, Output(:success) => Id(:some_id )
  step :b, Output(:success) => Track(:track)
end
```

## module_function


Before

```ruby
module Create
  extend Trailblazer::Activity::Railway()
  module_function

  def a(ctx, *)
  end

  step method(:a)
end
```

Now

```ruby
class Create < Trailblazer::Activity::Railway
  def self.a(ctx, *) # class method!
  end

  step method(:a)
end
```

# FastTrack

In case the `fast_track` functionality has been used the new activity class must be inherited from `Trailblazer::Activity::FastTrack` and also `Railway` becomes `Trailblazer::Operation::Railway`.

Before

```ruby
module Create
  extend Trailblazer::Activity::FastTrack()
  module_function

  def a(ctx, *)
    .....
    Railway.pass_fast!
  end

  step method(:a), fast_track: true
end
```

Now

```ruby
class Create < Trailblazer::Activity::FastTrack()
  def a(ctx, *)
    .....
    Trailblazer::Operation::Railway.pass_fast!
  end

  step method(:a), fast_track: true
end
```

## fast_track in any Macro (Nested/Wrap/Rescue)

For both Operation and Activity, a block in a Macro which return a `fast_track` signal needs to be wired to the external object

Before

```ruby
class Create < Trailblazer::Operation
  step :start
  step Rescue(handler: :my_handler) {
    step :test
    step :fail_test, fast_track: true
  }
   
  ......
end
```

Now

```ruby
class Create < Trailblazer::Operation
  step :start
  step Rescue(handler: :my_handler) {
    step :test
    step :fail_test, fast_track: true
  }, fast_track: true # need to add the fast_track option to the external step as well
   
  ......
end
```
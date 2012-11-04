To use with the [strong_parameters](https://github.com/rails/strong_parameters) plugin, add a strategy:

``` ruby
class StrongParametersStrategy < DecentExposure::ActiveRecordWithEagerAttributesStrategy
  delegate :delete?, :to => :request

  def attributes
    (get? || delete?) ? super : controller.send(:"#{name.singularize}_params")
  end
end
```

You can then use the strategy in your controller:

``` ruby
class UserController < ApplicationController
  expose(:users)
  expose(:user, strategy: StrongParametersStrategy)
  
  private

  # Name a private method #{exposure_name}_params
  def user_params
    params.require(:user).permit(:name, :age)
  end
end
```
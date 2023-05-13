## Convention and Restrictions

Your application needs to use Zeitwerk as a code loader and follow its [file structure conventions](https://github.com/fxn/zeitwerk#file-structure). It would help to find the correct classes and their files when resolving dependencies. The latest version of Rails uses it by default, so this shouldn't be a problem.

## The Cipher Concern

The key principle of the Pluggable module is the _cipher_. Each dependency must provide its cipher to be registered.

By default, the cipher is generated using the full class name. Converting the class name to the cipher is simple: camel case is converted to snake case, and separators are replaced with dots.

For example, the class `Core::Billing::CreateInvoiceService` gets the cipher of `core.billing.create_invoice_service`. Characters before the last dot (`core.billing`) are scope, after the last dot `create_invoice_service` is code.

The `UsersRepository` class gets the cipher `users_repository`. It has no scope, only code.

## Setup

Create an initializer file. Link the `Dry::Container` instance as the registry manager. Use the existing one if you have one in your application; this allows pluggable classes to use existing dependencies. Otherwise, initialize a new one.

```ruby
# config/initializers/pluggable.rb

Aux::Pluggable.registry = Dry::Container.new
```

Use this file to build and register any dependencies that cannot be initialized within dedicated classes:

```ruby
# config/initializers/pluggable.rb

Aux::Pluggable.registry.register(:settings, memoize: true) do
  YAML.load_file(Rails.root.join('config/settings.yml'))
end
```



## Dependency Registration

The `register` method adds the dependency to the registry. This method can take two optional arguments: `initialize` and `memoize`. The argument names are self-explanatory, but here are some examples to better understand the behavior.

### Class Registration

```ruby
class Dependency
  include Aux::Pluggable

  register initialize: false, memoize: false
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve(:dependency)
=> Dependency
```

### Non-Memoized Instance Registration

```ruby
class Dependency
  include Aux::Pluggable

  register initialize: true, memoize: false
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve(:dependency)
=> #<Dependency:0x0000557eb24807e8>

irb(main):002:0> puts Aux::Pluggable.registry.resolve(:dependency)
=> #<Dependency:0x000055d96dd9db30>
```

### Memoized Instance Registration

```ruby
class Dependency
  include Aux::Pluggable

  register initialize: true, memoize: true
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve(:dependency)
=> #<Dependency:0x00005612bc432748>

irb(main):002:0> puts Aux::Pluggable.registry.resolve(:dependency)
=> #<Dependency:0x00005612bc432748>
```

There are also two experimental arguments that provide a way to register the dependency with the cipher that does not match its class name. This feature may only work if eager class loading is enabled. Do not use it unless you know what you are doing.

| Argument | Type | Default |
| :-- | :-- | :-- |
| scope | Symbol, String | True |
| as | Symbol, String | Nil |

### Experimental Registration Features

#### Registration Scope Specification

```ruby
class Dependency
  include Aux::Pluggable

  register scope: :specific_scope
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve('specific_scope.dependency')
=> Dependency
```

```ruby
class SpecificScope::Dependency
  include Aux::Pluggable

  register scope: nil
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve(:dependency)
=> Dependency
```

#### Registration Code Specification

```ruby
class Dependency
  include Aux::Pluggable

  register as: :specific_code
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve('specific_code')
=> Dependency
```


## Resolving

The `resolve` method is much more powerful to satisfy a wide range of developer needs. It takes at least one argument: the required dependency cipher.

NB! A class that uses dependency resolution feature may or may not be registered.

```ruby
class CreateUserService
  include Aux::Pluggable

  resolve :users_repository

  def call(**attributes)
    users_repository.create!(**attributes)
  end
end
```

### Pre-Injection Dependency Handling

The second positional argument is reserved for a proc that handles the dependency before injection. You can use this feature to filter any extensive data for the concrete case. 

```ruby
class CreateUserService
  include Aux::Pluggable

  resolve :users_repository
  resolve :preferences, -> (preferences) { preferences.fetch(:default) }

  def call(**attributes)
    users_repository.create!(**attributes, preferences: preferences)
  end
end
```

### Dependency Name Specification

Passing the `as` argument allows you to specify the internal dependency name.

```ruby
class CreateUserService
  include Aux::Pluggable

  resolve :users_repository, as: :repository
  resolve :preferences, -> (preferences) { preferences.fetch(:default) }, as: :default_preferences

  def call(**attributes)
    repository.create!(**attributes, preferences: default_preferences)
  end
end
```

### Dependency Scope Specification

By default, the resolver looks for dependencies in the scope of the current class. When resolving a dependency from the foreign namespace, you must specify the `scope' for proper behavior.

```ruby
class CreateOrderService
  include Aux::Pluggable

  # Resolves the `::Billing::InvoicesRepository` class
  resolve :invoices_repository, scope: :billing
end
```

```ruby
module Store
  class CreateOrderService
    include Aux::Pluggable

    # Resolves the `::NotificationsService` class
    resolve :notifications_service, scope: nil
  end
end
```

### Dependency Visibility Specification

By default, the dependency can only be accessed privately. The `private` argument allows you to override the visibility of the resolved dependency. 

```ruby
class CreateUserService
  include Aux::Pluggable

  resolve :users_repository
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve(:create_user_service).users_repository
=> NoMethodError: private method `users_repository` called for CreateUserService:Class
```

```ruby
class CreateUserService
  include Aux::Pluggable

  resolve :users_repository, private: false
end

irb(main):001:0> puts Aux::Pluggable.registry.resolve(:create_user_service).users_repository
=> UsersRepository
```
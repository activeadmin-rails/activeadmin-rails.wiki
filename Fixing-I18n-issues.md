You should be careful when using ```I18n.t``` in ActiveAdmin's configuration, as the locale won't probably set when you call the method, and the translations will be for the English language.

To resolve the issue for scopes just use a proc:
```ruby
scope proc{ I18n.t('activerecord.scopes.model.scope_name') }, :scope_name
```

The same goes for menu labels:
```ruby
menu :label => proc { I18n.t('active_admin.menu.model') }
```

However, for parent labels, the solution requires a bit more code. First of all, define the parent item in your ActiveAdmin initializer:
```ruby
# config/initializers/active_admin.rb

config.namespace :admin do |admin|
  admin.build_menu do |menu|
    menu.add :label => proc{ I18n.t('active_admin.menu.parent_item') }, :id => :parent_item
  end
end
```

Then use a symbol in the resource's configuration:
```ruby
menu :parent => :parent_item
```
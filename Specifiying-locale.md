You just need to set I18n.locale in a before_filter.

Add the following line to @config/initializers/active_admin.rb@:

bc. #config/initializers/active_admin.rb
```ruby
config.before_filter :set_admin_locale
```

and define the folllowing method:

```ruby
def set_admin_locale
  I18n.locale = :en
end
```
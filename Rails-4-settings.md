　Currently, if you want to use active_admin in Rails 4, like below settings is required.

```ruby
# ruby 2.0.0p195
gem 'rails', github: 'rails/rails', branch: '4-0-stable'
gem 'activeadmin',         github: 'gregbell/active_admin', branch: 'rails4'
gem 'ransack',             github: 'ernie/ransack',         branch: 'rails-4'
gem 'inherited_resources', github: 'josevalim/inherited_resources'
gem 'formtastic',          github: 'justinfrench/formtastic'
gem 'sass-rails', '~> 4.0.0.rc2'
```

* related links
  *  #1963, #2309

ActiveAdmin uses `Kaminari` for pagination and if you use `will_paginate` in your app, you need to configure an initializer for `Kaminari` to avoid conflicts. Put this in `config/initializers/kaminari.rb`

```ruby
Kaminari.configure do |config|
  config.page_method_name = :per_page_kaminari
end
```

### Working with Draper

If you are using [Draper](https://github.com/drapergem/draper) to decorate your models, you may want to make sure this method (`per_page_kaminari`) is delegated correctly in `Draper::CollectionDecorator`.  You may add the following to the initializer file described above:

```ruby
Draper::CollectionDecorator.send(:delegate, :per_page_kaminari)
```
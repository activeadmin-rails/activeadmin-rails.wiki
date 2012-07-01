Put it in your resource like this:

```ruby
# app/admin/posts.rb
  ActiveAdmin.register Post do
    before_filter { @skip_sidebar = true }    
    # ...
  end
```

There seems to be a `skip_sidebar!` method (see [#257](https://github.com/gregbell/active_admin/issues/257)) but you can't call it in a `before_filter` until [#1454](https://github.com/gregbell/active_admin/pull/1454) is merged.
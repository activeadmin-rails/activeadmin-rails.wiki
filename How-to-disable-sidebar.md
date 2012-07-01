Put it in your resource like this:

```ruby
# app/admin/posts.rb
  ActiveAdmin.register Post do
    before_filter { @skip_sidebar = true }    
    # ...
  end
```

There seems to be a `skip_sidebar!` method but I have no idea how to call it. See [#257](https://github.com/gregbell/active_admin/issues/257)
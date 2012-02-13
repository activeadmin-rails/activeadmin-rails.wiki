Put it in your resource like this:

```ruby
# app/admin/posts.rb
  ActiveAdmin.register Post do
    before_filter { @skip_sidebar = true }    
    # ...
  end

```
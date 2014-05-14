If you'd like to override the page titles, follow this pattern (from [#184](https://github.com/gregbell/active_admin/issues/184))

```ruby
ActiveAdmin.register Post do
  # Custom string
  index :title => 'Awesome Title' do
    # ...
  end
  # Call a method
  show :title => :my_title_method do
    # ...
  end
  # execute some code
  show :title => proc{|post| post.title } do
     # ...
  end
  # Custom actions
  collection_action :comments, :title => "My Awesome Comments" do
    # do stuff
  end
end
```

However, this doesn't yet handle the edit page because the `form` method ignores the `:title`. For edit pages, do this instead:

```ruby
ActiveAdmin.register Post do
  controller do
    def edit
      @page_title = "Awesome Title"
    end
  end
end
```

Or, for all pages at once do this (from [#2891](https://github.com/gregbell/active_admin/pull/2891)):

```ruby
ActiveAdmin.register Post do
  controller do
    before_filter { @page_title = "#{current_user} Posts" }
  end
end
```
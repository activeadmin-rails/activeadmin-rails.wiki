If you'd like to override the page titles, follow this pattern (from [#184](https://github.com/gregbell/active_admin/issues/184))

```

ActiveAdmin.register Post do
  show :title => :my_title_method do
    # ...
  end
  # OR
  show :title => proc{ post.title } do
     # ...
  end
end
```
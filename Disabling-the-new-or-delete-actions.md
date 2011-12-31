To enable or disable defaults CRUD actions from your resource, just add in `app/admin/posts.rb`::

## Disable the new and destroy action 
```ruby
ActiveAdmin.register Post do
  # Disable the new action and button, but you can still edit your records
  actions  :index, :edit, :show, :update
end
```

## Enable the destroy action
```ruby
ActiveAdmin.register Post do
  # Disable the new action and button, now you can delete records
  actions  :index, :destroy, :edit, :show, :update
end
```
To customize the resource actions just add to your:

```ruby
ActiveAdmin.register Post do
  # Disable the new action and button, but you can still edit your records
  actions  :index, :edit, :show, :update
end

ActiveAdmin.register Post do
  # Disable the new action and button, now you can delete records
  actions  :index, :destroy, :edit, :show, :update
end
```
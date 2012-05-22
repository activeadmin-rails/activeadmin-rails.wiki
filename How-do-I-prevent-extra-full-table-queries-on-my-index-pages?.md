Full table queries are generated for all associated tables via belongs_to associations. You can see this behavior by using a basic model and registering it with ActiveAdmin:

```ruby
class Order < ActiveRecord::Base
  belongs_to :user
end

ActiveAdmin.register Order do
end
```

For every belongs_to definition defined, a corresponding full table query is triggered when loading the index page of a resource:

```sql
User Load (100ms)  SELECT `users`.* FROM `users`
```

This happens because the filters in the sidebar, by default, load all entries from the belongs_to table for easy filtering. To disable this behavior, simply add a single filter:

```ruby
ActiveAdmin.register Order do
  filter :id
end
```

This overrides the default functionality of providing filters for every field and every belongs_to relationship.
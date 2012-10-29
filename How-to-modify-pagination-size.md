To change the items per page for all resources, add the following to `config/initializers/active_admin.rb`

`config.default_per_page = 100`

To make changes on a per resource basis, use this:

`config.per_page = 100`

To make changes on a per action basis, use this:

```
# increase items per page for pagination
controller do
  before_filter :only => :index do
    @per_page = 100
  end
end
```
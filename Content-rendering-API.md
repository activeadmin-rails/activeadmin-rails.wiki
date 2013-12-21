Goal of this page - give you same overview of configuration commands and options available in ActiveAdmin. Some kind of DSL API Reference.

Here I will try to show you all power of ActiveAdmin.

### OOP access

You can access your ActiveAdmin resources and pages as objects too.

```ruby
ActiveAdmin.register Bank do
  controller do
    p self # => Admin::BanksController
  end
end
```

```ruby
>> puts Admin::BanksController.ancestors[0..12]
Admin::BanksController
ActiveAdmin::ResourceController
ActiveAdmin::BatchActions::Controller
ActiveAdmin::ResourceController::Sidebars
ActiveAdmin::ResourceController::Scoping
ActiveAdmin::ResourceController::DataAccess
ActiveAdmin::ScopeChain
ActiveAdmin::Callbacks
ActiveAdmin::ResourceController::Decorators
ActiveAdmin::ResourceController::ActionBuilder
ActiveAdmin::BaseController
ActiveAdmin::BaseController::Authorization
MethodOrProcHelper
```

Pages as well:

```ruby
ActiveAdmin.register_page "Dashboard" do

end
```
Becomes: `Admin::DashboardController` inherited from `ActiveAdmin::PageController`

### DSLs

There is several types of DSLs in active admin.

```ruby
ActiveAdmin.register Bank do
  p self.class # => ActiveAdmin::ResourceDSL
end
```

**`ActiveAdmin::ResourceDSL`** contains also
* `ActiveAdmin::Filters::DSL`
* `ActiveAdmin::DSL`

#### ActiveAdmin::DSL

* `action_item`
* `config`
* `include`
* `navigation_menu`
* `batch_action`
* `controller`
* `run_registration_block`
* `breadcrumb`
* `decorate_with`
* `menu`
* `sidebar`

#### ActiveAdmin::Filters::DSL

* `filter`
* `preserve_default_filters!`
* `remove_filter`

#### ActiveAdmin::ResourceDSL

* `action`
* `after_update`
* `before_update`
* `permit_params`
* `actions`
* `around_filter`
* `belongs_to`
* `scope`
* `after_build`
* `before_build`
* `collection_action`
* `scope_to`
* `after_create`
* `before_create`
* `csv`
* `show`
* `after_destroy`
* `before_destroy`
* `form`
* `skip_after_filter`
* `after_filter`
* `before_filter`
* `index`
* `skip_before_filter`
* `after_save`
* `before_save`
* `member_action`
* `skip_filter`

### Rendering DSLs

When we do
```ruby
ActiveAdmin.register Bank do
  show do
    # here is a differnet
    self.class # => ActiveAdmin::Views::IndexAsTable
  end
end
```

#### `ActiveAdmin::Views::IndexAsTable`
Includes:

* `ActiveAdmin::Component`
* `Arbre::Component`
* `Arbre::HTML::Div`
* `Arbre::HTML::Tag`
* `Arbre::Element`
* `Arbre::Rails::Rendering`
* `Arbre::Element::BuilderMethods`


#### `ActiveAdmin::Views::Pages::Show`

* `ActiveAdmin::Comments::ShowPageHelper`
* `ActiveAdmin::Views::Pages::Show::DefaultMainContent`
* `ActiveAdmin::Views::Pages::Base`
* `Arbre::HTML::Document`
* `Arbre::HTML::Tag`
* `Arbre::Element`
* `Arbre::Rails::Rendering`
* `Arbre::Element::BuilderMethods`

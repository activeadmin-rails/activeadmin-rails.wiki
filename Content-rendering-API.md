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

#### How to extend?

For pages you can extend `ActiveAdmin::PageController` and for resource controllers -- `ActiveAdmin::ResourceController`.

----

## DSLs

There is several types of DSLs in active admin.

```ruby
ActiveAdmin.register Bank do
  p self.class # => ActiveAdmin::ResourceDSL
end
```

**`ActiveAdmin::ResourceDSL`** contains also
* `ActiveAdmin::Filters::DSL`
* `ActiveAdmin::DSL`

### ActiveAdmin::DSL

#### **`action_item(options = {}, &block)`**

Adds a new action link to the resource (top bar). Available options: `:only`, `:except`, `:if`. For :if option you can pass block/lambda or string/symbol (name of method). :except and :only can symbol or array of symbols.

```ruby
action_item :only => :show, :if => :not_approved? do
  link_to('Approve', [:approve, :admin, resource])
end
```

Block passed to `action_item` will be executed once for page. If it "show" page - you can use `resource` variable. If you want to make custom controller action, make sure this route defined. You can use `member_action` and `collection_action` to define custom controller actions. Block executing inside `ActiveAdmin::Views::ActionItems` instance.

To disable several actions use:
```ruby
actions :all, :except => [:new, :destroy]
```
[RDoc](http://rdoc.info/github/gregbell/active_admin/master/ActiveAdmin/DSL:action_item)

----

#### **`config`**
#### **`include`**
#### **`navigation_menu`**
#### **`batch_action(title, options = {}, &block)`**

Main article about [batch actions](http://www.activeadmin.info/docs/9-batch-actions.html).

Add a new batch action item to the resource. By default batch_actions are enabled, and you need to make `selectable_column` in index page. To disable batch actions, put `config.batch_actions = false`.

Available options: `:if`, `:sort_order`, `:confirm`, also can pass `false` to remove action.

```ruby
batch_action :flag do |selection|
  Post.find(selection).each { |p| p.flag! }
  redirect_to collection_path, :notice => "Posts flagged!"
end

batch_action :destroy, false

index do
  selectable_column
  # ..
end
```
[RDoc](http://rdoc.info/github/gregbell/active_admin/master/ActiveAdmin/DSL:batch_action)

----

#### **`controller`**
#### **`run_registration_block`**
#### **`breadcrumb`**
#### **`decorate_with`**
#### **`menu`**
#### **`sidebar(name, options = {}, &block)`**

Add extra block (panel) to sidebar area. It will be shown on all pages by default. On index page it will appear below filters section. Reflect to class `ActiveAdmin::SidebarSection`. For title can be localised, see source code below.

```ruby
def title
  I18n.t("active_admin.sidebars.#{name.to_s}", :default => name.to_s.titlecase)
end
```

Available options: `:partial`, `:icon`, `:only`, `:except`, `:if`.

[RDoc](http://rdoc.info/github/gregbell/active_admin/master/ActiveAdmin/DSL:sidebar)

----

### ActiveAdmin::Filters::DSL

#### **`filter`**
#### **`preserve_default_filters!`**
#### **`remove_filter`**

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

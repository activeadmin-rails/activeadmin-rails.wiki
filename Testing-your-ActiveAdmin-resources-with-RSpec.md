ActiveAdmin comes with its own tests, so your testing can be limited to verifying the configuration of your application and resources.

This wiki is a work in progress, but can be used as a reference.

### Ensuring a resource exists
`ActiveAdmin.application.namespaces[:admin].resources.should have_key("AdminUser")`


***

For the items below, assume the following:
```ruby
let(:resource_class) { YourResource }
let(:all_resources)  { ActiveAdmin.application.namespaces[:admin].resources }
let(:resource)       { all_resources.find_by_key(resource_class) }
```

### Verify resource name
`resource.resource_name.should == "YourResource"`

### Verifying menu display
```ruby
resource.should be_include_in_menu
resource.menu_item_menu_name.should == "Your Resources"
```

### Verifying defined actions for a resource
`resource.defined_actions.should =~ [:create, :new, :update, :edit, :index, :show, :destroy]`

### Verifying scope
`resource.scope_to.should == :current_user`

### Verifying page details
```ruby
subject { get :index }
it { subject.should be_success }
let(:partial) { "admin/Your Resource/_index" }
it { subject.should render_template(:partial => partial) }
```
Active_admin works well with CanCan 1.6.7. (1.6.6 was removed)

1.app/models/ability.rb

```ruby
class Ability
  include CanCan::Ability

  def initialize(user)
    user ||= AdminUser.new       
    case user.role      
      when "admin"
        can :manage, :all
      when "editor"
        can :manage, Post   
        cannot [:destroy,:edit], Post   
      end
  end 
end  
```

2.app/controllers/application_controller.rb
   
```ruby
    rescue_from CanCan::AccessDenied do |exception|
      redirect_to admin_dashboard_path, :alert => exception.message
    end

    def current_ability
      @current_ability ||= Ability.new(current_admin_user)
    end
```

3.app/admin/admin_users.rb

```ruby
# encoding: UTF-8
ActiveAdmin.register AdminUser do    
  menu :if => proc{ can?(:manage, AdminUser) }     
  controller.authorize_resource 
end 
```

**Note:** If you `load_resource` on an `index` action, ActiveAdmin will fail.

If you want deep integration between CanCan and ActiveAdmin > 0.4.4, put [this gist](https://gist.github.com/3040303) in a Rails initializer. What it will do for you:

* It will properly load and authorize all your resources.
* Menus will only appear if the current user has the ability to access those resources.
* On the index page, only the actions (links in rightmost column) that the current user has the ability to perform will appear.
* On all resource pages, only the action items (buttons in top-right) that the current user has the ability to perform will appear.
* If you use ActiveAdmin's [auto_link](https://github.com/gregbell/active_admin/blob/master/lib/active_admin/view_helpers/auto_link_helper.rb#L5) helper, it will only create a link if the current user has the ability to view that resource.

The gist has only been tested on the latest ActiveAdmin. It may not work if you are using version 0.4.4.

ActiveAdmin version 0.6 includes [AuthorizationAdapters](http://www.activeadmin.info/docs/13-authorization-adapter.html) that supersedes this document. ActiveAdmin v0.6 also includes a powerful [CanCanAdapter](http://www.activeadmin.info/docs/13-authorization-adapter.html#using_the_cancan_adapter) that makes access control levels simple to setup. 

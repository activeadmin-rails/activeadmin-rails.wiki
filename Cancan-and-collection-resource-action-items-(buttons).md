In order to get CanCan to work with actions that work on the collection of items in a resource (e.g. new, import, export) you need to check for CanCan abilities like so: (from [#72](https://github.com/gregbell/active_admin/issues/72#issuecomment-2361385))

```
ActiveAdmin.register Post do
  action_item :only => [:edit, :show] do
    if controller.current_ability.can?( :change_password, resource ) 
      link_to "Change Password", change_password_app_admin_user_path( resource )
    end
  end
end
```
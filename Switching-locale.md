If your use case is to be able to switch locale with language links and persist this locale, here is a way.

You set a default locale in a before filter by adding the following lines to ```application_controller.rb```:
```ruby
  before_filter :set_locale

  def set_locale
    I18n.locale = params[:locale] || I18n.default_locale
  end

  def default_url_options(options={})
    { :locale => I18n.locale }
  end
```
or follow [Specifying locale](https://github.com/gregbell/active_admin/wiki/Specifiying-locale)

Let's add a menu for selecting languages in ```active_admin.rb```:

```ruby
 config.namespace :admin do |admin|
    app.build_menu :utility_navigation do |menu|
      menu.add :label => "Languages" do |lang|
        lang.add :label => "English",:url => proc { url_for(:locale => 'en') }, id: 'i18n-en', :priority => 1
        lang.add :label => "Mexican",:url => proc {  url_for(:locale => 'es') }, id: 'i18n-es', :priority => 2
      end
      menu.add :label => proc{ display_name current_active_admin_user},
                :url => '#',
                :id => 'current_user',
                :if => proc{ current_active_admin_user? }
      app.add_logout_button_to_menu menu
    end
  end
```

Prefix url with the locale in ```routes.rb```:

```ruby
  scope ":locale", :path_prefix => '/:locale' do
    ActiveAdmin.routes(self)
  end
```

You now have an active admin app that persists locale between queries and permits the user to choose his locale.
To use [CKEditor](http://ckeditor.com/) in Active Admin, you need to do four things:

1. Add [CKEditor](https://github.com/galetahub/ckeditor) to your Gemfile
```
gem 'ckeditor'
```
2. Add the CKEditor stylesheet to active admin (in _config/initializers/active_admin.rb_)
```
config.register_javascript 'ckeditor/ckeditor.js'
```
3. Change your form to a partial
```
ActiveAdmin.register User do
  form :partial => "user_form"
```
4. Add the ```ckeditor``` class to your input field in the partial (in admin/users/__user_form.html.haml_) ([HAML](http://haml-lang.com/) style code)
```
= semantic_form_for [:admin, @user] do |f|
  = f.input :description, :input_html => {:class => :ckeditor}
  = f.submit
```
a) If you don't want to use haml-syntax, you could also do this (in admin/users/_user_form.html.erb)
```
<%= semantic_form_for [:admin, @user] do |f| %>
  <%= f.input :description, :input_html => {:class => :ckeditor} %>
  <%= f.submit %>
<% end %>
```

5. To compile ckeditor assets in production (if you get ckeditor/init.js not precompiled error) you should set these assets to precompile in config/application.rb
```
config.assets.precompile += ['active_admin.css', 'active_admin.js', 'ckeditor/ckeditor.js']
```

Presto! You're done :-)

Or you can do in your ActiveAdmin model

    ActiveAdmin.register Product do
      form do |f|
        f.inputs "Details", :multipart => true do
          f.input :title
        end
        f.inputs "Content" do
          f.input :description, :input_html => { :class => "ckeditor" }
        end
        f.buttons
      end
    end
To use [CKEDitor](http://ckeditor.com/) in Active Admin, you need to do four things:

1. Add [Ckeditor](https://github.com/galetahub/ckeditor) to your Gemfile
```
gem 'ckeditor'
```
for rails 3.2 use this
```
gem "ckeditor", "3.7.0.rc3"
```
2. Add the ckeditor stylesheet to active admin (in _config/initializers/active_admin.rb_)
```
config.register_javascript 'ckeditor/ckeditor.js'
```
3. Change your form to a partial
```
ActiveAdmin.register User do
  form :partial => "user_form"
```
4. Add the ckeditor class to your input field in the partial (in admin/users/__user_form.html.haml_) ([HAML](http://haml-lang.com/) style code)
```
= semantic_form_for [:admin, @user] do |f|
  = f.input :description, :input_html => {:class => :ckeditor}
```

4.a If you don't want to use haml-syntax, you could also do this (in admin/users/_user_form.html.erb)
```
<%= semantic_form_for [:admin, @page] do |f| %>
  <%= f.input :title %>
  <%= f.input :body, :input_html => {:class => :ckeditor} %>
  <%= f.submit %>
<% end %>
```
Presto! You're done :-)
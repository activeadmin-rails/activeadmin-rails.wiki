## Submit & Cancel Buttons

In order to have Active Admin-style submit & cancel buttons, a hacky approach is unfortunately necessary because the usual ```f.actions``` is a special function defined in Active Admin, and is not accessible from your partial.

However there is hope! If you want to have a consistent look on your forms, you can easily trick the browser into using Active Admin's styling rules:
```erb
  <%= a.actions do %>
    <%= a.action :submit %>
    <li class="cancel"><%= link_to "Cancel", post %></li>
  <% end %>
```

**Note -** you can change the 'cancel' link to go anywhere you want. In the above, it redirects to the Post index page. Be sure to change ```post``` to the name of your model!


## Datepicker
If, for some reason or another, you had to use a form partial, and you want to add a datepicker, you have to go about it a little differently, as :as => :datepicker won't work. Instead, do this ([HAML](http://haml-lang.com/) style):

```haml
= semantic_form_for [:admin, @user] do |f|
  = f.inputs "General" do
    = f.input :birth_date, :as => :string, :input_html => {:class => "datepicker"}
```

## Use the default ActiveAdmin::FormBuilder
You can access of the standard active_admin form builder addons by give semantic_form_for a builder arg like this:

```haml
= semantic_form_for [:admin, @user], builder: ActiveAdmin::FormBuilder do |f|
  = f.inputs "General" do
     f.input :birth_date, :as => :string, :input_html => {:class => "datepicker"}
```
It's a little tricky because they don't buffer output the same, you usually only need a <%= for the last top-level wrapper.

## Render partials within `form` block

For when you want to render only part of a form from a partial:

```rb
# In app/admin/foos.rb
render partial: 'bar_inputs', locals: { f: f }
```

Create a .html.arb file at app/views/active_admin/resource/_bar_inputs.html.arb with the contents you want in the partial, e.g.

```rb
# Note the `inputs` call has been changed to `f.inputs` on the first line:
f.inputs 'Some fields' do
  f.input :name
  f.input :title
  f.input :description
end
```

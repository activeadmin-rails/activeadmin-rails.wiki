As described in https://github.com/gregbell/active_admin/issues/609,
in order to show / hide form fields (e.g. based on CanCan rules), you need to extract the form into a partial. However, this is very easy and clean:

Thus:
_(users.rb)_
```
ActiveAdmin.setup do |config|
  form do |f|
    f.inputs "General"
      f.input :name
    f.buttons
```
Becomes (in HAML):
_(users.rb)_
```
ActiveAdmin.setup do |config|
  form :partial => "user_form"
```
And _(_user_form.html.haml)_
```
= semantic_form_for [:admin, @user] do |f|
  = f.inputs "General" do
    = f.input :first_name
  = f.buttons
```
Note that if your default namespace is not admin, :admin needs to be changed to what it is.

And so you can do this:
```
= semantic_form_for [:admin, @user] do |f|
  - if some_complex_logic
    = f.inputs "General" do
      = f.input :first_name
    = f.buttons
```
And in CanCan
```
= semantic_form_for [:admin, @user] do |f|
  - if can? :edit, User
    = f.inputs "General" do
      = f.input :first_name
    = f.buttons
```
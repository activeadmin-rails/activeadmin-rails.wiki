If, for some reason or another, you had to use a form partial, and you want to add a datepicker, you have to go about it a little differently, as :as => :datepicker won't work. Instead, do this ([HAML](http://haml-lang.com/) style):

```

= semantic_form_for [:admin, @user] do |f|
  = f.inputs "General" do
    = f.input :birth_date, :as => :string, :input_html => {:class => "datepicker"}
```
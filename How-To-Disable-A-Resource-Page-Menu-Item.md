There may be an instance where you would want to have a resource generated for your model, but might not currently want an navigation menu item displaying for it. 

Here is how you would address that specific issue:

```ruby
ActiveAdmin.register ClassName do
    menu false
end
```
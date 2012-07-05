ActiveAdmin uses [InheritedResources](https://github.com/josevalim/inherited_resources/) for this functionality. Read especially [this part of the documentation](https://github.com/josevalim/inherited_resources/#overwriting-actions). So, you can do, for example:

```ruby
ActiveAdmin.register ClassName do
  controller do
    def index
      # my custom code
      index!
    end
  end
end
```
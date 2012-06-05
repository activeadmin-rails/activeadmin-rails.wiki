# Coming Soon

This feature is not yet available in Active Admin, it is still under process in [#1117](https://github.com/gregbell/active_admin/pull/1117), and still needs testing (hint, hint).

# Example Usage with Draper

Add [draper](http://github.com/jcasimir/draper) to the `Gemfile`.

```ruby
# Gemfile
gem 'draper'
```

Assuming a post and a post decorator

```ruby
class Post < ActiveRecord::Base; end

class PostDecorator < ApplicationDecorator
  decorates :post

  def image
    h.image_tag model.image_url
  end
end
```

Then the following is possible

```ruby
ActiveAdmin.register Post do
  decorate_with PostDecorator

  index do
    column(:title)
    column(:image)
  end

  show do
    attributes_table do
      row(:title)
      row(:image)
    end
  end
end
```
# Coming Soon

This feature was introduced in 0.5.1 by [#1117](https://github.com/gregbell/active_admin/pull/1117).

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
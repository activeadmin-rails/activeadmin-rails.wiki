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

# Upgrading to Draper 1.1

What you need:

1. Draper 1.1, obviously
2. the patch https://github.com/gregbell/active_admin/pull/1896
3. to delegate the ID column with `delegate :id` in your decorator
4. to delegate `:reorder` and some Kaminari methods in your collection decorator, which can be achieved in 2 ways:

for all collection decorators, in an initializer:

    Draper::CollectionDecorator.delegate :reorder, :page, :current_page, :total_pages, :limit_value, :total_count, :num_pages

or just for some ones, let's say for the admin ones:

    class Admin::CollectionDecorator < Draper::CollectionDecorator
      delegate :reorder, :page, :current_page, :total_pages, :limit_value, :total_count, :num_pages
    end
    class Admin::UsersDecorator < Admin::CollectionDecorator
    end

ActionView::Template::Error (wrong number of arguments (0 for 1)):
    1: insert_tag renderer_for(:index)
  will_paginate (3.0.7) lib/will_paginate/active_record.rb:149:in `select_for_count'
  activerecord (3.2.14) lib/active_record/relation/calculations.rb:201:in `perform_calculation'
  activerecord (3.2.14) lib/active_record/relation/calculations.rb:159:in `calculate'
  activerecord (3.2.14) lib/active_record/relation/calculations.rb:58:in `count'
  /home/administrator/.rvm/gems/ruby-1.9.3-p484@tenna_application/bundler/gems/active_admin-b41450a52c09/lib/active_admin/views/components/paginated_collection.rb:106:in `page_entries_info'

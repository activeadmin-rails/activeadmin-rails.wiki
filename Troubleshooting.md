### Expected app/admin/admin_user.rb to define AdminUser

The old resource generator generated singular filenames in app/admin, which could cause some issues running rake tasks from cron, etc. The fix is just to rename the files (i.e. `app/admin/admin_user.rb` becomes `app/admin/admin_users.rb`).
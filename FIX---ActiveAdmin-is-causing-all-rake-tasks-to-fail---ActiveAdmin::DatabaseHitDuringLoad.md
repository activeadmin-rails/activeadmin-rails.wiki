ActiveAdmin is causing all rake tasks to fail - ActiveAdmin::DatabaseHitDuringLoad

In my current project , while migrating tables in production i got an unusual error

ActiveAdmin::DatabaseHitDuringLoad: Your file, app/admin/payment.rb (line 4), caused a database error while Active Admin was loading. This is most common when your database is missing or doesn't have the latest migrations applied. To prevent this error, move the code to a place where it will only be run when a page is rendered. Original error message: Mysql2::Error: Table 'test_db.users' doesn't exist: SELECT `users`.* FROM `users`

this was because of "collection" part of filters that I had for one particular model.  

```ruby
filter :device_token ,:as => :select,:collection => User.all.map{|user| user.device_token}
```
It was fixed using a proc in the filter
```ruby
filter :device_token ,:as => :select,:collection => proc{ User.all.map{|user| user.device_token} }
```
The active admin register block is interpreted when running migrations, so it was calling User.all. Putting in a proc delays the call to when the view gets rendered.

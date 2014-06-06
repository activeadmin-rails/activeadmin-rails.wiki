1. Install cancan gem, include it in your gemfile

  ```ruby
  gem 'cancan'
  ```

2. Run  `rails g cancan:ability`

3. Add Role column to AdminUsers Table

  ```
  $ rails g migration add_role_to_admin_users role:string
  ```

4. Go to `config/intializers/active_admin.rb` and uncomment

  ```ruby
  #config.authentication_method = :authenticate_admin_user!
  ```

5. Run the migrations

  ```
  rake db:migrate
  ```

6. Add role to AdminUser form

7. Update Adminusers with roles
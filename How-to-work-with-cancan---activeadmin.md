Install cancan gem 
1.Include gem 'cancan' into Gemfile.
2.run rails g cancan:ability
3.Add Role column to AdminUsers Table
  $ rails g migration add_role_to_admin_users role:string

4. 
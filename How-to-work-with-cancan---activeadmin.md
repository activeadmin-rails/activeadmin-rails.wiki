Install cancan gem 
 1.Include  
     **gem 'cancan'**    into Gemfile.

 2.run  **rails g cancan:ability**

3.Add Role column to AdminUsers Table

   **$ rails g migration add_role_to_admin_users role:string**

4. go to config/intializers/active_admin.rb

   UnCommnet this line
   #config.authentication_method = :authenticate_admin_user!
**  config.authentication_method = :authenticate_admin_user!**


5.**rake db:migrate**

6.Add role to AdminUser form
7.Update Adminusers with roles

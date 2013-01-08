As some activeadmin functionality is provided via jQuery, it is loaded within the activeadmin JavaScript manifest files. However, this can cause problems if the host application is itself using jQuery. 

If you look at the activeadmin [base manifest file](https://github.com/gregbell/active_admin/blob/master/app/assets/javascripts/active_admin/base.js) you'll see where the additional jquery load is called. The last call in the base manifest is to the activeadmin application manifest. Therefore there is an easy way to bypass the unwanted additional jquery load.

Change this line in you application's /app/assets/javascripts/active_admin.js:

    //= require active_admin/base
To

    //= require active_admin/application

That way active admin's javascript code will be loaded without reloading jquery.

However, note that for this to work seamlessly, you may need all these declarations in your app's application.js manifest:

    //= require jquery
    //= require jquery-ui
    //= require jquery_ujs
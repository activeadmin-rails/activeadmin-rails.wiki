_NOTE: This Wiki is written by the community and not maintained by the ActiveAdmin team, that means things can be outdated, broken or wrong!_

Although 1.0.0 has been 'in progress' since [October 2013](https://github.com/activeadmin/activeadmin/commit/5f24d8084ead27db2782e1d02243569f61ce90ee) the '1.0.0.pre' gems are stable and usable with Rails 4.2, see [Upgrading](Upgrading-ActiveAdmin). 1.0.0.pre4 also allows use with Rails 5.0.

## Introductory Tutorials
* [GoRails episode](https://gorails.com/episodes/using-activeadmin-to-build-an-admin-ui) (2016)
* [Easy Admin Interfaces with Active Admin in Rails](https://www.sitepoint.com/easy-admin-interfaces-active-admin-rails/) ([sample code](https://github.com/echessa/active_admin_example)) (2014)
* [Getting Started with Rails... Adding ActiveAdmin and Markdown](https://reinteractive.net/posts/43-activeadmin-and-markdown-on-your-15-minute-blog-part-4) (2013)
* [Railscasts #284](http://railscasts.com/episodes/284-active-admin) (2011)
* [ActiveAdmin Cheat Sheet](http://engineering.coachup.com/activeadmin-cheat-sheet/)

## Documentation
* [README file](https://github.com/activeadmin/activeadmin/blob/master/README.md)
* [Official Documentation](https://github.com/activeadmin/activeadmin/tree/master/docs#activeadmin-documentation) (master)
* [Unofficial Documentation](http://www.activeadmin.org/docs/documentation.html) (1.0.0.pre4)
* [Original documentation](http://activeadmin.info/docs/documentation.html) (v0.6, out of date)
* [YARD](http://www.rubydoc.info/github/activeadmin/activeadmin) (master)

## Example Apps
* [Demo Store](https://github.com/activeadmin/demo.activeadmin.info). A store application to use in tutorials.
* [SprintApp](https://github.com/macfanatic/SprintApp). Project management and time tracking. Unmaintained since Oct. 2014, based on fork of ActiveAdmin 0.5.
* [Active Invoices](https://github.com/ianmurrays/active_invoices). Very simple invoicing application unmaintained since 2012.

## Help Forums
* [StackOverflow](http://stackoverflow.com/questions/tagged/activeadmin) (Recommended)
* [Google Groups](http://groups.google.com/group/activeadmin) (Inactive)
* IRC [#activeadmin](https://webchat.freenode.net/?channels=activeadmin) (Inactive)
* [Gitter](https://gitter.im/activeadmin/activeadmin) (Inactive)

Please open issues for bugs and enhancements only, not general help requests.

## Architecture, Design
* [Building Web Apps with Active Admin](http://reverbhq.com/blog/2012/08/building-web-apps-with-activeadmin/) (Philippe Creux, 2012)
* [Mastering ActiveAdmin](http://staal.io/blog/2013/02/26/mastering-activeadmin/) (Boris Staal, 2013)
* [UI Components in Rails](https://medium.com/@alessandro1997/ui-components-in-rails-7f9373f0f2f) Arbre? Cells? PORO+Docile.

## Users, Authentication and Authorization
### Devise
* [How to Implement a Single User Model with Rails, ActiveAdmin, and Devise](http://dan.doezema.com/2012/02/how-to-implement-a-single-user-model-with-rails-activeadmin-and-devise/)
* [[How to invite users in active admin with devise invitable]]
* [Create an ActiveAdmin account by Cloning a Devise User account](https://coderwall.com/p/k4bbnq/create-an-activeadmin-account-by-cloning-a-devise-user-account)
* [Implementing Devise Single Sign On with ActiveAdmin](https://coderwall.com/p/xalqmq/rails-4-extranet-and-e-commerce-application-implementing-devise-single-sign-on-with-active-admin-comfy-mexican-sofa-and-spree-commerce)

### OAuth
* [[Log in through OAuth providers]]
* [Facebook authentication on ActiveAdmin](http://helabs.com/blog/2014/04/07/facebook-authentication-on-activeadmin/)
* [Salesforce OAuth2 authentication with Active Admin](http://ejholmes.io/2012/04/08/active-admin-with-omniauth.html)

### Other
* [[How to add User Accounts for users to administer their personal accounts]]
* [Tracking user logins and displaying results in ActiveAdmin](https://labs.kollegorna.se/blog/2015/05/activeadmin-logins/)
* [ActiveAdmin and CanCan](http://blog.genuitytech.com/2012/02/26/activeadmin-and-cancan/)

## Resources
* [[Set page title]]
* [[Define a resource inside an engine]]
* [[How to display the version tag and commit hash of the currently deployed source on the dashboard]]

## Forms
* [[Form Partial Tricks]]
* [[Nested forms with polymorphic association in Active Admin Formtastic]]
* [[Showing an uploaded image in the form]]
* [[Nested model form image upload]]
* [[CKEditor integration]]
* [[Combine datetime picker with activeadmin]]
* [[Change datepicker I18n]]

## Charts
* [Adding Google Charts to your Active Admin Application](https://spin.atomicobject.com/2016/11/23/adding-google-charts-active-admin-application/) uses Chartkick
* [Custom activeadmin pages with charts](http://juanda.me/create-custom-activeadmin-pages-with-charts)
http://juanda.me/create-custom-activeadmin-pages-with-charts

## Other
* [[Switching locale]]
* [[Include javascript before the rest of the active_admin javascripts]]
* [[Monkey patching ActiveAdmin internals to display images by default in tables, forms, and shows]]

## Third-party

### Integrating with other gems
* [[Auditing via paper_trail (change history)]]
* [[Use Spork]]
* [[How to work with AASM]]
* [[How to work with acts-as-taggable-on]]
* [[How to Add In Page Editing Using Gem best_in_place]]

See also [[Plugins]]

## Alternatives
### Ruby on Rails
* [RailsAdmin](https://github.com/sferik/rails_admin), see this [comparison article](http://batsov.com/articles/2011/11/20/admin-interfaces-for-rails-apps-railsadmin-vs-activeadmin/).
* [Administrate](https://github.com/thoughtbot/administrate) Newer project by Thoughtbot.

See also lists on [LibHunt Awesome Ruby](https://ruby.libhunt.com/categories/22-admin-interface)
and [Awesome-Ruby.com](http://awesome-ruby.com/#awesome-ruby-admin-interface).
### Other
* [ExAdmin](https://github.com/smpallen99/ex_admin) for Phoenix Elixir, see [comparison](www.akitaonrails.com/2016/12/06/coherence-and-exadmin-devise-and-activeadmin-for-phoenix).
* [Ember CLI Admin](http://ember-admin.com/) for Ember.
* [Forest](http://www.forestadmin.com/compare/forest-vs-activeadmin) Hosted commercial solution.

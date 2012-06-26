Q:  Is it possible to limit the results in an index page of a resource with active admin based on the role of that user?  I see you can use CANCAN to limit things at the action level but can you do it at the record level. For instance I have an admin app that allows users to manage conferences.  Is there a way I can limit my resource pages so that each user can only modify records that belong to their conference?

A: [[Enforce CanCan constraints]]
  
Q: MongoDB or other ORMs?

A: No official support.  Some forks have been made.  See https://github.com/gregbell/active_admin/issues/26

Q: Where can I find documentation on Arbre DSL ? I've solved my immediate needs through experimentation and a quick look through the source but if there's a fuller description, please point me at it.  If not, I may be able to offer the odd few hours now and then to contribute.

Q: I particularly want to change the view on the show screen, to have some fields output as "raw"  (ie so embedded html tags like `<br />` are respected.  Any pointers please?

Q: I would like to return the user to their last URL if they try to go into the app without being logged in, and then sign in successfully.  Adding a before_filter in the ActiveAdmin config to capture the last_url doesn't accomplish that because the Admin controller never gets as far as that filter. I'm using Devise for authentication.  What hook can I use to prepend the requisite before_filter?

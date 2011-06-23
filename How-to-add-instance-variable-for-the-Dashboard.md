Active Admin **does not support** this functionality. The instance variables are not set in any children contexts due to the manner in which the views are constructed as classes. The variables should be passed in to the render call as **local variables**:
 
```ruby
 section "Stats" do
   @accounts_count = Account.count
   div do
     render 'stats', locals => { :accounts_count => @accounts_count }
   end
 end
```

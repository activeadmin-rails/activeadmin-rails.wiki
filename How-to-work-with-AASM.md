To modify the state of an AASM instance while still going through the transitions, here is what you can do:

```ruby
class YourModel < ActiveRecord::Base
  # temporary variable used in ActiveAdmin after_save
  attr_accessor :active_admin_requested_event
end
```

```ruby
ActiveAdmin.register YourModel do
  after_save do |your_model|
    event = params[:your_model][:active_admin_requested_event]
    unless event.blank?
      # whitelist to ensure we don't run an arbitrary method
      safe_event = (your_model.aasm_events_for_current_state & [event.to_sym]).first
      raise "Forbidden event #{event} requested on instance #{your_model.id}" unless safe_event
      # launch the event with bang
      your_model.send("#{safe_event}!")
    end
  end

  form do |f|
    # your form ...

    # display current status as disabled to avoid modifying it directly
    f.input :status, :input_html => { :disabled => true }, :label => 'Current status'

    # use the attr_accessor to pass the data
    f.input :active_admin_requested_event, :label => 'Change status', :as => :select, :collection => f.object.aasm_events_for_current_state

  end
end
```

# Here is an alternate way, using controller actions
assuming you have aasm events defined,
admin/your_models.rb

```ruby
ActiveAdmin.register YourModel  do
  YourModel.aasm_events.each do |aasm_event|
    action = aasm_event[0]
    member_action action do
      @your_model = YourModel.find(params[:id])
      @your_model.send(action.to_s + "!")
      redirect_to admin_collection_object_path(@your_model)
    end
  end
end
```
views/admin/your_model/_show.haml

````haml
= your_model.aasm_current_state
- your_model.aasm_events_for_current_state.each do |event|
  =  link_to event.capitalize, send(event.to_s + "_admin_your_model_path")

```
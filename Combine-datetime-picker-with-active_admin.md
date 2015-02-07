
  <% menu label: "Owners" %>


  <% form do |f| %>
    <% panel 'Owners Information' do %>
      <%= tabs do %>
        <%= tab 'Basic' do %>



          <% f.inputs do %>
            <%= columns do %>
              <%= column max_width: "600px", min_width: "400px" do %>
                <%= span "Required Information" %>
                <%= status_tag 'active', :ok, class: 'important', id: 'status_123', label: 'Important' %>

                <%= f.input :unit_id, :label => "Unit number", :input_html => { :rows => 2, :style => 'width:10%'} %>
                <%= f.input :cell_phone, :label => "Cell phone?", :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :name, :label => "", :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :last_name, :label => "", :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.semantic_errors # shows errors on :base %>
                <%= f.semantic_errors *f.object.errors.keys %>
              <% end %>


              <%= column max_width: "600px", min_width: "400px" do %>
                <%= span "Optional Information" %>

                <%= f.input :storage_space_id, :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :email, :label => "Email", :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :encrypted_password, :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :reset_password_token, :input_html => { :rows => 2, :style => 'width:20%'} %>


                <%= f.input :home_phone, :label => "", :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :work_phone, :label => "", :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :voip_phone, :label => "", :input_html => { :rows => 2, :style => 'width:20%'} %>

                <%= f.input :first_car_plate, :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :second_car_plate, :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :third_car_plate, :input_html => { :rows => 2, :style => 'width:20%'} %>
                <%= f.input :motorcycle_plate, :input_html => { :rows => 2, :style => 'width:20%'} %>
              <% end %>
            <% end %>
          <% end %>
          <%= f.actions %>
        <% end %>


        <%= tab 'Advanced' do %>

          <%= columns do %>
            <%= column do %>
              <%= span "Column #1" %>
                <%= f.semantic_errors # shows errors on :base %>
                <%= f.semantic_errors *f.object.errors.keys %>
                <%= f.inputs %>
            <% end %>

            <%= column do %>
              <%= span "Column #2" %>
              <%= f.actions %>
            <% end %>
          <% end %>


        <% end %>
      <% end %>

    <% end %>
  <% end %>
<% end %>

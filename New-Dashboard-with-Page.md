
According to [0.5.0
release](http://reverbhq.com/blog/2012/08/activeadmin-0-5-0-is-released/),
the old `Dashbolds` are deprecated from 0.5.0, and will be removed from
0.6.0. The new way of creating dashboards is `register_page`. The
following is the template generated when you firstly install it by
`rails generate active_admin:install`.


    ActiveAdmin.register_page "Dashboard" do

      menu :priority => 1, :label => proc{ I18n.t("active_admin.dashboard") }

      content :title => proc{ I18n.t("active_admin.dashboard") } do
        div :class => "blank_slate_container", :id => "dashboard_default_message" do
          span :class => "blank_slate" do
            span "Welcome to Active Admin. This is the default dashboard page."
            small "To add dashboard sections, checkout 'app/admin/dashboards.rb'"
          end
        end

        # Here is an example of a simple dashboard with columns and panels.
        #
        # columns do
        #   column do
        #     panel "Recent Posts" do
        #       ul do
        #         Post.recent(5).map do |post|
        #           li link_to(post.title, admin_post_path(post))
        #         end
        #       end
        #     end
        #   end

        #   column do
        #     panel "Info" do
        #       para "Welcome to ActiveAdmin."
        #     end
        #   end
        # end
      end # content
    end

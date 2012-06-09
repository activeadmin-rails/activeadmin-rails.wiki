The [default dashboard](https://github.com/gregbell/active_admin/blob/master/lib/generators/active_admin/install/templates/dashboards.rb) has this example in the code comments:

    # == Conditionally Display
    # Provide a method name or Proc object to conditionally render a section at run time.
    #
    # section "Membership Summary", :if => :memberships_enabled?
    # section "Membership Summary", :if => Proc.new { current_admin_user.account.memberships.any? }

You can't get access to the dashboard controller by doing:

    ActiveAdmin::Dashboards.build do
      controller do
        def memberships_enabled?
          true
        end
      end
    end

because [Dashboard](https://github.com/gregbell/active_admin/blob/master/lib/active_admin/views/pages/dashboard.rb) doesn't inherit from [DSL](https://github.com/gregbell/active_admin/blob/master/lib/active_admin/dsl.rb) like pages and resources do.

This doesn't work either:

    ActiveAdmin::Dashboards.build do
      def memberships_enabled?
        true
      end

      section "Membership Summary", :if => :memberships_enabled?
    end

Instead, you have to add the method to the dashboard controller directly:

    class Admin::DashboardController
      def memberships_enabled?
        true
      end
    end

To create a custom index action for a resource, follow this pattern - however, note that this will disable any filters:

```
controller do
  def index
    index! do |format|
      format.html { @users = User.where(:phone => 00000000).page(params[:page]).per(10) }
    end
  end
end
```
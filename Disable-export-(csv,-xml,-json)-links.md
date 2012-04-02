You can disable export links using a :download_links parameter when creating a presenter. Example

<pre>index :as => :grid, :download_links => false, :columns => 3 do |video|
  render video
end</pre>

Here I specified 3 parameters to index presenter - :as, :download_links and :columns count.
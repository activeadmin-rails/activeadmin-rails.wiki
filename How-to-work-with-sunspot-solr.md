Both activeadmin and sunspot-solr add method ```search``` to the models

An easy way to use both gems together is to use ```Model.solr_search()``` instead of ```Model.search()```

Reference: https://github.com/gregbell/active_admin/issues/694
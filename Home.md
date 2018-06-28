Remember:

* when we modify the table also modify the view. and run the generator for the table and the view.

* when change column name, if the column name is changed as labelKey or valueKey, you have to find it and change it manually.

* when reset database, create public migration and triplex migration. otherwise app will give `#PID<0.1024.0> running SceWeb.Endpoint (cowboy_protocol) terminated`
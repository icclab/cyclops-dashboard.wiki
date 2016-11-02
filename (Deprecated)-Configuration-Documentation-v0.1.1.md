### Configuration variables documentation

**Configuration variables**

Environment Variable                     *(Common in all use-cases)*
```env
Environment=Openstack                               #This will change depending on the use-case (Openstack, Cloudstack or Events are the currently available options. In new versions this is going to be unified)
```

Default admin account *(Common in all use-cases)*
```defadmin
DASHBOARD_ADMIN=dashboardadmin                      #Default admin account that will be created on the dashboard. Has to be different than the GK_ADMIN variable.
DASHBOARD_PASSWORD=pass1234                         #Password for the default account
```

Error reporter endpoints *(Common in all use-cases)*
```error
ERROR_REPORTER_ENABLED=false                        #Switch to enable or disable error reporter
ERROR_REPORTER_HOST=somehost                        #RabbitMQ host, where to report the errros
ERROR_REPORTER_PORT=15672                           #Port where the errors have to be reported
ERROR_REPORTER_VIRTUAL_HOST=/                       #RabbitMQ host
ERROR_REPORTER_USERNAME=someuser                    #RabbitMQ credentials
ERROR_REPORTER_PASSWORD=somepass                    #RabbitMQ password
```

Paths to user DB and Bills storage *(Common in all use-cases)*
```paths
DASHBOARD_DB_PATH=/home/ubuntu/sqlite/dashboard.db  #Path where the user database is located
BILLING_PDF_PATH=/home/ubuntu/bills                 #Path to the folder where the bills are going to be stored
DASHBOARD_USER_TABLE=dashboard_users                #Name of the table which contains the users.
```

Development variables *(Common in all use-cases)*
```dev
MAX_CACHED_USERS=5                                  #In incoming versions this variable will define how many users are going to be cached
DATA_PERIOD=5                                       #Incoming versions will implement that variable
CACHE=false                                         #Incoming versions will implement the Cache switch (not implemented)
```

[Gatekeeper service](https://github.com/icclab/gatekeeper) variables *(Common in all use-cases)*
```gate
GK_ADMIN=admin                                                         #Gatekeeper admin user 
GK_PASSWORD=pass1234                                                   #Gatekeeper password
GK_GET_UID=http://localhost:8000/admin/user/                           #Gatekeeper UID endpoint
GK_TOKEN_URL=http://localhost:8000/token/                              #Gatekeeper endpoint from which we get the token
GK_AUTH_URL=http://localhost:8000/auth/                                #Gatekeeper's Auth endpoint 
GK_AUTH_TOKEN_INFO_URL=http://localhost:8000/token/validate/           #Token validation endpoint
GK_LIST_USERS_URL=http://localhost:8000/admin/user/                    #Gatekeeper's user list Endpoint
```

Cyclops endpoints *(Common in all use-cases)*
```cyclops
UDR_USAGE_URL=http://localhost:8080/udr/usage/users/                   #UDR usage endpoint
UDR_METER_URL=http://localhost:8080/udr/meters                         #UDR meters endpoint
UDR_ENVIRONMENT_METER_URL=http://localhost:8080/udr/environment/meters #Environment meters endpoint
RC_RATE_URL=http://localhost:8080/rc/rate                              #RC rate endpoint
RC_RATE_STATUS_URL=http://localhost:8080/rc/rate/status                #RC Rate status endpoint
RC_CHARGE_URL=http://localhost:8080/rc/charge                          #RC charge record endpoint
BILLING_INVOICE_URL=http://localhost:8080/billing/invoice              #Billing invoice generation endpoint
PREDICTION_URL=http://localhost:8080/prediction                        #Prediction engine endpoint
```

Keystone variables *(Openstack usecase Environment=Openstack)*
```openstack
KEYSTONE_CYCLOPS_USERNAME=username                  #Keystone username (the account will require ceilometer access rights)
KEYSTONE_CYCLOPS_PASSWORD=password                  #Keystone password
KEYSTONE_CYCLOPS_DOMAIN=default                     #OpenStack domain
KEYSTONE_TENANT_NAME=services                       #OpenStack tenant name where the user is created
KEYSTONE_TOKEN_URL=http://server:5000/v2.0          #Keystone token url
KEYSTONE_METERS_URL=http://server:8777/             #Ceilometer url
CeilometerURL=http://server:8777/                   #Ceilometer url
KeystoneURL=http://server:5000/v2.0                 #Keystone token url
```


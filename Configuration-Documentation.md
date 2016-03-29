### Configuration variables documentation

**Configuration variables**

Environment Variable                     *(Common in all use-cases)*
```env
Environment=Openstack                    #This will change depending on the use-case (Openstack, Cloudstack or Events are the currently available options. In new versions this is going to be unified)
```

[Gatekeeper service](https://github.com/icclab/gatekeeper) variables *(Common in all use-cases)*
```gate
GK_ADMIN=admin                                               #Gatekeeper admin user 
GK_PASSWORD=pass1234                                         #Gatekeeper password
GK_GET_UID=http://localhost:8000/admin/user/                 #Gatekeeper UID endpoint
GK_TOKEN_URL=http://localhost:8000/token/                    #Gatekeeper endpoint from which we get the token
GK_AUTH_URL=http://localhost:8000/auth/                      #Gatekeeper's Auth endpoint 
GK_AUTH_TOKEN_INFO_URL=http://localhost:8000/token/validate/ #Token validation endpoint
GK_LIST_USERS_URL=http://localhost:8000/admin/user/          #Gatekeeper's userlist Endpoint
```

Default admin account *(Common in all use-cases)*
```defadmin
DASHBOARD_ADMIN=dashboardadmin           #Default admin account that will be created on the dashboard. Has to be different than the GK_ADMIN variable.
DASHBOARD_PASSWORD=pass1234              #Password for the default account
```

Paths to user DB and Bills storage *(Common in all use-cases)*
```paths
DASHBOARD_DB_PATH=/home/ubuntu/sqlite/dashboard.db  #Path where the user database is located
BILLING_PDF_PATH=/home/ubuntu/bills                 #Path to the folder where the bills are going to be stored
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


### Configuration variables documentation 

**OpenStack variables**

This variables are needed in order to use Keystone service. In this case **keystoneAccount** needs to be either part of the services tenant or an admin account which is present in all the tenants. However, we recommend the first option as it is easier to create a new account into the **services** tenant than adding the admin user to all the tenants.
```
keystoneUrl=http://IP:5000/v2.0          # Keystone User endpoint.
keystoneAdminUrl=http://IP:35357/v2.0    # Keystone Admin endpoint.
keystoneAccount=account                  # Admin/Services account.
keystonePassword=password                # Admin/Services password
keystoneTenant=services                  # Admin/Services tenant.
```

**Representation variables**

*timeSlices* variable defines in how many slices will the Detail graph will spread the data.
```
timeSlices=24                            # Number of represented slices in the detail graph.
nameField=resourceId                     # Default metadata identifier field
```

**Cyclops variables**

Cyclops Endpoints
``` 
billingUrl=http://IP:4569/command        # Billing Microservice endpoint
udrDataUrl=http://IP:4567/data           # UDR Microservice endpoint
cdrDataUrl=http://IP:4568/data           # CDR Microservice endpoint
```
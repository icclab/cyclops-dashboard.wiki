## Configuration variables documentation 

### Common variables

**Representation variables**

*timeSlices* variable defines in how many slices will the Detail graph will spread the data.
*billType* must be kept as Local. This field has got development purposes and will be used in future releases. 
```
timeSlices=24                            # Number of represented slices in the detail graph.
billType=Local                           # Bill request details. Default: Local
```

**Cyclops variables**

Cyclops Endpoints
``` 
billingUrl=http://IP:4569/command        # Billing Microservice endpoint
udrDataUrl=http://IP:4567/data           # UDR Microservice endpoint
cdrDataUrl=http://IP:4568/data           # CDR Microservice endpoint
```

###Use case specific variables

**OpenStack variables**

This variables are **only needed in order to use Keystone Authentication service use case** in `support_keystone_authentication` branch. In this case *keystoneAccount* needs to be either part of the services tenant or an admin account which is present in all the tenants. However, we recommend the first option as it is easier to create a new account into the *services* tenant than adding the admin user to all the tenants.
```
keystoneUrl=http://IP:5000/v2.0          # Keystone User endpoint.
keystoneAdminUrl=http://IP:35357/v2.0    # Keystone Admin endpoint.
keystoneAccount=account                  # Admin/Services account.
keystonePassword=password                # Admin/Services password
keystoneTenant=services                  # Admin/Services tenant.
```
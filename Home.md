# Cyclops Dashboard Wiki

Setting correctly the configuration variables is necessary in order to make Cyclops work properly. Before accessing Dashboard, make sure you've set the variables in the configuration file correctly. Mind that at the moment Cyclops Dashboard has got two variants. 

The `master` branch doesn't contain any authentication / authorisation service. This dashboard supports any kind of collectors and bills / displays the usage and charge depending on the account name used to log in. 

In the other side, `support_keystone_authentication` is a concrete implementation of an OpenStack use case in which the user will be billed depending on the usage from a tenant. As a difference from the `master`, this implementation only supports OpenStack Collectors.

If there is any doubt about the meaning of the variables you can find all the documentation in the [configuration variables guide](https://github.com/icclab/cyclops-dashboard/wiki/Configuration-Documentation-v0.2.1).
A backup restoration is a manual process and depends on the appliance type. A backup can be either restored on top of an existing SA appliance or can be used to configure a newly deployed appliance.
NOTE: The version of the target SA system and the SA the backup was taken on should match.

## ## ## Preparation steps
To restore a component in most cases certain services should be stopped.
The following commands can be used to stop all required services. 
````
stop nwappliance
stop jettysrv
stop rsaMalwareDevice
stop nwipdbextractor
stop rsasoc_re
stop nwconcentrator
stop nwdecoder
stop nwlogdecoder
stop nwlogcollector
/etc/init.d/collectd stop
/etc/init.d/puppet stop
/etc/init.d/puppetmaster stop
/etc/init.d/rsa-im stop
/etc/init.d/rabbitmq-server stop
/etc/init.d/mcollective stop
/etc/init.d/rsa-sms stop
/etc/init.d/fneserver stop
/etc/init.d/postgresql stop 
````

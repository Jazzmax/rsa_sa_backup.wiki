A backup restoration is a manual process and depends on the appliance type. A backup can be either restored on top of an existing SA appliance or can be used to configure a newly deployed appliance.
NOTE: The version of the target SA system and the SA the backup was taken on should match.

# Preparation steps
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
Give the variable HOSTNAME the hostname of the machine the backup was taken.
For example, if the backup file is LOGDECODER111-2016-02-14-02-55.tar then run:
HOSTNAME=LOGDECODER111
This variable will be used further.

# CORE device backup restore

### Puppet
**Reset puppet agent**
````
PUPPET1=/var/lib/puppet
PUPPET2=/etc/puppet

find $PUPPET1 ! -path "$PUPPET1/lib" -name "*" -type f -delete
rm -fR $PUPPET1/bucket/* $PUPPET1/reports/* $PUPPET2/*
````

**Restore puppet service configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-puppet-etc.*.tar.gz
````

### Operating system
**Restore the operating system files**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-etc.*.tar.gz
````
**NOTE:** a) Use /etc/fstab.$HOSTNAME to restore the partition configuration if needed

### Core services
**Reset the Core services configuration**
````
COREAPP=/etc/netwitness/ng
find $COREAPP ! -path "$COREAPP/Geo*.dat" ! -path "${COREAPP}/envision" -name "*" -type f –delete
````
**Restore the Core services configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-etc-netwitness.*.tar.gz
````
**Reboot the appliance.**

# SA server backup restore

### Puppet
**Reset puppet master**
````
PUPPET1=/var/lib/puppet
PUPPET2=/etc/puppet

find $PUPPET1 ! -path "$PUPPET1/lib" -name "*" -type f -delete
rm -fR $PUPPET1/bucket/* $PUPPET1/reports/* $PUPPET2/*
````
**Restore puppet service configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-puppet-etc.*.tar.gz
````

### Rabbitmq
**Restore Rabbitmq database**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-rabbitmq.*.tar.gz
````

### Operating system
**Restore the operating system files**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-etc.*.tar.gz
````
**NOTE:** a) Use /etc/fstab.$HOSTNAME to restore the partition configuration if needed

### SA server and Jetty
**Restore the Security Analytics server and Jetty configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-netwitness-uax.*.tar.gz
````

### System Monitoring Service (SMS)
**Restore the SMS**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-opt-rsa-sms.*.tar.gz
````

### Incident Management 
**Restore IM**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-opt-rsa-im.*.tar.gz
````

### MongoDB
To restore MongoDB please extract the mongo dump directory:
````
tar -xf $HOSTNAME-mongodb-dump.*.tar.gz
````
To restore the full DB dump the existing DB should be dropped. To run mongorestore the service tokumx should be running:
````
mongorestore -v --drop $HOSTNAME-mongodb-dump*
#find . -name "$HOSTNAME-mongodb-dump*" -type d -exec mongorestore -v --drop {} \;
````

### Reporting Engine
**Reset the reporting engine**
````
REPORTING=/home/rsasoc/rsa/soc/reporting-engine
rm -fR $REPORTING/*
````
**Restore the reporting engine**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-home-rsasoc-rsa-soc-reporting-engine.*.tar.gz
````

### Core services 
**Reset the Core services configuration**
````
COREAPP=/etc/netwitness/ng
find $COREAPP ! -path "$COREAPP/Geo*.dat" ! -path "${COREAPP}/envision" -name "*" -type f –delete
````
**Restore the Core services configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-etc-netwitness.*.tar.gz
````

**Reboot the appliance**

# ESA backup restore
### Puppet
**Reset puppet**
````
PUPPET1=/var/lib/puppet
PUPPET2=/etc/puppet

find $PUPPET1 ! -path "$PUPPET1/lib" -name "*" -type f -delete
rm -fR $PUPPET1/bucket/* $PUPPET1/reports/* $PUPPET2/*
````
**Restore puppet service configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-puppet-etc.*.tar.gz
````

### Operating system
**Restore the operating system files**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-etc.*.tar.gz
````
*NOTE:** a) Use /etc/fstab.$HOSTNAME to restore the partition configuration if needed

### ESA service
**Restore the ESA service configuration**
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-opt-rsa-esa.*.tar.gz
````
### MongoDB
**ESA only:** To be able to restore the entire db dump you will need to temporarily disable the authentication in /etc/tokumx.conf by running:
````
sed -i "s/\(auth *= *\).*/\1false/" /etc/tokumx.confservice tokumx restart
````
To restore MongoDB please extract the mongo dump directory:
````
tar -xf $HOSTNAME-mongodb-dump.*.tar.gz
````

To restore the full DB dump the existing DB should be dropped. To run mongorestore the service tokumx should be running:
````
mongorestore -v --drop $HOSTNAME-mongodb-dump*
#find . -name "$HOSTNAME-mongodb-dump*" -type d -exec mongorestore -v --drop {} \;
````
**ESA only:** After the restore has been done you need to enable the authentication back:
sed -i "s/\(auth *= *\).*/\1true/" /etc/tokumx.confservice tokumx restart

**Reboot the appliance.**


# Additional backups
There may be additional backup files which are not covered by the current backup configuration. The following commands can be used to restored these backups. 
### Malware
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-netwitness-rsamalware.*.tar.gz
````

### POSTGRESQL
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-lib-pgsql.*.tar.gz
````

### Log collector database
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-netwitness-logcollector.*.tar.gz 
````

### Warehouse connector database
````
tar -C / --atime-preserve --recursion -xvphzf $HOSTNAME-var-netwitness-warehouseconnector.*.tar.gz 
````
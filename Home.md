Welcome to the SA_BACKUP wiki!

## Backup and Restoration Requirements
Security Analytics uses settings and configuration information that is stored in databases and files. This section describes the data needs to be backed up to be able to restore service if the organisation experiences a failure or outage, and also identifies the data and components used by the RSA Security Analytics that need to be backed up separately. 
Note: This document does not describe how to back up and recover the packets/logs and meta data. 

### Settings and Configuration
The following table identifies the settings and configuration information of the SA that need to be backed up.

| Type of data                                    	| Where stored                                                                                                                              	| Description                                                                                                                                                                                                                                                                                                                           	|
|-------------------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| Topology configuration information              	| Mongo DB on the SA sever                                                                                                                  	| SA Host, Services, and Groups information.                                                                                                                                                                                                                                                                                            	|
| User accounts information                       	| Standalone H2 Platform DB file on the SA server (/var/lib/netwitness/uax/db/platform.h2.db)                                               	| Central repository of Users, Users groups, and Roles.                                                                                                                                                                                                                                                                                 	|
| SA server configuration information             	| Standalone H2 platform DB file.  Mongo DB on the SA server. Configuration files (under /var/lib/netwitness/uax/)                          	| SA server system settings and configuration data: Live, security configuration and permissions, password policy, role mapping, pam authentication, logging, ldap binding, global audit, global notification configuration, web server certificates, scheduler, enrichment sources, index configuration, table map configuration, etc. 	|
| Puppet infrastructure configuration information 	| Configuration files (/etc/puppet/) and Mongo DB on the SA server                                                                          	| Puppet master configuration and modules, ssl files. Puppet agent configuration data.                                                                                                                                                                                                                                                  	|
| Core SA services configuration information      	| Configuration files on the core appliance (/etc/netwitness/ng/*)                                                                          	| Core services (log collector, decoder, concentrator, broker, warehouse connector, archiver) configuration information, lockbox                                                                                                                                                                                                        	|
| Licenses information                            	| Mongo DB on the SA server                                                                                                                 	| SA service licenses and licenses stats.                                                                                                                                                                                                                                                                                               	|
| Event Stream Analysis                           	| Mongo DB on the SA server (ESA rules).  Mongo DB on the ESA server (Alarms).  Configuration files under /opt/rsa/esa/ on the ESA server.  	| ESA settings and configuration information, rules and alerts.                                                                                                                                                                                                                                                                         	|
| Intelligence information                        	| Mongo DB on the SA server,                                                                                                                	| Feeds, enrichment sources configuration                                                                                                                                                                                                                                                                                               	|
| System monitoring configuration                 	| Mongo DB on the SA server, Configuration files under /opt/rsa/sms/ on the SA server                                                       	| Health and wellness stats, policies, and settings. Event source monitoring database, policies and settings.                                                                                                                                                                                                                           	|
| Reporting engine configuration information      	| Reporting engine directory on the SA server                                                                                               	| Rules, reports definitions, charts                                                                                                                                                                                                                                                                                                    	|
| Operating system configuration                  	| Files under /etc/                                                                                                                         	| Network, NICs, hosts, NTP, Kerberos, partition, NS configuration.                                                                                                                                                                                                                                                                     	|
| SA runtime information                          	| RabbitMQ server on the SA server                                                                                                          	| System stats.                                                                                                                                                                                                                                                                                                                         	|


The following table describes the minimal backup configurations of components for every appliance type.

| Appliance | Component | Required to backup |
|----------------------------------------------------------------------|-------------------------------------------------|--------------------|
| SA Server | Puppet master/agent | Required |
|  | OS configuration files | Required |
|  | RabbitMQ server | Required |
|  | MongoDB database | Required |
|  | SA server (Jetty) | Required |
|  | Reporting Engine | Required |
|  | PostgreSQL database | Not in use |
|  | Incident Management server configuration | Optional |
|  | Core Service configuration information (Broker) | Required |
|  | System Management Server | Required |
|  | Malware Analysis | Optional |
|  | Customised and extra files | Optional |
| Core SA services | Puppet agent | Required |
| (Log Hybrid, Log Decoder, Concentrator, Broker, Warehouse Connector) | OS configuration files | Required |
|  | Warehouse Connector database | Not required |
|  | RabbitMQ server | Not required |
|  | Log Collector database | Not required |
|  | Core Appliance Services | Required |
| Event Stream Analysis | Puppet agent | Required |
|  | OS configuration files | Required |
|  | RabbitMQ server | Not required |
|  | MongoDB database | Not required |
|  | PostgreSQL database | Not in use |
|  | Event Stream Analysis configuration | Required |
|  | Core Appliance Services | Not required |
| Remote Virtual Log Collector | Puppet agent | Required |
|  | OS configuration files | Required |
|  | RabbitMQ server | Not required |
|  | Log Collector database | Not required |
|  | Core Appliance Services | Required |
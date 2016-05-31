Argus is highly scalable time-series monitoring and alerting system. It allows storing of metric data as time-series and event data in the form of annotations. It has an extensible query language along with a huge set of transforms that can be applied to raw metric data. Currently, it allows for evaluated alerts that can be configured with triggers and notifications. 

# Setting up Argus

Argus is built on top of OpenTSDB, RDMBS, Kafka, and an LDAP server. Argus authenticates each call for a user against the LDAP server and an optional Redis cache. 

Installation instructions can be found at the following links:

* [Kafka](http://kafka.apache.org/documentation.html#quickstart) messaging system      
* LDAP server authenticates users
* [OpenTSDB](http://opentsdb.net/docs/build/html/installation.html#id1) stores metric time-series data and annotations
* [PostgresSQL](https://wiki.postgresql.org/wiki/Detailed_installation_guides) stores dashboards and alerts     

> **NOTE**: You can use any RDBMS of your choice. 

* [Redis](http://redis.io/topics/quickstart) cache


You also need a web servlet container to run the war file that gets built as part of the build process. We use Tomcat. Instructions on getting tomcat up and running can be found [here](https://tomcat.apache.org/tomcat-7.0-doc/appdev/installation.html).

Once you have all these components up and running, it’s time to download, build, configure, and deploy Argus in a local environment.

## Download Source and Build

1. Download Argus from Github.      
[[images/git_clone.png]]     
2. cd into the Argus directory and list all the files.     
[[images/all_dirs.png]]     
 * **ArgusCore** - The Arguscore is the directory that contains all business services.
 * **ArgusClient** - We talk about ArgusClient in detail at a later point. 
 * **ArgusWebServices** - Contains RESTFul services that wrap the core services and expose them to users as web service endpoints. 
 * **ArgusWeb** - Argus stock UI embraces a complete service-oriented architecture. The UI contains static JS, CSS, and HTML5 that eventually call into the web service endpoints.
 * **argus-build.properties** - Properties that are used for configuring the build of Argus and specifying the runtime configuration for integration tests. The only required properties start with `‘build.*”`. Optionally, you can set any other Argus runtime configuration to wire up Argus to systems required to run the integration tests. Here is an example configuration file.      
```java
/* 
The persistence unit definition. Here we’re using in memory derby. 
Whatever persistence unit you add here gets packaged with the artifact.  
You want to change it depending on whether you’re testing or running in production.
*/
build.property.persistence.unit=<provider>org.eclipse.persistence.jpa.PersistenceProvider</provider>\n    <exclude-unlisted-classes>false</exclude-unlisted-classes>\n    <properties>\n      <property name="javax.persistence.schema-generation.database.action" value="drop-and-create-tables"/>\n      <property name="javax.persistence.jdbc.driver" value="org.apache.derby.jdbc.EmbeddedDriver"/>\n      <property name="javax.persistence.jdbc.url" value="jdbc:derby:memory:argus;create=true"/>\n      <property name="javax.persistence.jdbc.user" value="root"/>\n      <property name="javax.persistence.jdbc.password" value="root"/>\n      <property name="eclipselink.ddl-generation" value="drop-and-create-tables"/>\n      <property name="eclipselink.logging.level" value="SEVERE"/>\n      <property name="eclipselink.logging.parameters" value="true"/>\n      <property name="eclipselink.target-database" value="DERBY"/>\n      <property name="eclipselink.canonicalmodel.subpackage" value="unit"/>\n    </properties>

/*
Indicate in the web.xml whether secure cookies should be used.
*/
build.property.secure.cookies=true

/*
The following properties are regular Argus configuration, but are used to configure the integration tests. None of these configurations get packaged with the artifact. These are described in detail in [service-level](#service-level-properties) properties.
*/
system.property.log.level=ERROR
system.property.mail.enabled=false
service.property.mq.connection.count=2
service.property.mq.endpoint=vm\://localhost?broker.persistent\=false
service.property.auth.ldap.authtype=simple
service.property.auth.ldap.endpoint=ldaps://ldaps.yourcompany.com:636
service.property.auth.ldap.searchbase=OU=users,DC=yourcompany,DC=com:OU\=robots,DC\=yourcompany,DC\=com
service.property.auth.ldap.searchdn=CN=ldap_search_user,OU=users,DC=yourcompany,DC=com
service.property.auth.ldap.searchpwd=ldap_search_user_password
service.property.auth.ldap.usernamefield=sAMAccountName
service.property.tsdb.connection.count=2
service.property.tsdb.endpoint.read=http://tsdbreadendpoint:4466
service.property.tsdb.endpoint.timeout=10000
service.property.tsdb.endpoint.write=http://tsdbwriteendpoint:4477
```
[3](). Return back to the parent Argus directory.     
4. Once you have correctly set the properties, run maven install and package within the Argus directory. `Note: Make sure that you have maven installed on your system before you run this command.` At the end of this command, you see something like this.     
[[images/mvn_install_success.png]]     	
5. If everything went well, the build process created a target directory under each of the above mentioned projects (except for ArgusWeb). You need the following deployables:     
```
ArgusWebServices/target/argus-webservices-version-SNAPSHOT.war
ArgusClient/target/argus-client-version-SNAPSHOT-jar-with-dependencies.jar
```     
[6](). Before you can deploy the web application archive (.war) file that got generated, let’s see how we can configure Argus to use the different services (OpenTSDB, Kafka, Redis etc.) mentioned at the beginning of the [quick start guide](Getting Started).


## Configuring Argus

Argus is built using many different services. Some services have more than one implementation. We have made the configuration dynamic, in the sense that switching over from one implementation of a service to another does not require rebuilding the source.

1. On system startup, Argus loads configuration properties from files specified by the following two properties (passed as VM arguments). None of them are required. If both of them are skipped, then the default configuration is used:    
    `argus.config.private.location`     
    `argus.config.public.location`     
2. Properties from public location override the properties from private location.    
3. Argus properties are broken down into two parts:
  * Root-level Properties - Properties that specify the concrete implementations that Argus services are configured with a file containing the respective service-level properties. They also specify certain properties that are common to all services. 
  * Service-level Properties - Service specific properties that can be clubbed into a single file. Those files can then be referenced in the root properties or one file for each service. We use the later approach for clarity purposes. 

##### Root-level properties 
| Name | Description | Default Value |
| --- | ------------------------------ | --- |
| *system.property.build* | System build number. | XXXX-XX |
| *system.property.version* | System version. | X.X |
| *system.property.log.level* | Logging level for emitting logs in the system. Options available are: TRACE, DEBUG, INFO, WARN, ERROR | INFO |
| *system.property.admin.email* | This is admin email. All admin related emails will be sent to this address. | someone@mycompany.com |
| *system.property.mail.enabled* | This determines whether mails should be sent out from the system or not. May want to turn this off for test/development purposes. | false |
| *system.property.goc.enabled* | Some description | false |
| *system.property.client.threads* |  | 2 |
| *system.property.client.connect.timeout* |  | 10000 |
| *service.binding.cache* | The concrete implementation to bind to the cache service. Option available are: NoOperationCacheService, RedisCacheService | `com.salesforce.dva.argus.service.cache.NoOperationCacheService` |
| *service.config.cache* |  | cache.properties |
| *service.binding.mq* | The concrete implementation to bind to the internal messaging service. | `com.salesforce.dva.argus.service.mq.kafka.KafkaMessageService` |
| *service.config.mq* |  | mq.properties |
| *service.binding.alert* | The concrete implementation to bind to the alert service. | `com.salesforce.dva.argus.service.alert.DefaultAlertService` |
| *service.config.alert* |  | argus.properties |
| *service.binding.scheduling* | The concrete implementation to bind to the scheduling service. | `com.salesforce.dva.argus.service.schedule.DefaultSchedulingService` |
| *service.config.scheduling* | | argus.properties
| *service.binding.mail* | The concrete implementation to bind to the mail service. | `com.salesforce.dva.argus.service.mail.DefaultMailService`
| *service.config.mail* | | argus.properties
| *service.binding.auth* | The concrete implementation to bind to the authentication service. Options available are: LDAPAuthService, NoAuthService | `com.salesforce.dva.argus.service.auth.LDAPAuthService`
| *service.config.auth* | | argus.properties
| *service.binding.schema* | The concrete implementation to bind to the schema service. Options available are: HbaseSchemaService, AsyncHbaseSchemaService | `com.salesforce.dva.argus.service.schema.HbaseSchemaService`
| *service.config.schema | | argus.properties |
| *service.binding.tsdb* | The concrete implementation to bind to the TSDB service. Options available are: DefaultTSDBService, CachedTSDBService | `com.salesforce.dva.argus.service.tsdb.DefaultTSDBService`
| *service.config.tsdb* | | argus.properties

##### Service-level Properties 






## Deploy the Web Services


Now, you can deploy the argus-webservices-<version>-SNAPSHOT.war which is generated by the above build process into your Tomcat web apps directory (or any other server’s respective apps directory).    

1. Start Tomcat (or your favorite web server) and navigate to the following url:     
`http://localhost:port_web_server_listens_on/name_of_your_war/help`     
2. You should see the following page.     
[[images/argusws_help.png]]
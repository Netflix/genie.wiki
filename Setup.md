### Prerequisites

Genie has the following prerequisites:
* A servlet container such as [Apache Tomcat](http://tomcat.apache.org/) for deployment. 
    * Genie has only been tested with Tomcat 6.x in production at Netflix, so your mileage may vary with other versions.
* Binary distributions of the clients like hadoop/hive/pig/presto etc., including the command-line scripts that launch these jobs respectively. 
    * If you are using [EMR](http://aws.amazon.com/elasticmapreduce/) to launch your clusters in the cloud, you may use the [EMR Hadoop clients](http://elasticmapreduce.s3.amazonaws.com/libs/clients/2.3.6.tar.gz) directly.

### Check out the source

You should first clone the source as follows: 

    $ git clone git@github.com:Netflix/genie.git
    $ cd genie/

If you are having trouble cloning from GitHub, check out [GitHub Help](https://help.github.com/articles/which-remote-url-should-i-use).

### Review Properties

Please review [Genie Properties](https://github.com/Netflix/genie/wiki/Customization-and-Options#genie-properties) before proceeding any further.

**You will need to look closely at the [Required](https://github.com/Netflix/genie/wiki/Customization-and-Options#required) section to get started.**

### Build

Genie uses Gradle for builds.


    $ ./gradlew clean build


The following directory contains built artifacts and different reports/test results.

    $ genie-<subproject>/build

### Deploy

The genie-web/build/libs directory will contain a WAR file that can be deployed inside the container of your choice, e.g. Tomcat.

You may also run the following commands, which will copy the genie WAR file into your Tomcat's webapps/ROOT.war.

    $ export CATALINA_HOME=YOUR_TOMCAT_HOME
    $ ./local_deploy.sh

### Run Tomcat

Set CATALINA_OPTS for to tell [Archaius](https://github.com/Netflix/archaius) what properties to use:

    $ export CATALINA_OPTS="-Darchaius.deployment.applicationId=genie -Darchaius.deployment.environment=dev"

If you are running in the cloud (AWS), you should also set -Dnetflix.datacenter=cloud.

Start up Tomcat as follows:

    $ $CATALINA_HOME/bin/startup.sh


Note that the CATALINA_OPTS environment variable must be set, and available to the Tomcat startup script.

Also note that by default, it is assumed that Tomcat is running on port 7001. Please refer to [Genie Property Customization](https://github.com/Netflix/genie/wiki/Customization-and-Options#genie-properties) to see how this can be configured.

By default, Genie uses a Derby database to maintain state via OpenJPA. You can configure it to talk to any database that OpenJPA supports - please see [Database Options](https://github.com/Netflix/genie/wiki/Customization-and-Options#database-configuration)
on how to set up another database back-end, such as MySQL.

### Verify Genie Installation

* Genie web console: http://localhost:7001
    * You can view running jobs and registered clusters from the web console.
* Genie/Karyon admin console: http://localhost:8077
    * You can view the various properties, jars, JMX metrics, etc from the admin console.
 
### Using Java Clients



For more details on how to use the clients, refer to the clients section of [Execution Service](https://github.com/Netflix/genie/wiki/Execution-service#clients) and [Configuration Service](https://github.com/Netflix/genie/wiki/Configuration-Service#clients).

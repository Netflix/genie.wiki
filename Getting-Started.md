### Prerequisites

Genie has the following prerequisites:
* A servlet container such as [Apache Tomcat](http://tomcat.apache.org/) for deployment. 
 * Genie has only been tested with Tomcat 6.x in production at Netflix, so your mileage may vary with other versions.
* Binary distributions of Hadoop, Hive, and Pig clients, including the command-line scripts that launch Hadoop, Hive, and Pig respectively. 
 * If you are using [EMR](http://aws.amazon.com/elasticmapreduce/) to launch your clusters in the cloud, you may use the [EMR Hadoop clients](http://elasticmapreduce.s3.amazonaws.com/libs/clients/2.3.6.tar.gz) directly.
 * Since Genie can talk to multiple Hadoop clusters, you should remove the *-site.xml's from the default locations, just so that there are no conflicts.

### Check out the source

You should first clone the source as follows: 

```
$ git clone git@github.com:Netflix/genie.git
$ cd genie/
```

If you are having trouble cloning from GitHub, check out [GitHub Help](https://help.github.com/articles/which-remote-url-should-i-use).

### Review Properties

Please review [Genie Properties](https://github.com/Netflix/genie/wiki/Customization-%26-Advanced-Options#genie-properties) before proceeding any further.

To get started, you will need to look closely at the [Required](https://github.com/Netflix/genie/wiki/Customization-%26-Advanced-Options#required) section.

### Build

Genie uses Gradle for builds.

```
$ ./gradlew clean build
```

The following directory contains built artifacts and different reports/test results.

```
$ genie-<subproject>/build
```

### Deploy

The genie-web/build/libs directory will contain a WAR file that can be deployed inside the container of your choice, e.g. Tomcat.

You may also run the following commands, which will copy the genie WAR file into your Tomcat's webapps/ROOT.war.
```
$ export CATALINA_HOME=YOUR_TOMCAT_HOME
$ ./local_deploy.sh
```

### Run Tomcat

Set CATALINA_OPTS for to tell [Archaius](https://github.com/Netflix/archaius) what properties to use:
```
$ export CATALINA_OPTS="-Darchaius.deployment.applicationId=genie -Darchaius.deployment.environment=dev"
```

If you are also using [Eureka](https://github.com/Netflix/eureka) (which you only need if you have multiple Genie instances to register, and load-balance across), you should also set Eureka properties as follows:
```
export CATALINA_OPTS=$CATALINA_OPTS" -Deureka.environment=dev -Deureka.datacenter=ndc"
```
If you are running in the cloud (AWS), you may set -Deureka.datacenter=cloud.

Start up Tomcat as follows:
```
$ $CATALINA_HOME/bin/startup.sh
```

The CATALINA_OPTS environment variable must be set, and available to the Tomcat startup script prior to startup.

Note that by default, it is assumed that Tomcat is running on port 7001. Please refer to [Genie Property Customization](https://github.com/Netflix/genie/wiki/Customization-%26-Advanced-Options#genie-properties) to see how this can be configured.

By default, Genie uses a Derby database to maintain state via OpenJPA. You can configure it to talk to any database that OpenJPA supports - please see [Database Options](https://github.com/Netflix/genie/wiki/Customization-%26-Advanced-Options#database-configuration) on how to set up another database back-end, such as MySQL.

### Genie Consoles

* Genie web console: http://localhost:7001
    * You can view running jobs and registered clusters from the web console.
* Genie/Karyon admin console: http://localhost:8077
    * You can view the various properties, jars, JMX metrics, etc from the admin console.

### Register Hadoop Cluster

To be able to actually run any jobs, you will have to launch and register a cluster with the [[Configuration Service]]. Please be sure to read [[How Genie Works]].

However, before trying to get Genie working with a real Hadoop cluster, it is highly recommended that you use Hadoop in local mode.

You can tweak the [populateSampleConfigs.py](https://github.com/Netflix/genie/blob/master/genie-web/src/test/python/utils/populateSampleConfigs.py) script by replacing the values of xml config files to point to your local ones, since "file://" paths are [allowed](https://github.com/Netflix/genie/wiki/FAQ#does-genie-work-in-the-data-center) (as long as the Genie server has access to those files).

You can run the script as follows:
```
$ export SERVICE_BASE_URL=http://localhost:7001
$ python populateSampleConfigs.py
```

Now you have a cluster registered, which you can use to run jobs or the end-to-end tests.

### Run Unit & End-to-end Tests

Many core classes have JUnit-based unit-tests, and the REST-ful endpoints have PyUnit-based integration tests.

The JUnit tests are inside *src/test/java* for the various sub-projects in the OSS repo. You can run them individually via Eclipse, but you should also run all of them together before deployment via Gradle as follows:
```
$ ./gradlew test
```

The PyUnit-based end-to-end tests are inside [genie-web/src/test/python/](https://github.com/Netflix/genie/tree/master/genie-web/src/test/python). They are organized as follows:
* [config](https://github.com/Netflix/genie/tree/master/genie-web/src/test/python/config/): tests for hive/pig/cluster configuration service
* [jobs](https://github.com/Netflix/genie/tree/master/genie-web/src/test/python/jobs/): tests for the API exposed by the job execution service
* [utils](https://github.com/Netflix/genie/tree/master/genie-web/src/test/python/utils/): common utility classes shared by all tests, and some utilities that help in "red-black" pushes.

You should set the *SERVICE_BASE_URL* environment variable to point to your local Tomcat installation as follows:
```
export SERVICE_BASE_URL=http://localhost:7001
```

You may also set the *EUREKA_URL*, if you are using Eureka (see [Eureka Configuration](https://github.com/Netflix/genie/wiki/Customization-%26-Advanced-Options#eureka-integration-for-genie-server) on how to customize it).

You can now run each of them independently, e.g.
```
$ cd genie-web/src/test/python/config; python clusterConfigTest.py 
```

The tests in the _jobs_ directory are configured to pick up hive.q, pig.q and hadoop-examples.jar (not provided) from the GENIE_TEST_PREFIX. You can set the GENIE_TEST_PREFIX as follows:
```
export GENIE_TEST_PREFIX=s3://MY_TEST_BUCKET/MY_TEST_PREFIX
```
Or if you are just using your local file system:
```
export GENIE_TEST_PREFIX=file:///PATH/TO/MY_TEST_PREFIX
```

All tests in the jobs directory assume that cluster configurations have been registered with the Configuration Service (see above).

### Using Java Clients

You can find binaries and dependency information for Maven, Ivy, Gradle, and others at [http://search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Ccom.netflix.genie).

Example for Maven:

```xml
<dependency>
    <groupId>com.netflix.genie</groupId>
    <artifactId>genie-client</artifactId>
    <version>0.20</version>
</dependency>
```
and for Ivy:

```xml
<dependency org="com.netflix.genie" name="genie-client" rev="0.20" />
```

For more details on how to use the clients, refer to the clients section of [Execution Service](https://github.com/Netflix/genie/wiki/Execution-service#clients) and [Configuration Service](https://github.com/Netflix/genie/wiki/Configuration-Service#clients).
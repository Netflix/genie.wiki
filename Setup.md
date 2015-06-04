These instructions walk through setting up Genie from scratch. If you just want to quickly evaluate Genie
it's recommended you check out the [Genie Docker image](https://github.com/Netflix-Skunkworks/zerotodocker/wiki/Genie).
Also seeing the Dockerfile for the release will help understand the instructions contained in here further.

## Assumptions

* These instructions are for the current Genie release 2.2.x.
* Installation is happening on a Linux based system.

## Prerequisites

The following items should be installed and configured in order to successfully set up Genie.

### Required

* Java 7+
    * [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
        * Oracle JDK is used at Netflix
    * [OpenJDK](http://openjdk.java.net/install/)
* A servlet container such as [Apache Tomcat](http://tomcat.apache.org/) for deployment.
    * Servlet container needs to support Servlet spec 3.0+ due to use of some servlet 3 features
    * Genie has only been tested with Tomcat 7.x in production at Netflix, so your mileage may vary with other versions.
    * Tomcat 7.x has been used for the Genie docker image.

### Required if Running any Hadoop Jobs

* Binary distribution of Hadoop client
    * [Hadoop](http://hadoop.apache.org/)

### Optional

* A relational database such as [MySQL](http://www.mysql.com/) or [PostgreSQL](http://www.postgresql.org/)
    * You don't need a standalone database. If you launch Genie with all default settings it will launch using an
    in memory database. Obviously this data won't persist beyond the JVM process shutting down but it is good for
    development.
    * Genie ships with MySQL 5.6 JDBC connector jars and Spring configurations in the WAR but you can put in your own
    if you want to use another database.
* Binary distributions of the clients like Hive/Pig/Presto etc., including the command-line scripts that launch
these jobs respectively.
    * You can download these packages from the project pages themselves
        * [Hive](http://hive.apache.org/)
        * [Pig](http://pig.apache.org/)
        * [Presto](https://prestodb.io/)

## Get the Genie WAR

### Download the Binary (Recommended)

The Genie releases have been uploaded to JCenter. You can download the Genie WAR
[here](https://bintray.com/netflixoss/maven/genie/_latestVersion).

Click on ```Files``` and navigate to ```genie-web/{version}``` and download the ```genie-web-{version}.war``` file.

### Build From Source

#### Clone the Release Tag

You should first clone the source as follows

```
git clone --branch {version} git@github.com:Netflix/genie.git
```

If you are having trouble cloning from GitHub, check out
[GitHub Help](https://help.github.com/articles/which-remote-url-should-i-use).

#### Build

Genie uses Gradle for builds.

Verify that your system is setup right. It should look something like this when you run. Make sure the JVM is > 1.7.x

    $ cd genie
    $ ./gradlew --version
    
    ------------------------------------------------------------
    Gradle 2.2.1
    ------------------------------------------------------------
    
    Build time:   2014-11-24 09:45:35 UTC
    Build number: none
    Revision:     6fcb59c06f43a4e6b1bcb401f7686a8601a1fb4a
    
    Groovy:       2.3.6
    Ant:          Apache Ant(TM) version 1.9.3 compiled on December 23 2013
    JVM:          1.8.0_45 (Oracle Corporation 25.45-b02)
    OS:           Mac OS X 10.10.3 x86_64

Build Genie

    $ ./gradlew clean build

A successful build should have something like this at the end

    BUILD SUCCESSFUL

    Total time: 1 mins 28.964 secs

The war will be in ```genie-web/build/libs/```.

## Deploy and Configure

### Prerequisites

Assumes you've set ```CATALINA_HOME``` to be the root of your Tomcat deployment. If not

```
export CATALINA_HOME=/your/path/to/tomcat
```

Also if Tomcat already has a ROOT app in ```$CATALINA_HOME/webapps``` you should move it or delete it.

### Unzip the WAR

    mkdir $CATALINA_HOME/webapps/ROOT &&\
    cd $CATALINA_HOME/webapps/ROOT &&\
    jar xf <where you downloaded or build the war>/genie-web-{version}.war

### Make genie-jobs and download listing formatting

    mkdir $CATALINA_HOME/webapps/genie-jobs &&\
    wget -q -P $CATALINA_HOME/conf 'https://raw.githubusercontent.com/Netflix/genie/{version}/root/apps/tomcat/conf/listings.xsl'

### Enable Listings in Tomcat

Enabling listings in Tomcat will allow users to view job results via their browser.

Edit ```$CATALINA_HOME/conf/web.xml``` to enable listings by changing the default servlet

    <init-param>
        <param-name>listings</param-name>
        <param-value>false</param-value>
    </init-param>

to

    <init-param>
        <param-name>listings</param-name>
        <param-value>true</param-value>
    </init-param>

Also add path to the listings.xsl file you downloaded above (replace $CATALINA_HOME with full path on your system)

    <init-param>
        <param-name>globalXsltFile</param-name>
        <param-value>$CATALINA_HOME/conf/listings.xsl</param-value>
    </init-param>

Default servlet should look something like this when you're done

    <servlet>
        <servlet-name>default</servlet-name>
        <servlet-class>org.apache.catalina.servlets.DefaultServlet</servlet-class>
        <init-param>
            <param-name>debug</param-name>
            <param-value>0</param-value>
        </init-param>
        <init-param>
            <param-name>listings</param-name>
            <param-value>true</param-value>
        </init-param>
        <init-param>
            <param-name>globalXsltFile</param-name>
            <param-value>$CATALINA_HOME/conf/listings.xsl</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>

### Modify Database Connection Settings (Optional)

If you don't want to run against the in memory database, aren't using MySQL or your MySQL isn't running on localhost
you'll need to modify the database configuration. Genie uses [Spring](http://spring.io/) for various functionality
including the data access layer. Database connection information is stored in the ```genie-jpa.xml``` file.

You'll find the file in ```$CATALINA_HOME/webapps/ROOT/WEB-INF/classes```

Edit your configurations as needed. If you're not using MySQL you'll have to chnage the driver class. The connection
url will have to be changed if it's not localhost. Currently password is set to nothing so if you have one configured
you should set it. Note if you want to use MySQL you'll need to change the spring active profile at runtime which is
described below.

### Update Swagger Endpoint (Optional)

Genie ships with integration with [Swagger](http://swagger.io/). By default the Swagger json is at
```http://localhost:7001/genie/swagger.json```. If you want your install of Genie to support the Swagger UI, located at
```http://{genieHost}:{port}/docs/api```, you'll need to modify two things if you want to bind the Swagger docs and 
json to anything other than localhost.

On line 19 of ```$CATALINA_HOME/webapps/ROOT/WEB-INF/classes/genie-swagger.xml``` modify ```localhost:7001``` to match 
your hostname and port.

Then in ```$CATALINA_HOME/webapps/ROOT/WEB-INF/lib``` you'll find ```genie-server-{version}.jar```. Take this jar and 
copy it to somewhere like tmp and unzip it. ```jar xf genie-server-{version}.jar```. After the jar is unzipped you'll 
find the documentation webpage in ```META-INF/resources/docs/api/index.html```. Modify all occurrences of localhost and 
7001 to match your deployment. Zip the files back up into a jar. 

The whole process described above should look something like this:

    GENIE_SERVER_JAR_PATH=($CATALINA_HOME/webapps/ROOT/WEB-INF/lib/genie-server-*.jar)
    GENIE_SERVER_JAR_NAME=$(basename ${GENIE_SERVER_JAR_PATH})
    mkdir /tmp/genie-server
    mv ${GENIE_SERVER_JAR_PATH} /tmp/genie-server/
    pushd /tmp/genie-server/
    jar xf ${GENIE_SERVER_JAR_NAME}
    rm ${GENIE_SERVER_JAR_NAME}
    sed -i "s/localhost/${EC2_PUBLIC_HOSTNAME}/g" META-INF/resources/docs/api/index.html
    jar cf ${GENIE_SERVER_JAR_NAME} *
    mv ${GENIE_SERVER_JAR_NAME} ${GENIE_SERVER_JAR_PATH}
    popd
    rm -rf /tmp/genie-server
    sed -i "s/localhost/${EC2_PUBLIC_HOSTNAME}/g" $CATALINA_HOME/webapps/ROOT/WEB-INF/classes/genie-swagger.xml

Once you've made these changes when you bring up Genie you can navigate to ```http://{genieHost}:{port}/docs/api``` to
begin using the Swagger UI.

### Download Genie Scripts

Genie leverages several scripts to launch and kill client processes when jobs are submitted. You should create a
directory on your system (we'll refer to this as ```GENIE_HOME```) to store these scripts and you'll need to reference
this location in the property file configuration in the next section.

Download all the Genie scripts that are used to run jobs

    mkdir -p $GENIE_HOME &&\
    wget -q -P $GENIE_HOME 'https://raw.githubusercontent.com/Netflix/genie/{version}/root/apps/genie/bin/jobkill.sh' &&\
    chmod 755 $GENIE_HOME/jobkill.sh &&\
    wget -q -P $GENIE_HOME 'https://raw.githubusercontent.com/Netflix/genie/{version}/root/apps/genie/bin/joblauncher.sh' &&\
    chmod 755 $GENIE_HOME/joblauncher.sh &&\
    wget -q -P $GENIE_HOME 'https://raw.githubusercontent.com/Netflix/genie/{version}/root/apps/genie/bin/localCleanup.py' &&\
    chmod 755 $GENIE_HOME/localCleanup.py &&\
    wget -q -P $GENIE_HOME 'https://raw.githubusercontent.com/Netflix/genie/{version}/root/apps/genie/bin/timeout3' &&\
    chmod 755 $GENIE_HOME/timeout3

On line 228 of ```joblauncher.sh``` you may have to modify the hadoop conf location. Older Hadoop distros have
```$HADOOP_HOME/conf/``` and newer ones seem to store their conf files in ```$HADOOP_HOME/etc/hadoop/```.

### Modify Genie Properties

Genie properties will be located in ```$CATALINA_HOME/webapps/ROOT/WEB-INF/classes/genie.properties```.

Environment specific properties will be in ```$CATALINA_HOME/webapps/ROOT/WEB-INF/classes/genie-{env}.properties```. 
These properties will be loaded by [Archaius](https://github.com/Netflix/archaius) using the 
```archaius.deployment.environment``` property in ```CATALINA_OPTS```.

You should review all the properties in the file but in particular pay attention to the following and set them as need
be for your configuration.

    com.netflix.genie.server.java.home
    com.netflix.genie.server.hadoop.home
    netflix.appinfo.port
    com.netflix.genie.server.sys.home
    com.netflix.genie.server.job.dir.prefix
    com.netflix.genie.server.user.working.dir
    com.netflix.genie.server.job.manager.yarn.command.cp
    com.netflix.genie.server.job.manager.yarn.command.mkdir
    com.netflix.genie.server.job.manager.presto.command.cp
    com.netflix.genie.server.job.manager.presto.command.mkdir

For further information on customizing your Genie install see [[Customization and Options]].

## Run Tomcat

Set CATALINA_OPTS to tell [Archaius](https://github.com/Netflix/archaius) what properties to use as well as what Spring
profile to use. By default Genie will use dev for the Spring profile. ```genie-dev.properties``` will override
properties in ```genie.properties``` if ```-Darchaius.deployment.environment=dev``` is used. Below example sets
Spring profile to prod which will use the prod database connection to MySQL (unless this was modified above).

```
export CATALINA_OPTS="-Dspring.profiles.active=prod -Darchaius.deployment.applicationId=genie -Darchaius.deployment.environment=prod"
```

If you are running in the cloud (AWS), you should also set ```-Dnetflix.datacenter=cloud```.

Start up Tomcat as follows:

```
$CATALINA_HOME/bin/startup.sh
```

Note that the CATALINA_OPTS environment variable must be set, and available to the Tomcat startup script.

## Verify Genie Installation

* Genie web UI: ```http://<genie_host>:<tomcat_port>```
    * You can view running jobs and registered clusters from the web console.
    * Should look something like this:
        * ![Genie Screenshot](genie-screenshot.png)
* Genie Jobs: ```http://<genie_host>:<tomcat_port>/genie-jobs```
    * Should list the job working directories that have been run on the node. Empty initially.
* [Karyon](https://github.com/Netflix/karyon) admin console: ```http://<genie_host>:8077```
    * You can view the various properties, jars, JMX metrics, etc from the admin console.

## Use Genie

See the [[User Guide]] for more information on using Genie.

See the [Docker](https://github.com/Netflix-Skunkworks/zerotodocker/wiki/Genie) image for an end to end example.
### Check out the source

You should first fork the genie project to your own account 

```
$ git clone git@github.com:Netflix/genie.git
$ cd genie/
```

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
```
$ $CATALINA_HOME/bin/startup.sh
```

Note that by default, it is assumed that Tomcat is running on port 7001. Please refer to [[Customization & Advanced Options]] to see how this can be configured.

### Run/Test Genie

Out of the box, you can browse to two URL's:

* Genie web console: http://localhost:7001
* Genie/Karyon admin console: http://localhost:8077

You can also run the Python end-to-end tests for the configuration and execution services inside genie-web/src/test/python/config and genie-web/src/test/python/jobs respectively.

But to be able to actually run any jobs, you will have to launch and register a cluster with the [[Configuration Service]]. Please be sure to also read [[How Genie Works]].


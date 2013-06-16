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

In particular, the genie-web/build/libs directory will contain a WAR file that can be deployed inside the container of your choice, e.g. Tomcat.

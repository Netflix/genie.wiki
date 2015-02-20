The new data model consists of the following entities:

## Application

It provides all the components required to install a command executable on Genie instances at runtime. This includes
the location of the jars and binaries, additional configuration files, an environment setup file, etc. Internally we
have our Presto client binary configured as an application. A more thorough explanation is provided in the “Our Current
Deployment” section below.

    {
        id: "sqoop145",
        version: "1.4.5",
        user: "tgianos",
        name: "sqoop",
        status: "ACTIVE",
        envPropFile: "s3://aS3Bucket/sqoop/sqoop145.env",
        jars: [
            "s3://aS3Bucket/sqoop/sqoop-1.4.5.tar.gz"
        ],
        tags: [
            "type:sqoop",
            "ver:1.4.5"
        ]
    }

Blah

    {
        id: "sqoop145",
        created: "2015-02-18T23:21:13Z",
        updated: "2015-02-19T00:05:53Z",
        version: "1.4.5",
        user: "tgianos",
        name: "sqoop",
        status: "ACTIVE",
        envPropFile: "s3://aS3Bucket/sqoop/sqoop145.env",
        configs: [ ],
        jars: [
            "s3://aS3Bucket/sqoop/sqoop-1.4.5.tar.gz"
        ],
        tags: [
            "genie.id:sqoop145",
            "genie.name:sqoop",
            "type:sqoop",
            "ver:1.4.5"
        ]
    }

## Command

It encapsulates the configuration details of an executable that is invoked by Genie to submit jobs to the clusters.
This includes the path to the executable, the environment variables, configuration files, etc. Some examples are Hive,
Pig, Presto and Sqoop. If the executable is already installed on the Genie node, configuring a command is all that is
required. If the executable isn’t installed, a command can be linked to an application in order to install it at
runtime.

    {
        id: "sqoop145",
        version: "1.4.5",
        user: "tgianos",
        name: "sqoop",
        status: "ACTIVE",
        executable: "jars/bin/sqoop",
        jobType: "sqoop",
        tags: [
            "type:sqoop",
            "data:prod",
            "data:test",
        ]
    }

Blah

    {
        id: "sqoop145",
        created: "2015-02-19T00:05:52Z",
        updated: "2015-02-20T00:48:12Z",
        version: "1.4.5",
        user: "tgianos",
        name: "sqoop",
        status: "ACTIVE",
        executable: "jars/bin/sqoop",
        envPropFile: null,
        jobType: "sqoop",
        configs: [ ],
        tags: [
            "genie.id:sqoop145",
            "genie.name:sqoop",
            "type:sqoop",
            "data:prod",
            "data:test",
        ]
    }

## Cluster

It stores all the details of an execution cluster including connection information, properties, etc. Some cluster
examples are Hadoop 2, Spark, Presto, etc. Every cluster can be linked to a set of commands that it can run.

    {
        id: "bdp_h2query_20150219_185356",
        version: "2.4.0",
        user: "tgianos",
        name: "h2query",
        status: "UP",
        clusterType: "yarn",
        configs: [
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/hdfs-site.xml",
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/mapred-site.xml",
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/yarn-site.xml",
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/core-site.xml"
        ],
        tags: [
            "type:yarn",
            "ver:2.4.0",
            "sched:adhoc"
        ]
    }

Blah

    {
        id: "bdp_h2query_20150219_185356",
        created: "2015-02-20T00:47:44Z",
        updated: "2015-02-20T00:47:44Z",
        version: "2.4.0",
        user: "tgianos",
        name: "h2query",
        status: "UP",
        clusterType: "yarn",
        configs: [
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/hdfs-site.xml",
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/mapred-site.xml",
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/yarn-site.xml",
            "s3://aS3Bucket/users/bdp/h2query/20150219/185356/genie/core-site.xml"
        ],
        tags: [
            "genie.id:bdp_h2query_20150219_185356",
            "genie.name:h2query",
            "type:yarn",
            "ver:2.4.0",
            "sched:adhoc"
        ]
    }

## Job

It contains all the details of a job request and execution including any command line arguments. Based on the request
parameters, a cluster and command combination is selected for execution. Job requests can also supply necessary files
to Genie either as attachments or via the file dependencies field, if they already exist in an accessible file system.
As a job executes, its details are recorded in the job record.

    {
        version: "NA",
        user: "sqoop",
        name: "O2S3.PLTFRM.TRANSFER_AUTOMIC_JOB_STATS_TO_S3_DAILY",
        commandArgs: "command arguments for the sqoop command here",
        clusterCriterias: [
            {
                tags: [
                    "sched:adhoc",
                    "type:yarn"
                ]
            },
            {
                tags: [
                    "type:yarn"
                ]
            }
        ],
        commandCriteria: [
            "type:sqoop",
            "ver:1.4.5"
        ],
        tags: [
            "sqoop"
        ]
    }

Blah

    {
        id: "01259902-af71-11e4-bb44-0a03223debf4",
        created: "2015-02-08T09:01:05Z",
        updated: "2015-02-08T09:04:21Z",
        version: "NA",
        user: "sqoop",
        name: "O2S3.PLTFRM.TRANSFER_AUTOMIC_JOB_STATS_TO_S3_DAILY",
        commandArgs: "command arguments for the sqoop command here",
        description: null,
        group: null,
        envPropFile: null,
        clusterCriterias: [
            {
                tags: [
                    "sched:adhoc",
                    "type:yarn"
                ]
            },
            {
                tags: [
                    "type:yarn"
                ]
            }
        ],
        commandCriteria: [
            "type:sqoop",
            "ver:1.4.5"
        ],
        fileDependencies: "",
        attachments: null,
        disableLogArchival: false,
        email: null,
        tags: [
            "sqoop"
        ],
        executionClusterName: "h2query",
        executionClusterId: "bdp_h2query_20150219_185356",
        applicationName: "sqoop",
        applicationId: "sqoop145",
        commandName: "sqoop",
        commandId: "sqoop145",
        processHandle: 29266,
        status: "SUCCEEDED",
        statusMsg: "Job finished successfully",
        started: "2015-02-21T09:01:05Z",
        finished: "2015-02-21T09:04:21Z",
        clientHost: "X.X.X.X",
        hostName: "X.X.X.X",
        killURI: "http://X.X.X.X:7001/genie/v2/jobs/01259902-af71-11e4-bb44-0a03223debf4",
        outputURI: "http://X.X.X.X:7001/genie-jobs/01259902-af71-11e4-bb44-0a03223debf4",
        exitCode: 0,
        forwarded: false,
        archiveLocation: "s3://aS3Bucket/genie/logs/01259902-af71-11e4-bb44-0a03223debf4"
    }


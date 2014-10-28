## Genie User Guide

This page provides details of all the API's and Client information for Genie

### Service API Docs

The API's for the Execution Service and the Configuration Services can be found at the following link.

[Service API Docs](http://netflix.github.io/genie/docs/api/)

### Clients

#### JAVA

You can find binaries and dependency information for Maven, Ivy, Gradle, and others at [http://search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Ccom.netflix.genie).

Example for Maven:

    <dependency>
        <groupId>com.netflix.genie</groupId>
        <artifactId>genie-client</artifactId>
        <version>2.0.0</version>
    </dependency>

and for Gradle:

    'compile 'com.netflix.genie:genie-client:2.0.0'
    
The following links points to the sample java code on how to use the Clients for the API describe above:

"Execution Service Client Sample":https://github.com/Netflix/genie/blob/master/genie-client/src/main/java/com/netflix/genie/client/sample/ExecutionServiceSampleClient.java
"Application Service Client Sample":https://github.com/Netflix/genie/blob/master/genie-client/src/main/java/com/netflix/genie/client/sample/ExecutionServiceSampleClient.java
"Command Service Client Sample":https://github.com/Netflix/genie/blob/master/genie-client/src/main/java/com/netflix/genie/client/sample/ExecutionServiceSampleClient.java
"Cluster Service Client Sample":https://github.com/Netflix/genie/blob/master/genie-client/src/main/java/com/netflix/genie/client/sample/ExecutionServiceSampleClient.java

#### Python

The python client for Genie can be found at the following pypi location:

"nflx-genie-client":https://pypi.python.org/pypi/nflx-genie-client

#### Best Practices

##### Use of Standard Output

Even though you can run "select *"-type queries which generate results in the standard output, it is not encouraged if those queries are likely to generate lots of data (greater than a few MB).
This is because the standard output gets written to an ephemeral partition on an instance on the cloud, and there are no guarantees about its availability.
Even worse, you can easily fill up disk on Genie nodes by running a "select *" query that results in 100s of GB of data.

Instead, if your queries generate lots of data, you should use "insert overwrite" into an S3 location.

##### Idempotency for Jobs

The Execution Service can trigger jobs which may write to tables or S3 paths - re-running the same jobs may lead to inconsistencies. One scenario that can lead to inconsistencies is if a client makes a REST call 
and dies before receiving a response. To avoid this scenario, clients can generate a unique ID and pass it to the Execution Service along with their request. If a job is already running with this ID, 
the Execution Service will not rerun it and simply return an HTTP 409 error (for conflict).

##### User and Group Names for Job Submission

The *user* parameter is required for job submissions - jobs will be run as the specified user. The *groupName* is optional.

##### Command-line Arguments

If you have quotes in your command-line arguments, you have to escape it. An example of a valid JSON payload string with quotes in the command-line arguments is as follows:

    {
        "name": "MY_HIVE_JOB",
        "user" : "skrishnan",
        "group" : "netflix",
        "commandArgs": "-e \\"use default; show tables\\"",
        ...
    }

##### Return Values

Within a response, the object returned in JSON will either be a singleton or an array, depending on the number of objects returned. 


##### Job Destruction

Job destruction also behaves differently depending on the type of job being launched. A KILL API call on the Job sends a SIGINT signal to the client of the job. The behavior will depend on how the client handles it.

##### Job Latency

Is the job execution any slower if you run the same query via Genie - as opposed to running it on the hive prompt on the query cluster? The answer is yes - by a few seconds. 
This is because all the job dependencies have to be uploaded/download from S3, and job logs have to be archived to S3 after job submission is complete. 
Users will notice this on adhoc queries (e.g. via the UI), but it shouldn't be be a significant overhead for batch/scheduled jobs.

##### Where Are My Logs?

Look inside the outputURI of the job. All the job status information ends up in the standard error log. If you end up with a zero-byte stdout log and the job claims it is succeeded,
you may just have run a query with no results - you can look into the stderr logs to confirm.

In summary, you should look at the stderr logs for the status of a running job during execution (to figure out the % done).

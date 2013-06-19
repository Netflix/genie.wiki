The following diagram explains the core components of Genie, and its two classes of Hadoop users - administrators, and end-users.

[[genie-arch.png|width=600px]]

Genie itself is built on top of Netflix OSS. At its core, Genie uses the following components:
* [Karyon](https://github.com/Netflix/karyon), which provides bootstrapping, runtime insights, diagnostics, and various cloud-ready hooks,
* [Eureka](https://github.com/Netflix/Eureka), which provides service registration and discovery,
* [Archaius](https://github.com/Netflix/archaius), for dynamic property management in the cloud,
* [Ribbon](https://github.com/Netflix/Ribbon), which provides Eureka integration, and client-side load-balancing for REST-ful interprocess communication,
* [Servo](https://github.com/Netflix/Servo), which enables exporting metrics, registering them with JMX (Java Management Extensions), and publishing them to external monitoring systems such as Amazon's CloudWatch.

Genie can be cloned from GitHub, built, and deployed into a container such as Tomcat. But it is not of much use unless someone (viz. an administrator) registers a Hadoop cluster with it. Registration of a cluster with Genie is as follows:

* Hadoop administrators first spin up a Hadoop cluster, e.g. using the EMR client API.
* They then upload the Hadoop and Hive configurations for this cluster (*-site.xml’s) to some location on S3. 
* Next, the administrators use the Genie client to discover a Genie instance via Eureka, and make a REST-ful call to register a cluster configuration using a unique id, and a cluster name, along with a few other properties - e.g. that it supports “sla” jobs, and the “prod” metastore. If they are creating a new metastore configuration, then they may also have to register a new Hive or Pig configuration with Genie.

After a cluster has been registered, Genie is now ready to grant wishes to its end-users - just as long as their wishes are to submit Hadoop jobs, Hive jobs, or Pig jobs!

End-users use the Genie client to launch and monitor Hadoop jobs. The client internally uses Eureka to discover a live Genie instance, and Ribbon to perform client-side load balancing, and to communicate REST-fully with the service. Users specify job parameters, which consist of:
* A job type, viz. Hadoop, Hive or Pig
* Command-line arguments for the job, 
* A set of file dependencies on S3 that can include scripts or UDFs (user defined functions).

Users must also tell Genie what kind of Hadoop cluster to pick. For this, they have a few choices - they can use a cluster name or a cluster ID to pin to a specific cluster, or they can use a schedule (e.g. sla) and a metastore configuration (e.g. prod), which Genie will use to pick an appropriate cluster to run a job on.

Genie creates a new working directory for each job, stages all the dependencies (including Hadoop, Hive and Pig configurations for the chosen cluster), and then forks off a Hadoop client process from that working directory. It then returns a job ID, which can used by the clients to query for status, and also to get an output URI, which is browsable during and after job execution (see below). Users can monitor the standard output and error, and also look at Hive and Pig logs, if anything went wrong.

[[genie-output-annotated.png|width=600px]]
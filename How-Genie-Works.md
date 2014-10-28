The following diagram explains the core components of Genie, and its two classes of users - Administrators, and End-users.

[[genie-arch.png|width=600px]]

Genie itself is built on top of Netflix OSS. At its core, Genie uses the following components:
* [Karyon](https://github.com/Netflix/karyon), which provides bootstrapping, runtime insights, diagnostics, and various cloud-ready hooks,
* [Eureka](https://github.com/Netflix/Eureka), which provides service registration and discovery, Although Genie can run in the data-center as well,
* [Archaius](https://github.com/Netflix/archaius), for dynamic property management in the cloud,
* [Ribbon](https://github.com/Netflix/Ribbon), which provides Eureka integration, and client-side load-balancing for REST-ful interprocess communication,
* [Servo](https://github.com/Netflix/Servo), which enables exporting metrics, registering them with JMX (Java Management Extensions), and publishing them to 
external monitoring systems such as Amazon's CloudWatch.

Genie can be cloned from GitHub, built, and deployed into a container such as Tomcat. But it is not of much use unless someone (viz. an administrator) 
registers an Execution cluster with it. Registration of a cluster with Genie is as follows:

* Administrators first spin up an Execution cluster, e.g. A YARN cluster using the EMR client API.
* Then they decide which clients are needed to run jobs on these clusters. For eg: Hive/Pig clients for YARN clusters, Presto client for Presto cluster. The clients have to be pre-installed
on the Genie node unless, they can be run simply using a dependency file of some kind (eg: executable jar). The executable locations as well as configs for these commands have to be registered
with Genie as well.
* They then upload the configurations for this cluster (*-site.xml’s) and commands to some location on S3. 
* Next, the administrators use the Genie client to discover a Genie instance via Eureka (for cloud deployments), and make a REST-ful call to register the commands with Genie.
* After the commands clusters are registered using a unique id, and a cluster name, along with a few other properties.
* Both the clusters and command have a set of tags. The tags are used by users to select the clusters and the commands to run by job submission.

After a cluster has been registered, Genie is now ready to grant wishes to its end-users - just as long as their wishes are to submit jobs to run one of the Commands registered with Genie!

End-users use the Genie client to launch and monitor jobs. The client internally uses Eureka to discover a live Genie instance, and Ribbon to perform client-side load balancing, 
and to communicate REST-fully with the service. Users specify job parameters, which consist of:
* Cluster Tags
* Command Tags
* Command-line arguments for the job, 
* A set of file dependencies on S3 that can include scripts or UDFs (user defined functions).

Genie creates a new working directory for each job, stages all the dependencies (including configurations for the chosen cluster and commands), and then forks off a client process from 
that working directory. It then returns a job ID, which can be used by the clients to query for status, and also to get an output URI, which is 
browsable during and after job execution (see below). Users can monitor the standard output and error, and also look at jobs logs, if anything went wrong.

[[genie-output-annotated.png|width=600px]]
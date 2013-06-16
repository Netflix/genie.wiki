### What is Genie?

Genie provides job and resource management for the Hadoop ecosystem in the cloud. From the perspective of the end-user, Genie abstracts away the physical details of various (potentially transient) Hadoop resources in the cloud, and provides REST-ful APIs to submit and monitor Hadoop, Hive and Pig jobs without having to install any Hadoop clients (through a job **Execution Service**). And from the perspective of a Hadoop administrator, Genie provides a set of **Configuration Services**, which serve as a registry for clusters, and their associated Hive and Pig configurations.

### What Genie Isn’t

Genie is not a scheduler, such as Oozie. Genie’s unit of execution is a single Hadoop, Hive or Pig job. Genie doesn’t schedule or run workflows - in fact, we use an enterprise scheduler (UC4) at Netflix to run our ETL. We think of Genie as a meta-scheduler, since it matches a user job to an appropriate cluster based on the job parameters, and cluster properties.

Genie is not a resource manager per se - it doesn’t provision or launch clusters, and neither does it scale clusters up and down based on their utilization. Instead, Genie is just a repository of clusters, and an API for job management. Genie simply matches Hadoop jobs to the appropriate clusters based on their properties. If there are multiple clusters that are candidates to run a job, Genie chooses a cluster at random - however, a custom load balancer may be written to choose a cluster more intelligently.
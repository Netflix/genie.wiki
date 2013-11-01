### Is Genie really a scheduler?

Genie is not a workflow scheduler, such as [Oozie](http://oozie.apache.org/). Genie’s unit of execution is a single Hadoop, Hive or Pig job. Genie doesn’t schedule or run workflows - in fact, we use an enterprise scheduler ([UC4](http://www.uc4.com)) at Netflix to run our ETL. Genie is not a task scheduler, such as the Hadoop fair share or capacity schedulers either. We think of Genie as a resource match-maker, since it matches a user job to an appropriate cluster based on the job parameters, and cluster properties.

### Does Genie provision, launch, and manage clusters?

Genie is not a resource manager per se - it doesn’t provision or launch clusters, and neither does it scale clusters up and down based on their utilization. Instead, Genie is just a repository of clusters, and an API for job management. Genie simply matches Hadoop jobs to the appropriate clusters based on their properties. If there are multiple clusters that are candidates to run a job, Genie chooses a cluster at random - however, a custom load balancer may be written to choose a cluster more intelligently.

### Does Genie work in the Data Center?

Although Genie's data model is somewhat biased towards running in the cloud, you should be able to use it in the data center as well. Genie uses Hadoop utilities to work with S3 - so any dependency on S3 can be replaced with a file system that Hadoop supports. For instance, you can use _file://_ or _hdfs://_ for your job dependencies or cluster configurations.

However, there is one caveat - since data is presumably on HDFS in the data center, it is no longer decoupled from the computational resources. So you should always pin to a particular cluster using the execution service API.

### I get a 404 error when I hit a job's output URI? How do I fix this?

Most likely you don't have Tomcat's directory listing enabled. Follow instructions from the [Installation Guide](https://github.com/Netflix/genie/wiki/Customization-and-Options#browsing-output-directories-in-tomcat).

### More to follow...

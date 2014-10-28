<p align="center">
[[genie-logo_thumb.png|40px]]
</p>

Genie provides Job and Resource management ecosystem in the Cloud. From the perspective of the end-user, Genie abstracts away the physical details of various (potentially transient) 
resources in the Cloud (like YARN, Spark, Mesos clusters etc.), and provides a REST-ful ***Execution Service*** to submit and monitor jobs to these clusters, without having to 
install any clients themselves. And from the perspective of an administrator, Genie provides a set of ***Configuration Services***, which serve as a registry for these various 
clusters, and the configurations of the various commands that can be run on these clusters.

In a nut-shell, administrators will use the Configuration Service and register Clusters and the commands/applications that you can run on them with Genie. 
The Genie nodes have all the clients installed on them. Users just look up what commands are available to run on what kind of clusters and submit requests to run these commands 
on the clusters to process their data. Once jobs are submitted users keep polling genie for job status till job completion.

A very big advantage of this Model is the scalability that it provides on the client side, which solves a very common problem where a single machine is configured as an entry point 
to submit jobs to large clusters and the machine gets overloaded. Genie allows the use of a group of machines which can increase and decrease in number, to handle the increasing the load, 
providing a very scalable solution.

Please browse around this Wiki to get yourself acquainted with Genie.

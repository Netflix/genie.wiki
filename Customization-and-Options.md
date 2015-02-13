## Database Configuration

Genie uses Spring for database connection setup and by default uses [Derby](http://db.apache.org/derby/) database,
which is not recommended for production use. At Netflix, we use MySQL ([RDS](http://aws.amazon.com/rds/)) with
[DBCP2](http://commons.apache.org/proper/commons-dbcp/) for connection pooling.

You can look at the prod Spring profile in [genie-jpa.xml]
(https://github.com/Netflix/genie/blob/2.1.0/genie-server/src/main/resources/genie-jpa.xml) for an example on how to
set up MySQL/DBCP2.

## Running Jobs as another User

Genie runs Hadoop jobs as the user and group specified using the HADOOP_USER_NAME environment variable. If you are
running Genie on an instance that doesn't have the users/groups, this is likely to fail. If you are comfortable, you
may have Genie add users if they don't exist already. You can do so by un-commenting the following lines in the
[joblauncher.sh](https://github.com/Netflix/genie/blob/2.1.0/genie-web/conf/system/apps/genie/bin/joblauncher.sh)
(Note that the user running Genie must be a sudoer for this to work):

    # Uncomment the following if you want Genie to create users if they don't exist already
    # echo "Create user.group $HADOOP_USER_NAME.$HADOOP_GROUP_NAME, if it doesn't exist already"
    # sudo groupadd $HADOOP_GROUP_NAME
    # sudo useradd $HADOOP_USER_NAME -g $HADOOP_GROUP_NAME

## Eureka Integration

### Configure Genie Server

If you have multiple Genie instances that you want to use to load-balance your jobs, you can use [Eureka]
(https://github.com/Netflix/eureka) as your discovery service. If you only have a single instance, you can safely skip
this information.

In the genie.properties, set the following property to false ```com.netflix.karyon.eureka.disable=true```, and then set
up the [eureka-client.properties]
(https://github.com/Netflix/genie/blob/2.1.0/genie-web/src/main/resources/eureka-client.properties)

Before starting Tomcat, also append the following to CATALINA_OPTS (assuming you are running in the cloud)

    export CATALINA_OPTS=$CATALINA_OPTS" -Deureka.datacenter=cloud"

### Configure Genie Clients

For Genie clients, you need to add a [genieClient.properties]
(https://github.com/Netflix/genie/blob/2.1.0/genie-common/src/main/resources/genie2Client.properties) to your CLASSPATH,
with the following settings (NOTE: Assumes you've named your app genie, if you've named it genie2 change names of file
and properties to match):

    # Server's virtual address
    genieClient.ribbon.DeploymentContextBasedVipAddresses=genie.cloud.netflix.net:<your_tomcat_port>

    # Use Eureka/Discovery enabled load balancer
    genieClient.ribbon.NIWSServerListClassName=com.netflix.niws.loadbalancer.DiscoveryEnabledNIWSServerList

Also configure the [eureka-client.properties]
(https://github.com/Netflix/genie/blob/2.1.0/genie-client/src/main/resources/eureka-client.properties) as follows:

    # Service URLs for the Eureka server
    eureka.serviceUrl.default=http://<EUREKA_SERVER_HOST>:<EUREKA_SERVER_PORT>/eureka/v2/

### More Eureka Information

For more details on how to set up Eureka, please consult the Eureka [Wiki](https://github.com/Netflix/eureka/wiki).

## Setting up Job Forwarding Between Nodes

Genie has a capability to automatically load-balance between nodes, if it has Eureka integration enabled. If you have
Eureka integration enabled, review/update the following properties in [genie.properties]
(https://github.com/Netflix/genie/blob/2.1.0/genie-web/src/main/resources/genie.properties):

    # max running jobs on this instance, after which 503s are thrown
    com.netflix.genie.server.max.running.jobs=30

    # number of running jobs on instance, after which to start forwarding to other instances
    # to disable auto-forwarding of jobs, set this to higher than com.netflix.genie.server.max.running.jobs
    com.netflix.genie.server.forward.jobs.threshold=20

    # find an idle instance with fewer running jobs than current, by this delta
    # e.g. if com.netflix.genie.server.forward.jobs.threshold=20, forward jobs to an instance
    # with number of running jobs < (20-com.netflix.genie.server.idle.host.threshold.delta)
    com.netflix.genie.server.idle.host.threshold.delta=5

    # max running jobs on instance that jobs can be forwarded to
    com.netflix.genie.server.max.idle.host.threshold=27

## Job Managers

The following configs provide the class to be used that implements the Genie [Job Manager Interface]
(https://github.com/Netflix/genie/blob/2.1.0/genie-server/src/main/java/com/netflix/genie/server/jobmanager/JobManager.java)
, and contains the logic to run jobs on a particular Cluster type. The YarnJobManagerImpl and
PrestoJobManagerImpl (already implemented) are used to run jobs on clusters of types Yarn and Presto respectively.
If you want to provide your own you can change these or implement new ones for different cluster types.

    # Cluster Type to JobManager mapping
    # Format: com.netflix.genie.server.job.manager.<clusterType>.impl=<JobManagerImpl class>
    com.netflix.genie.server.job.manager.yarn.impl=com.netflix.genie.server.jobmanager.impl.YarnJobManagerImpl
    com.netflix.genie.server.job.manager.presto.impl=com.netflix.genie.server.jobmanager.impl.PrestoJobManagerImpl

## Cloud Security

### AWS Keys

Assuming that your data is in S3 You need to set up AWS access keys so that the Hadoop, Hive and Pig jobs can do S3
listings, reads and writes.

If you choose to put your keys in the *-site.xml's on S3(if you are using YARN), you may want to look into
[S3 Server Side Encryption](http://aws.typepad.com/aws/2011/10/new-amazon-s3-server-side-encryption.html) to encrypt
data at rest. You should also get and put the config files from S3 to/from your cloud instances securely using
https/ssl - EMR's S3 file system already uses https as default (using the _fs.s3n.ssl.enabled_ property,
which is set to true by default).

Alternatively, you may simply add the ```fs.s3n.awsAccessKeyId``` and ```fs.s3n.awsSecretAccessKey``` properties to
your core-default.xml for the Hadoop installation on the Genie server.

### Security Groups

The Genie server needs to have access to the various daemons of your running clusters (eg: Resource Manager for YARN
clusters). Please consult the [Amazon EC2 Security Group]
(http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-network-security.html) docs to enable such access.
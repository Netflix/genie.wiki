***** TODO VERIFY THIS FOR GENIE 2.0 or deprecate? If we do deprecate we need instructions for a local installation?*****

You can use the Genie bootstrap action to install Genie on an [Elastic MapReduce](http://aws.amazon.com/elasticmapreduce/) (EMR) master node in a few minutes. 

Note that standard AWS and EC2 [pricing](http://aws.amazon.com/elasticmapreduce/pricing/) applies, if you choose to install Genie on EMR.

If you would rather not use the bootstrap action, you have two options:
* [Answers4AWS](http://answersforaws.com/) has a flexible [Ansible](http://www.ansibleworks.com/)-based playbook for Genie at http://answersforaws.com/code/netflixoss/genie/. This is more customizable than the bootstrap action, and may potentially be extended to work in a different environment.
* Install Genie by hand by following instructions on the [Installation](https://github.com/Netflix/genie/wiki/Installation-and-Usage) page.

### Installation

1. Install the Amazon Elastic MapReduce [Ruby Client](http://aws.amazon.com/developertools/2264).

2. Check out Genie from GitHub:
```
$ git clone git@github.com:Netflix/genie.git
$ cd genie/
```

3. Copy the Genie bootstrap action from [deploy/aws/emr_genie_bootstrap.sh](https://github.com/Netflix/genie/blob/master/deploy/aws/emr_genie_bootstrap.sh) to S3, and set environment variable EMR_GENIE_BOOTSTRAP_LOC to point to the location on S3.

4. Run the [deploy/aws/emr_genie_launch.sh](https://github.com/Netflix/genie/blob/master/deploy/aws/emr_genie_launch.sh) to launch a 2-node EMR cluster with Genie installed on the master.

The EMR Genie launch script will ssh you into the master node once the EMR cluster is up, and the latest Genie source will be checked out, and available at **/home/hadoop/genie**.

### Verify Installation

Genie should be running under Tomcat at: **http://EMR_MASTER_PUBLIC_HOSTNAME:7001**. 

It should look like the following:

![Genie Screenshot](genie-screenshot.png)

You may need to set up a [SOCKS Proxy](http://answersforaws.com/episodes/1-foxyproxy/) to access the above URL from your browser. 

### Post-Installation

Register the EMR cluster with Genie by running [/home/hadoop/genie/deploy/aws/emr_genie_postinstall.sh](https://github.com/Netflix/genie/blob/master/deploy/aws/emr_genie_postinstall.sh).

You will now be able to run Hadoop, Hive and Pig jobs using Genie. You can run  [/home/hadoop/genie/deploy/aws/emr_genie_test.sh](https://github.com/Netflix/genie/blob/master/deploy/aws/emr_genie_test.sh) on the EMR master to set off a few test jobs.

For running end-to-end tests, and Java and Python clients, follow instructions from the [Installation Guide](https://github.com/Netflix/genie/wiki/Installation-and-Usage#run-unit--end-to-end-tests).
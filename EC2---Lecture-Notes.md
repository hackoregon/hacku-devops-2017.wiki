## Instance Types

* Virtual CPUs (vCPUs)
* Memory
* Storage (Size & Type)
* Network Performance
* [AWS Instance Types Reference] (https://aws.amazon.com/ec2/instance-types/)

## Amazon Machine Images (AMIs)
* OS and configuration
* Initial state of any patches
* Application or system software

### AMI Sources
* [AWS Published](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#LaunchInstanceWizard:)
* [AWS Marketplace](https://aws.amazon.com/marketplace/)
* [Generated from existing instance] (https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#Images:sort=name)
* Uploaded Virtual Servers

## Addressing an Instance
* Public DNS
* Public IP
* Elastic IP

## Accessing an Instance
* Key Pairs 

## Virtual Firewall Protection
* Security Groups

## Lifecycle of an Instance
* Launch
* Bootstrapping
* VM Import
* Instance Metadata (http://169.254.169.254/latest/meta-data)

## Managing Instances
* Tagging
* Cloudwatch
### Modifying and Instance
* Instance Type
* Security Groups
* Termination Protection

## Pricing Options
* On Demand
* Reserved Instances
* Spot Instances

## Tenancy Models
* Shared
* Dedicated Instance
* Dedicated Host
* Placement Groups

## Instance Stores
* Ephemeral

## Elastic Block Store (EBS)
* Automatically replicated within an AZ

### Types
* Magnetic Volumes - 100 IOPS aveage
* General Purpose SSD (3 IOPS per/GB) up to 10,000 IOPS
* Provisioned IOPS SSD (30 IOPS per/GB) up to 20,000 IOPS
* RAID 0 striping

### Amazon EBS-Optimized Instances

## Protecting Data
* Backup/Recovery - Snapshots
* Create Volume from a Snapshot
* Recovering Volumes
* Encryption Options

### Reference & Tutorial
* RTFM - [AWS EC2 Information Page](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
* Tutorial - [Launching a Virtual Machine] (https://aws.amazon.com/getting-started/tutorials/launch-a-virtual-machine/)








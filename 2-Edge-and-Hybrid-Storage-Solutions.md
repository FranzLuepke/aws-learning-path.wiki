Storage Learning Plan > 2. Edge and Hybrid Storage Solutions

[Return to Index](../index.md)

# 1. Edge and Hybrid Cloud Solutions Overview
- AWS provides edge infrastructure and software that moves data processing and analysis as close as necessary to where data is created.
- Used to deliver intelligent, real-time responsiveness, and streamline the amount of data transferred.
- Deploying AWS managed hardware and software to locations outside of the data centers that comprise AWS Regions.

## 1.1 Edge locations
- Are remote locations outside of a normal on-premises data center.
- Often lack connectivity or have intermittent connectivity to the cloud.

## 1.2 Hybrid cloud solutions
- Blending of cloud resources with on-premises resources.
- Most common reasons for use:
  - Applications requiring low-latency connectivity to on-premises systems.
  - Data residency requirements.
- Implemented using a range of methods:
  - Use gateways to connect standard on-premises resources to resources in the cloud.
  - Moves cloud-native technology to the on-premises location. 










# 2. Edge Storage Solutions: AWS Snow Family
- Helps to run operations in harsh, non-data center environments and in locations with inconsistent network connectivity.
- Composed of:
  - AWS Snowcone.
  - AWS Snowball.
  - AWS Snowmobile.
- Each device is designed to meet the unique compute and capacity challenges required by different use cases.
- The devices integrate with AWS security, monitoring, storage management, and compute capabilities.
- 3 classifications of data transfer and edge computing solutions:
  - AWS Snowcone: Small, rugged, portable, secure edge computing, storage, and data transfer device.
  - AWS Snowball: Rugged petabyte-scale data transport device with onboard storage and compute capabilities.
  - AWS Snowmobile: Large truck to migrate or transport exabyte-scale datasets into and out of the AWS Cloud.

## 2.1 AWS Snowball overview
- Data migration and edge computing device.
- Comes in 2 device options:
  - Compute Optimized.
  - Storage Optimized
- **AWS Snowball Edge Storage Optimized**
  - Provide 24 vCPUs of compute capacity.
  - 80 terabytes (TB) of usable block or Amazon S3-compatible object storage.
  - Well-suited for local storage.
  - Well-suited for large-scale data transfers.
  - Can be used for data transfer-only jobs, without compute capacity enabled, at a reduced cost.
- **AWS Snowball Edge Compute Optimized**
  - Provide 52 vCPUs.
  - 42 TB of usable block or object storage.
  - Optional GPU for use cases (advanced machine learning and full motion video analysis).
- Use these two options for:
  - Data collection.
  - Data processing with compute services
  - Storage in edge environments before shipping the device back to AWS.
- Work with or without the internet.
- Do not require a dedicated IT operator.
- Designed to be used in remote environments.
- Examples of edge use case environments:
  - Intermittent connectivity.
  - Extremely remote locations.
- May be rack mounted and clustered together to build larger, temporary installations.

## 2.2 AWS Snowcone overview
- The smallest member of the AWS Snow Family of edge computing and data transfer devices.
- Portable.
- Ruggedized.
- Secure.
- Used for:
  - Collect data.
  - Process data.
  - Move data to AWS.
- These operations can be performed:
  - Offline: shipping the device to AWS.
  - Online: using AWS DataSync.
- Can run edge computing workloads that use:
  - AWS IoT Greengrass
  - Amazon Elastic Compute Cloud (Amazon EC2).
- Can be carried in a backpack or fit it in tight spaces for:
  - Internet of Things (IoT).
  - Vehicular.
  - Drones.
- 

## 2.3 Available job types
- Create a Snowball job in the AWS Management Console to prepare and order the device.
- **Local compute and storage**
  - Most common choice.
  - Perform compute and storage workloads on the device.
  - No data transferred into AWS when returned.
- **Import to Amazon S3**
  - AWS ships an empty Snowball Edge device.
  - Use for:
    - Data collection.
    - Local processing.
- **Export from Amazon S3**
  - Export data from your Amazon S3 bucket to your device.
  - AWS loads the data on the device and ships it.

## 2.4 Relationship between device and job type 
- The available features and capabilities for AWS Snowball Edge and AWS Snowcone vary based on the selected device and the job type when ordered

## 2.5 Comparison of device specifications

Comparison resume
<table border=3>
  <tr>
    <th rowspan=2>Description</th>
    <th colspan=2>AWS Snowcone</th>
    <th colspan=3>AWS Snowball Edge</th>
  </tr>
  <tr>
    <th>HDD</th>
    <th>SSD</th>
    <th>Storage Optimize</th>
    <th>Storage Optimized with compute</th>
    <th>Compute Optimized</th>
  </tr>
  <tr>
    <th>Usable compute (vCPUs)</th>
    <td colspan=2>2</td>
    <td rowspan=3>NA</td>
    <td>24</td>
    <td>52 + 1 GPU</td>
  </tr>
  <tr>
    <th>Usable compute services</th>
    <td colspan=2>Amazon EC2</td>
    <td colspan=2>Amazon EC2 <br> AWS Lambda</td>
  </tr>
  <tr>
    <th>Usable memory (GB)</th>
    <td colspan=2>4</td>
    <td>32</td>
    <td>208</td>
  </tr>
  <tr>
    <th>HDD storage capacity (TB)</th>
    <td>8</td>
    <td>None</td>
    <td colspan=2>80</td>
    <td>42</td>
  </tr>
  <tr>
    <th>SSD storage capacity (TB)</th>
    <td>None</td>
    <td>14</td>
    <td>None</td>
    <td>1</td>
    <td>7.68</td>
  </tr>
    <th>Cluster capable</th>
    <td colspan=3>No</td>
    <td colspan=2>Yes</td>
  </tr>
  </tr>
    <th>Data and network connections</th>
    <td colspan=2>1/10 Gbps <br> RJ45 and WiFi</td>
    <td colspan=3>10 Gbps RJ45 <br> 25 Gbps SFP28 <br> 100 Gbps QSFP28</td>
  </tr>
  </tr>
    <th>Transfer options</th>
    <td colspan=2>NFS and AWS DataSync</td>
    <td colspan=3>Amazon S3 API and NFS</td>
  </tr>
  </tr>
    <th>Encryption</th>
    <td colspan=5>Yes, 256-bit</td>
  </tr>
</table>

## 2.6 AWS Snowball Edge features
  - Rugged and portable: enclosed in a rugged 8.5 G impact-resistant external case that also provides rain and dust resistance.
  - Tamper evident and complete tracking: Trusted Platform Module (TPM) that provides a hardware root of trust.
  - Object storage: storage compatible with Amazon S3.
  - Block storage: run block storage on both Snowball Edge (Compute Optimized and Storage Optimized) devices.
  - Fast data transfer: high-speed network connections, supporting 10 Gbps to 100 Gbps links with RJ45, SFP28, and QSFP28 copper, and optical interfaces.
  - AWS OpsHub for easy management and monitoring: rapidly deploy edge computing workloads and simplify data migration to the AWS Cloud.
  - GPU support: optional NVIDIA Tesla V100 GPU and Amazon EC2 instances to accelerate an application’s performance in disconnected environments.
  - Clustering: cluster multiple Snowball Edge devices to create a local storage.
  - Encryption: automatically encrypted with 256-bit encryption keys that AWS Key Management Service (AWS KMS) manages.
  - Secure erasure: AWS performs a software erasure of the Snowball Edge device that follows the National Institute of Standards and Technology (NIST) guidelines for media sanitization.


## 2.7 AWS Snowcone features
  - Small and light: weighs about 4.5 lbs. (2.1 kg) and is roughly the size of a tissue box.
  - Ruggedized enclosure: designed to tolerate falls up to 3.8 feet (1.15 meters).
  - Tamper evident and complete tracking: Trusted Platform Module (TPM) that provides a hardware root of trust.
  - Easy setup and management with AWS OpsHub: application for managing the AWS Snow Family devices, including AWS Snowcone.
  - Onboard computing: computing resources to collect and process data with AWS services at the edge.
  - Offline data transfer to Amazon S3: efficiently move data by physically shipping the device with your data to your specified AWS Region.
  - Online data transfer with AWS DataSync: AWS DataSync comes pre-installed on AWS Snowcone.
  - File-based storage: 8 TB of usable storage.
  - Networking capable: two ports that auto-negotiate for 1-Gb or 10-Gb Ethernet networks and Wi-Fi.
  - Power: standard USB-C power, so you can use 60 W+ (20 V) USB-C power adapters.
  - Encryption: automatically encrypted using 256-bit keys that you manage through AWS Key Management Service (AWS KMS).
  - Secure erasure: AWS performs an erasure of the device. The secure erasure follows the National Institute of Standards and Technology (NIST) guidelines for media sanitization.


## 2.8 AWS Snow Family use cases
Qualifying factors for choosing a device:
  - Data capacity requirements.
  - Compute processing requirements.
  - Level of portability requirements.

### 2.8.1 Shared use case
  - Tactical edge computing: provides the portability, security, ruggedization, and flexible networking options to help tactical teams focus on their mission.
  - Content distribution: secure, fast distribution of content, and local storage at their edge locations.


### 2.8.2 AWS Snowball Edge use cases
  - Machine learning: self-managed compute operations, you can deploy and run machine learning models.
  - Manufacturing: manufacturing data collection and analysis to tune processes and improve safety, efficiency, productivity, and even anticipate failure.
  - Remote locations with simple data: remote applications that benefit from pre-processing, such as image tagging, validation, compression, or organization.


### 2.8.3 AWS Snowcone use cases
  - Transportation, logistics, and autonomous vehicles: provides the small form factor, ruggedized design, flexible power options, and enhanced security features that make collecting data easy.
  - Healthcare IoT: The size of the device makes it easy to bring storage and computing closer to where the data is created.
  - Industrial IoT: compact design, ruggedized construction and battery power option.

## 2.9 AWS Snow Family pricing
- Pay for only for used.
- On demand for shorter-term options.
- Committed pricing for longer-term use cases
- Device rental fee for the time the device is on site. 
- On-demand pricing includes a service fee per job.










# 3. Hybrid Storage Solutions: AWS Outposts
- Brings the AWS Cloud services into data center.
- AWS compute, storage, database, and other services run locally.
- Full range of AWS services available in the Region to:
  - Build.
  - Manage.
  - Scale on-premises applications.
- Available as a 42U rack that can scale from 1 rack to 96 racks to create pools of compute and storage capacity.
- Supports Amazon Elastic Block Store (Amazon EBS) for block storage.
- Also include Amazon Simple Storage Service (Amazon S3).

## 3.1 AWS Outposts overview
- Fully managed service that extends AWS infrastructure, services, APIs, and tools to your premises.
- Use local compute and storage resources for lower latency and local data processing needs.
- Pool of AWS compute and storage capacity deployed at a site.
- Create subnets on your Outpost:
  - Amazon Elastic Compute Cloud (Amazon EC2) instances.
  - Amazon Elastic Block Store (Amazon EBS) volumes.
  - Amazon Elastic Container Service (Amazon ECS) clusters.
  - Amazon Relational Database Service (Amazon RDS) instances.

### 3.2 Available resources
  - Amazon EC2 instances and EBS volumes
  - Amazon ECS clusters
  - Amazon Elastic Kubernetes Service (Amazon EKS) nodes 
  - Amazon ElastiCache instances using Amazon ElastiCache for Redis or Amazon ElastiCache for Memcached
  - Amazon EMR clusters
  - Amazon RDS database instances
  - Amazon S3 buckets using Amazon S3 on AWS Outposts
  - Application Load Balancers
  - AWS App Mesh Envoy proxy


## 3.3 AWS Outposts features
  - Compute capablities
  - Amazon EBS: local instance storage and EBS gp2 volumes for persistent block storage.
  - Amazon S3: object storage to your on-premises AWS Outposts environment.
  - Amazon EBS snapshots: point-in-time copy of your EBS volumes.
  - CloudEndure migration: migrate workloads onto AWS Outposts from physical, virtual, or cloud-based sources.
  - CloudEndure disaster recovery: scalable, cost-effective business continuity for physical, virtual, and cloud-based workloads. Using CloudEndure Disaster Recovery, you can replicate and recover from:
    - On-premises to Outposts.
    - From AWS Regions onto Outposts.
    - From Outposts into AWS Regions.
    - Between two Outposts.
  - Networking: VPC extension, Local gateway, Load balancer and Private Connectivity.
  - Security and compliance: Enhanced security with AWS Nitro. Security model. Securing data.
  - Access Regional services: extend Amazon VPC on premises and connect to a broad range of services available in the AWS Region.

## 3.4 AWS Outposts use cases
  - Low-latency compute: Interactive applications, like real-time, multi-player games require low latency to deliver a high-quality gaming experience.
  - Local data processing: not be able to migrate some local datasets to the cloud for processing because of cost, size, bandwidth, or timing constraints.
  - Data residency: data must remain in a particular country, state, or municipality for regulatory, contractual, or information security reasons.
  - Migration and modernization: modernize latency-sensitive applications on premises and then migrate them to the cloud when ready.

## 3.5 AWS Outposts pricing
- Choose from a variety of Outpost configurations, each providing a combination of EC2 instance types and EBS volumes.
- The pricing for these configurations includes the EC2 instances and EBS volumes, plus delivery, installation, and maintenance of the Outpost equipment.
- Add Amazon S3 to your configuration for an additional fee.










# 4. Hybrid Storage Solutions: AWS Storage Gateway
- Hybrid solution that connects an on-premises software appliance with cloud-based storage.
- Seamless integration with data security features between on-premises IT environment and the AWS storage infrastructure. 
- Offered solutions:
  - File-based file gateways (Amazon S3 File and Amazon FSx File).
  - Volume-based (Cached and Stored).
  - Tape-based storage solutions.


## 4.1 AWS Storage Gateway overview
  - Storage service that gives on-premises access to virtually unlimited cloud storage.
  - Types of gateways that connect on-premises applications to cloud storage and cache data locally for low-latency access.
    - Amazon S3 File Gateway
    - Amazon FSx File Gateway
    - Tape Gateway
    - Volume Gateway


## 4.2 Types of AWS Storage Gateways
  - Amazon S3 File Gateway: Store files as objects in Amazon S3 using:
    -  Open-standard Network File System (NFS).
    -  Server Message Block (SMB) file protocols.
  - Amazon FSx File Gateway: fast, low-latency on-premises access to file shares in the cloud using:
    - Open-standard SMB protocol.
  - Tape Gateway: virtual tape library (VTL) to backup application using:
    - Storage open standard iSCSI protocol.
  - Volume Gateway: volumes for applications block storage using:
    - iSCSI protocol

## 4.3 AWS Storage Gateway features
  - Standard storage protocols: connects to local production or backup applications with:
    - NFS.
    - SMB.
    - iSCSI.
    - iSCSI-VTL.
  - Fully managed cache: cache of recently written or read data for low-latency access to durable data in AWS.
  - Optimized and secure data transfer: secure upload of changed data and secure downloads of requested data. Encrypts data in transit between any type of gateway appliance and AWS using:
    -  Secure Sockets Layer (SSL). 
  - Native AWS integrated service: consume AWS services.
  - High availability on VMware: high availability on VMware through a set of health checks integrated with VMware vSphere High Availability (VMware HA).

## 4.4 AWS Storage Gateway use cases
  - Low-latency access for on-premises applications to the cloud: use cloud storage by providing low-latency data access over standard storage protocols.
  - Use on-premises file shares backed by cloud storage: Amazon FSx File Gateway helps to access fully managed, cloud-backed file shares from on premises.
  - Move backups to the cloud: securely and easily store backups in the cloud.
  - Data protection and disaster recovery: take snapshots of local volumes and store those snapshots in Amazon EBS.

## 4.5 AWS Storage Gateway pricing
  - Pay only for what you used.
  - Charged based on:
    - Type and amount of storage used.
    - Requests made
    - Amount of data transferred out of AWS.










# 5. AWS Storage Gateway resources

## 5.1 AWS services for edge and hybrid storage solutions (web)
  - [AWS Snow Family overview](https://aws.amazon.com/snow/?nc2=h_ql_prod_st_sf)
    - [AWS Snowball Edge overview](https://aws.amazon.com/snowball/?nc=sn&loc=4&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
    - [AWS Snowcone overview](https://aws.amazon.com/snowcone/?nc=sn&loc=3&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
  - [AWS Outposts overview](https://aws.amazon.com/outposts/?nc2=h_ql_prod_cp_out)
  - [AWS Storage Gateway overview](https://aws.amazon.com/storagegateway/?nc2=h_ql_prod_st_sg&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
    - [File Gateway overview](https://aws.amazon.com/storagegateway/file/?nc=sn&loc=2&dn=2)
    - [Tape Gateway overview](https://aws.amazon.com/storagegateway/vtl/?nc=sn&loc=2&dn=3)
    - [Volume Gateway overview](https://aws.amazon.com/storagegateway/volume/?nc=sn&loc=2&dn=4)

## 5.2 AWS services for edge and hybrid storage solutions (documentation)
  - [AWS Snow Family documentation](https://docs.aws.amazon.com/snowball/?id=docs_gateway)
    - [AWS Snowball Edge Developer Guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html)
    - [AWS Snowcone User Guide](https://docs.aws.amazon.com/snowball/latest/snowcone-guide/snowcone-what-is-snowcone.html)
  - [AWS Outposts User Guide](https://docs.aws.amazon.com/outposts/?id=docs_gateway)
  - [AWS Storage Gateway documentation](https://docs.aws.amazon.com/storagegateway/?id=docs_gateway)
    - [Amazon S3 File Gateway in the AWS Storage Gateway User Guide](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html)
    - [Amazon FSx File Gateway in the AWS Storage Gateway User Guide](https://docs.aws.amazon.com/filegateway/latest/filefsxw/what-is-file-fsxw.html)
    - [Tape Gateway in the AWS Storage Gateway User Guide](https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html#tape-gateway)
    - [Volume Gateway in the AWS Storage Gateway User Guide](https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html#volume-gateway)

---

Continue to [3. Transferring Your Data to the AWS Cloud](3_Transferring_Your_Data_to_the_AWS_Cloud.md)

[Return to Index](../index.md)
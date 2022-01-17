Storage Learning Plan > 1. Core AWS Storage Services

[Return to Index](../index.md)

# 3. Identifying the Right Storage Solution in the Cloud
  - The optimal storage solution for a system varies based on the following:
    -  Type of access method (block, file, or object).
    -  Patterns of access (random or sequential).
    -  Required throughput.
    -  Frequency of access (online, offline, archival).
    -  Frequency of update (WORM, dynamic).
    -  Availability and durability constraints.

## 3.1 Storage characteristics and requirements
- Understand the different characteristics of application or workflow:
- Example characteristics are:
  - Shareable.
  - File size.
  - Cache size.
  - Access patterns.
  - Latency.
  - Throughput.
  - Persistence of data.
- To optimize storage:
  1. Understand the performance profile for each of your workloads.
  2. Conduct a performance analysis to measure input/output operations per second (IOPS), throughput, and other variables.
  3. Define storage performance requirements.
  4. Identify your workload’s most important storage performance metrics.
  5. With those metrics set boundaries.
  6. Implement improvement strategies as part of a data-driven approach, using benchmarking or load testing.
  7. Use this data to identify where your storage solution is or can be constrained.
  8. Examine storage and configuration options to improve the solution. 

## 3.2 Questions to help determine storage requirements

- How often and how quickly do you need to access your data?
- Does your data store require high IOPS or throughput?
- What storage access protocols are required?
- How critical (durable) is your data?
- How sensitive is your data?
- How large is your dataset?
- How transient is your data?
- How much are you prepared to pay to store the data?

## 3.3 Evaluate available configuration options
- Provisioned IOPS.
- Solid state drives (SSD).
- Hard disk drives (HDD).
- Object storage.
- Archival storage.
- Ephemeral (temporary) storage .

## 3.4 Determine storage characteristics
- Ability to share the storage.
- Ideal file size and maximum file size.
- Storage cache size.
- Average or expected latency.
- Maximum throughput.
- Maximum IOPS.
- Persistence of data.

## 3.5 Make decisions based on access patterns and metrics 
- Optimize your storage usage and access patterns: Choose storage systems based on your workload's access patterns and the characteristics of the available storage options.
- Select appropriate metrics for storage options: Ensure that you select the appropriate storage metrics for the workload.
- Monitor metrics: Amazon CloudWatch can collect metrics across the resources in your architecture.


















# 4. Block Storage
The AWS block storage portfolio consists of two types:
  - Amazon Elastic Compute Cloud (Amazon EC2)
  - Amazon Elastic Block Store (Amazon EBS)
  
## 4.1 Amazon EC2 instance store
- Temporary block-level storage.
- Submilisecond latencies between EC2 and storage.
- One or more instance store volumes exposed as block devices.
- Ideal for:
    - Temporary storage of information that changes frequently, (buffers, caches, scratch data, ...)
    - Data that is replicated across a fleet of instances, such as a load-balanced pool of web servers.
- Not replicated or spread across multiple devices.
- Nonpersistent.
- Terminated when the associated EC2 instance is terminated.

### 4.1.1 Instance store lifetime
- Data is lost under the following circumstances:
    - The underlying disk drive fails.
    - The instance:
      - Stops.
      - Hibernates.
      - Terminates.
- Not reliable for valuable, long-term data. (use more durable data storage, such as Amazon EBS).

## 4.2 Amazon Elastic Block Store (EBS)

### 4.2.1 Amazon EBS overview
- Easy-to-use, high performance, block storage service.
- Designed for use with Amazon EC2 compute instances.
- For throughput and transaction-intensive workloads at any scale.
- For data that must be quickly accessible and requires long-term persistence.
- Well suited for:
    - Database-style applications that rely on random reads and writes.
    - Throughput-intensive applications that perform long, sequential reads and writes.
    
### 4.2.2 EBS volumes
- Behave like raw, unformatted block devices.
- You can mount these block devices as EBS volumes on your EC2 instances.
- EBS volumes attached to an EC2 instance are exposed as raw block storage volumes that persist independently from the life of the instance.   

### 4.2.3 Amazon EBS features
- Single Availability Zone: Created in a specific Availability Zone and attached that same Availability Zone.
- Persistent: Durable and persistent by default.
- Volume types: Multiple volume types that you can use to optimize storage performance and cost for a broad range of applications.
    - SSD-backed storage for transactional workloads, such as databases, virtual desktops, and boot volumes.
    - General Purpose SSD volumes (gp3 and gp2).
    - Provisioned IOPS SSD volumes are the highest performance EBS volumes (io2 and io1).
    - HDD-backed storage for throughput-intensive workloads, such as MapReduce and log processing.
    - Throughput Optimized HDD (st1) for frequently accessed, throughput-intensive workloads.
    - Lowest cost Cold HDD (sc1) for less frequently accessed data.
- Elastic volumes: Adapt your volumes as the needs of your applications change.
- High availability and high durability: Highly available, reliable, and durable at no additional charge.
- Data encryption: Encrypted volumes to meet a wide range of data-at-rest encryption requirements for regulated/audited data and applications.
- Native snapshot support: Create point-in-time snapshots of EBS volumes.
- AWS Backup support: Supports backing up your EBS volumes.
- Performance monitoring: Performance metrics, such as bandwidth, throughput, latency, and average queue length.

### 4.2.4 Amazon EBS use cases
- Enterprise applications:
    - SAR ERP, Oracle ERP, Microsoft Sharepoint.
- Relational databases:
    - MySQL, PostgreSQL, SQL Server, Oracle DB, SAP HANA.
- Non relational / NoSQL databases:
    - Apache Cassandra, MongoDB, CouchDB.
- Big data analytics:
    - Apache Kafka, Splunk, Hadoop, data warehousing.
- File / media:
    - SMB / NFS, transcoding, encoding, rendering.

#### 4.2.4.1 Lift and shift on-premises applications using Amazon EBS
- The most common approach is to lift and shift an application and its data with as few changes as possible to similar services running in the cloud.
    - Provides the fastest time to production.
    - After the application is on AWS:
    - Modernize and re-architect application to take advantage of cloud services and optimizations.

### 4.2.5 Amazon EBS pricing
- You pay only for the storage and resources that you provision.
- Based on volume type, provisioned volume size, and provisioned IOPS and throughput performance.
- Varies based on the Availability Zone where it resides.






# 5. File Storage
  - AWS currently offers 3 different managed file storage services or it can use Amazon EBS to create self-managed file systems:
    - Elastic File System (Amazon EFS):
      - Scalable, elastic, cloud-native file system for Linux.
      - Supports Network File System (NFS) protocol.
    - FSx for Lustre:
      - Fully managed parallel file system built on Lustre for high performance computing (HPC) workloads.
      - Supports the Lustre POSIX-compliant protocol.
    - FSx for Windows File Server:
      - Fully managed file system for Windows environments.
      - Supports the Server Message Block (SMB) protocol.
    - Build your own high-performance network file system:
      - Using EC2 and EBS, you can quickly create your own high-performance block storage for building your own network file system.+
      - With the following protocols and systems:
        - SMB
        - NFS
        - Extents File System (XFS) 
        - General Parallel File System (GPFS)
        - Zettabyte File System (ZFS)

## 5.1 Amazon Elastic File System (EFS)
- Simple, serverless, elastic file system.
- Designed to scale on demand to petabytes without disrupting applications, growing and shrinking automatically.
- Add and remove files, eliminating the need to provision and manage capacity to accommodate growth

### 5.1.1 EFS overview
- Simple web services interface for creating and configuring file systems quickly and easily.
- The service manages all the file storage infrastructure.
- File systems can:
    - Grow to petabyte scale.
    - Drive high levels of throughput.
    - Allow massively parallel access from compute instances to your data.
- Supports the Network File System version 4 (NFSv4.1 and NFSv4.0) protocol.
- Multiple compute modules can access an Amazon EFS file system at the same time. Modules as:
    - Amazon EC2.
    - AWS Lambda.
    - Amazon Elastic Container Service (Amazon ECS).
    - Amazon Elastic Kubernetes Service (Amazon EKS).

### 5.1.2 EFS features
- Fully managed
- Highly availability and durability
- Storage classes and lifecycle management
- Security and compliance
- Scalable performance
- Shared file systems with NFS v4.0 and v4.1 support
- Performance modes
- Throughput modes
- Elastic and scalable
- Encryption
- Containers and serverless file storage
- Data transfer and backup

### 5.1.3 EFS use cases
- Containers and serverless persistent file storage
- Move to managed file systems
- Analytics and machine learning
- Web serving and content management
- Application testing and development
- Media and entertainment
- Database backups

### 5.1.4 EFS pricing
- Pay only for the storage used by file system, with no minimum fee or setup cost.



## 5.2 FSx for Lustre
- Streamlines the launching and running of high-performance Lustre file systems
- For workloads where speed matters:
- Machine learning.
- High performance computing (HPC).
- Video processing.
- Financial modeling.
- Managed storage service developed on the open-source, high-performance Lustre file system. 
- Built to process large datasets quickly and cost-effectively and scale to meet growing demands
- Capable of delivering hundreds of gibibytes (GiB) per second of throughput and millions of IOPS.


#### 5.2.1 Open-source Lustre file system
- Designed for compute-intensive applications that require a fast storage system capable of meeting throughput requirements.
- Designed to meet input/output operations per second (IOPS) requirements at scale.
- Is POSIX-compliant, so you can use your current Linux-based applications without having to make any changes.
- Provides a native file system interface and works as any file system does with your Linux operating system.
- Provides read-after-write consistency and supports file locking.
- Integrate FSx for Lustre with Amazon Simple Storage Service (Amazon S3).
- Scale from hundreds to tens of thousands of CPU cores as your compute processing requires.

### 5.2.2 FSx for Lustre features
- High, scalable performance
- Seamless access to data repositories
- Simple and fully managed
- Native-file-system compliant
- Cost optimized
- Secure and compliant

### 5.2.3 FSx for Lustre use cases
- Horizontal – Machine learning
- Amazon SageMaker.
- Artificial intelligence (AI)
- Deep learning.
- Autonomous vehicle simulation.
- AI/ML batch processing. 
- Horizontal – High performance computing
- Vertical – Genomics and life sciences
- Vertical – Media processing and transcoding
- Vertical – Autonomous vehicles
- Vertical – SAS Grid computing

### 5.2.4 FSx for Lustre pricing
- Predictable usage-based pricing.
- Pay only for the resources used.
- No minimum fees are applied or no setup charges are incurred.
- Costs calculated by the number of seconds file system is provisioned.



## 5.3 FSx for Windows File Server


### 5.3.1 FSx for Windows File Server overview
-  Business applications
-  Home directories
-  Web serving
-  Content management
-  Data analytics
-  Software build setups
-  Media processing workloads


### 5.3.2 FSx for Windows File Server features
- Built on Windows Server
- Broadly accessible
- Fully managed
- Performance and scalability
- Security and compliance
- Availability and durability
- Data protection
- Cost effectiveness
- Efficient migration with AWS DataSync

### 5.3.3 FSx for Windows File Server use cases
- Home directories
- Lift-and-shift Windows applications
- Highly available Microsoft SQL Server deployments
- Media workflows
- Web serving and content management
- Data analytics

### 5.3.4 FSx for Windows File Server pricing
- Pricing elements include:
- HDD and SSD storage capacity
- Throughput capacity
- Backups
- Data transfer in and out of FSx for Windows File Server across Availability Zones and VPC peering connections.
- Data transfer out of FSx for Windows File Server to other AWS Regions










# 6. Object Storage: Amazon Simple Storage Service (Amazon S3)
  - Amazon Simple Storage Service (Amazon S3) is an object storage service that offers:
    - Industry-leading scalability.
    - Data availability
    - Security.
    - Performance.
  - For using in:
    - Data lakes
    - Websites
    - Mobile applications
    - Backup and restore
    - Archive
    - Enterprise applications
    - IoT devices
    - Big data analytics 
  - Provides easy-to-use management features in order to:
    - Organize data.
    - Configure finely-tuned access controls.
  - Designed for durability.

## 6.1 Amazon S3 overview
- Designed to make web-scale or cloud-native computing easier.
- Integrates with the widest range of other AWS services.
- Simple web service interface used to store and retrieve any amount of data from anywhere on the web.
- Uses standards-based REST APIs designed to work with any internet-development toolkit. 
- Data is stored as objects within resources called **_buckets_**.
- A single object can be up to 5 terabytes in size.
- Access objects through S3 Access Points or directly through the bucket hostname.
- Include the following capabilities:
- Appending metadata tags to objects.
- Moving and storing data across different S3 storage classes.
- Configuring and enforcing data access controls.
- Securing data against unauthorized users.
- Running big data analytics.
- Monitoring data at the object or bucket levels.
- Viewing storage usage and activity trends across your organization.
- Flat, non-hierarchical structure.
- All objects are stored in S3 buckets and can be organized with shared names called prefixes.
- Provides industry-leading performance for cloud object storage.
- Supports parallel requests.
- Supports at least 3,500 requests per second to add data and 5,500 requests per second to retrieve data.
- Provides strong read-after-write consistency for PUT and DELETE actions on objects in your Amazon S3 bucket in all AWS Regions.
- Read operations on Amazon S3 Select, Amazon S3 access control lists, Amazon S3 object tags, and object metadata (for example, HEAD object) are strongly consistent.

### Buckets
    Resources with data is stored as objects.


## 6.2 Amazon S3 storage classes
- Supports a specific data access level at corresponding costs or geographic location.
- S3 storage classes include:
- S3 Standard for general-purpose storage of frequently accessed data
- S3 Intelligent-Tiering for data with unknown or changing access patterns
- S3 Standard-Infrequent Access (S3 Standard-IA) for less frequently accessed data
- S3 One Zone-Infrequent Access (S3 One Zone-IA) for less frequently accessed data and lower availability requirements
- Amazon S3 Glacier (S3 Glacier) for low-cost archival storage with retrieval time from minutes to hours
- Amazon S3 Glacier Deep Archive (S3 Glacier Deep Archive) for lowest-cost storage with retrieval times up to 12 hours
- Amazon S3 on Outposts for on-premises hybrid data storage and satisfying data residency requirements. 
-  Offers capabilities to manage your data throughout its lifecycle.
-  Use S3 Storage Class Analysis to monitor access patterns across objects to discover data that should be moved to lower-cost storage classes.
-  S3 Lifecycle policies can also be used to expire objects at the end of their lifecycles.
-  


## 6.3 Amazon S3 features
### 6.3.1 Management and monitoring
- Storage management: range of ways to categorize and report on your data.
    - With S3 Batch Operations:
    - Copy objects between buckets
    - Replace object tag sets
    - Modify access controls,
    - Restore archived objects from Amazon S3 Glacier
- Version control: maintain data version control, prevent accidental deletions, and replicate data to the same or different AWS Region.
- Replication: replicate objects and their respective metadata and object tags to one or more destination buckets.
    - S3 Cross-Region Replication (CRR).
    - S3 Same-Region Replication (SRR).
- Retention and compliance: enforce write-once-read-many (WORM) policies with S3 Object Lock.
- Storage monitoring: monitor and control how your S3 resources are being used.

### 6.3.2 Storage analytics and insights
- S3 Storage Lens: delivers organization-wide visibility into object storage usage and activity trends.
- S3 Storage Class Analysis: analyzes storage access patterns to help you determine when to transition less frequently accessed storage to a lower-cost storage class. 



### 6.3.3 Access management and security
- Access management: users have access to only the S3 resources they create.
    - Administrators can grant access to other users by using one or a combination of the following access management features:
    - AWS Identity and Access Management (IAM) to create users and manage their respective access permissions.
    - Access control lists (ACLs) to make individual objects accessible to authorized users.
    - Bucket policies to configure permissions for all objects within a single S3 bucket.
    - S3 Access Points to simplify managing data access to shared datasets by creating access points with names and permissions specific to each application or sets of applications.
    - Query String Authentication to grant time-limited access to others with temporary URLs.
- On-premises connectivity: use VPC endpoints to connect to S3 resources from your Amazon Virtual Private Cloud (Amazon VPC) and from your on-premises environment.
- Encryption: set the default encryption behavior for an S3 bucket.
    - The objects are encrypted using server-side encryption with:
    - Amazon S3 managed keys (SSE-S3).
    - AWS Key Management Service (AWS KMS) keys stored in AWS KMS (SSE-KMS).
- S3 Block Public Access: set of security controls that ensures S3 buckets and objects do not have public access.
- Access Analyzer for S3: feature that monitors your bucket access policies.
- Amazon Macie: discover and protect sensitive data stored in Amazon S3.

### 6.3.4 Data processing and query
- S3 Object Lambda: uses AWS Lambda functions to process the output of a standard S3 GET request automatically.
- Query in place: built-in feature and complimentary services that query data without needing to copy and load it into a separate analytics platform or data warehouse.


## 6.4 Use cases
  - Backup and restore: Build scalable, durable, and secure backup and restore solutions
  - Disaster recovery: Protect critical data, applications, and IT systems.
  - Archive: Retire physical infrastructure and archive data with S3 Glacier and S3 Glacier Deep Archive.
  - Data lakes and big data analytics: Accelerate innovation by building a data lake on Amazon S3, and extract valuable insights using query-in-place, analytics, and machine learning tools.
  - Hybrid cloud storage: Set up private connectivity between Amazon S3 and an on-premises environment with AWS PrivateLink.
  - Cloud-native applications: Build fast, cost-effective mobile and internet-based applications by using AWS services and Amazon S3 to store development and production data.

## 6.5 Pricing
- Pay for only used.
- No minimum fee.
- Six cost components to consider when storing and managing your data:
- Storage pricing.
- Request and data retrieval pricing.
- Data transfer and transfer acceleration pricing.
- Data management and analytics pricing.
- Price to process your data with S3 Object Lambda.
- Amazon S3 pricing varies based on the AWS Region where it resides.



# 7. Resources

## 7.1 Core AWS Storage (web)
  - [Amazon Elastic Block Store (Amazon EBS) ](https://aws.amazon.com/ebs/?nc2=h_ql_prod_st_ebs&ebs-whats-new.sort-by=item.additionalFields.postDateTime&ebs-whats-new.sort-order=desc)
  - [Amazon Elastic File System (Amazon EFS)](https://aws.amazon.com/efs/?nc2=h_ql_prod_st_efs)
  - [Amazon FSx for Windows File Server](https://aws.amazon.com/fsx/windows/?nc2=h_ql_prod_st_fsxw)
  - [Amazon FSx for Lustre](https://aws.amazon.com/fsx/lustre/?nc2=h_ql_prod_st_fsxl)
  - [Amazon Simple Storage Service (Amazon S3)](https://aws.amazon.com/s3/?nc2=h_ql_prod_st_s3)
  - [Amazon S3 Glacier and S3 Glacier Deep Archive](https://aws.amazon.com/s3/glacier/)

## 7.2 Core AWS Storage (documentation)
  - [Amazon Elastic Block Store (Amazon EBS) User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AmazonEBS.html)
  - [Amazon Elastic File System (Amazon EFS) User Guide](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
  - [Amazon FSx for Windows File Server User Guide](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html)
  - [Amazon FSx for Lustre User Guide](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html)
  - [Amazon Simple Storage Service (Amazon S3) User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
  - [Amazon S3 Glacier Developer Guide](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html)

---

Continue to [2. Edge and Hybrid Storage Solutions](2_Edge_and_Hybrid_Storage_Solutions.md)

[Return to Index](../index.md)
Storage Learning Plan > 1. Core AWS Storage Services

[Return to Index](../index.md)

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
Storage Learning Plan > 3. Transferring Your Data to the AWS Cloud

[Return to Index](../index.md)

# 1. Data Transfer and Migration Services Introduction
- AWS offers a wide range of data transfer services to meet your needs and help you get your data into and out of the AWS Cloud.


## 1.1 AWS data transfer and migration services
- Data transfer and migration services are combined to service specific use case and workflow requirements.
- Designed to solve a wide variety of common use case needs:
  - AWS Transfer Family: designed to replace on-premises systems for file transfer workflows.
  - AWS DataSync: synchronizes data between a source data location or service and a destination location or service.
  - AWS Snow Family: provides offline data transfers using physical devices.
  - AWS Application Migration Service (AWS MGN): formerly CloudEndure Migration, provides a migration service between your servers and AWS services.










# 2. AWS Transfer Family
- Provides fully managed support for file transfers directly into and out of:
  - Amazon Simple Storage Service (Amazon S3).
  - Amazon Elastic File System (Amazon EFS).
- AWS Transfer Family supports:
  - Secure File Transfer Protocol (SFTP).
  - File Transfer Protocol Secure (FTPS)
  - File Transfer Protocol (FTP).
- Helps migratin file transfer workflows to AWS by integrating with:
  - Existing authentication systems.
  - Providing DNS routing with Amazon Route 53.
- With your data in Amazon S3 or Amazon EFS, you can use it with AWS services for:
  - Processing.
  - Analytics.
  - Machine learning.
  - Archiving.
  - Home directories and developer tools.
- Get access to:
  - File transfer.
  - Protocol-enabled server in AWS without the need to run any server infrastructure.
- Preserve your existing data exchange processes while taking advantage of:
  - Superior economics.
  - Data durability.
  - Security of Amazon S3 or Amazon EFS.
- From the console, the following actions can be  performed:
  - Select one or more protocols.
  - Configure Amazon S3 buckets or Amazon EFS file systems to store the transferred data.
  - Set up your user authentication.
- Import existing user credentials or integrate an identity provider such as Microsoft Active Directory or LDAP.
- Transfer Family provides the following benefits:
  - A fully managed service that scales in real time to meet your needs.
  - No need to modify your applications or run any file transfer protocol infrastructure.
  - With your data in durable Amazon S3 storage, you can use native AWS services for:
    - Processing.
    - Analytics.
    - Reporting.
    - Auditing.
    - Archival functions.
- Fully managed elastic file system for use with AWS Cloud services and on-premises resources.
- Pay only for the enabled protocols access to endpoint and the amount of data transferred over each of the protocols.

## 2.1 AWS Transfer Family architecture
- Provides a complete solution to replace your existing SFTP, FTPS, and FTP file-transfer workflows.

# TODO!!!!!!!!!!!!!!!!!!!!!

## 2.2 AWS Transfer Family features
- Fully managed highly available infrastructure: fully managed support for file transfers over SFTP, FTPS, and FTP directly into and out of Amazon S3 and Amazon EFS.
- Elastic resources: meet the needs of dynamic workloads with elastic compute infrastructure.
- Supports multiple user authentication methods: supports common user authentication systems, including Microsoft Active Directory and Lightweight Directory Access Protocol (LDAP).
- Data stored natively in AWS Storage services: Store files as objects in your Amazon S3 bucket or Amazon EFS file system.
- Simple user experience: intuitive user interface and API.
- Familiar and comprehensive AWS management services: use IAM for security and identity management and Amazon CloudWatch for monitoring, and event triggers to start post-upload processing. 

## 2.3 AWS Transfer Family use cases
- Sharing and receiving files internally and with third parties: provides protocol options, integration with existing identity providers, and network access controls, so there are no changes to your users.
- Data distribution made secure and easy: multiple protocols to access data in Amazon S3 or Amazon EFS, and provides access control mechanisms and flexible folder structures.
- Shared data lakes: set up your partner teams to transfer data securely into your Amazon S3 bucket or Amazon EFS file system over the chosen protocols.

## 2.4 AWS Transfer Family pricing
- Pay for only the protocols you have enabled for access to your endpoint and the amount of data transferred over each of these protocols.
- No upfront costs nor resources you have to manage yourself. 
- Select the protocols, identity provider, and endpoint configuration to enable transfers over the chosen protocols.
- Billed on an hourly basis for each of the protocols enabled to access your endpoint, until the time you delete it.
- Also billed based on the amount of data (gigabytes) uploaded and downloaded over each of the protocols. 










# 3 AWS DataSync
- Online data transfer service.
- Simplifies, automates, and accelerates moving data between on-premises storage systems and AWS Storage services.
- It also transfers data between AWS Storage services. 
- It can be used to:
  - Migrate active datasets to AWS.
  - Archive data to free up on-premises storage capacity.
  - Replicate data to AWS for business continuity.
  - Transfer data to the cloud for analysis and processing. 

## 3.1 AWS DataSync overview
- Provides built-in security capabilities.
- Optimizes use of network bandwidth.
- Automatically recovers from network connectivity failures.
- Provides control and monitoring capabilities, as:
  - Data transfer scheduling
  - Granular visibility into the transfer process through Amazon CloudWatch Metrics, logs, and events.

- It can copy data between the following systems:
    - Network File System (NFS) shares
    - Server Message Block (SMB) shares
    - Self-managed object storage
    - AWS Snowcone
    - Amazon S3 buckets
    - Amazon EFS file systems
    - Amazon FSx for Windows File Server file systems

## 3.2 AWS DataSync features
- Automatic infrastructure management: comes with built-in monitoring and retry mechanisms and granular control over the portion of network bandwidth used to transfer your data.
- Data encryption and validation: data is encrypted in transit with Transport Layer Security (TLS). DataSync supports using default encryption for the following:
    - S3 buckets.
    - Amazon EFS file system encryption of data at rest.
    - Amazon FSx for Windows File Server encryption at rest and in transit.
- Data transfer scheduling: comes with a built-in scheduling mechanism.
- File system integration and metadata preservation: connects to your existing storage systems using the open standard NFS and SMB protocols, or to your self-managed object storage, using the Amazon S3 API.
- Integration with AWS infrastructure and management services: works natively with AWS security, monitoring, and audit services to make data movement simpler.
- Monitoring and auditing with Amazon CloudWatch and AWS CloudTrail: with Amazon CloudWatch, you can monitor the status of any DataSync transfers currently in progress and check the history of previous data transfers.

## 3.3 AWS DataSync use cases
- Data migration: move active datasets rapidly over the network into Amazon S3, Amazon EFS, or Amazon FSx for Windows File Server.
- Data protection: replicate files into any Amazon S3 storage class, selecting the most cost-effective storage class.
- Archiving cold data: move large amounts of cold data directly to durable and secure long-term storage such as Amazon S3 Glacier or Amazon S3 Glacier Deep Archive.
- Data processing for edge and hybrid workloads: speed up your critical hybrid workflows.

## 3.4 AWS DataSync pricing
- Predictable, usage-based pricing.
- Pay for only the amount of data copied.
- Costs are based on a flat per-gigabyte fee for the use of network acceleration technology, managed cloud infrastructure, data validation, and automation capabilities










# 4 AWS Snow Family

## 4.1 AWS Snow Family for data transfer
- Offers physical devices and capacity points, most with built-in computing capabilities. 
- Physically transport up to exabytes of data into and out of AWS.
- AWS owns and manages Snow Family devices.
- Devices integrate:
  - AWS security.
  - monitoring.
  - Storage management.
  - Computing capabilities.

### 4.1.1 AWS Snowcone
- The smallest member of the AWS Snow Family of edge computing and data transfer devices.
- Portable, rugged, and secure.
- Collect, process, and move data to AWS.
  - Offline by shipping the device.
  - Online with AWS DataSync.
- Stores data securely in edge locations.

### 4.1.2 AWS Snowball
- Data migration and edge computing device.
- Comes in three device options:
  - AWS Snowball Edge Storage Optimized without compute.
  - AWS Snowball Edge Storage Optimized with compute.
  - AWS Snowball Edge Compute Optimized.
- For most data transfer jobs, Storage Optimized device options are the primary devices selected.

### 4.1.3 AWS Snowmobile
- Moves up to 100 PB of data in a 45-foot long ruggedized shipping container.
- Ideal for multi-petabyte or exabyte-scale digital media migrations and data center shutdowns.
- Arrives at your site and appears as a network-attached data store for more secure, high-speed data transfer.
- After data is transferred to the Snowmobile, it is driven back to an AWS Region where the data is loaded into Amazon S3.
- Tamper-resistant, waterproof, and temperature controlled with multiple layers of logical and physical security.
- Security includes encryption, fire suppression, dedicated security personnel, GPS tracking, alarm monitoring, 24/7 video surveillance, and an escort security vehicle during transit.

## 4.2 Data transfer jobs
- AWS Snowcone and AWS Snowball Edge functionality is highly dependent upon the job type selected.
- The following are the job types:
  - Local compute and storage job: used when edge computing with local storage is the primary use case. No data is imported into Amazon S3 on device return.
  - Import to Amazon S3 job: data is import to Amazon S3 bucket when Snow device is returned.
  - Export from Amazon S3 job: allows for exporting data to on-premises storage location from Amazon S3 bucket.

## 4.3 AWS Snowmobile features
- Fast transfer even at massive scale: move 100 PB of data in as little as a few weeks, plus transport time.
- Strong encryption: data is encrypted with keys provided before it is written to Snowmobile. All data is encrypted with 256-bit encryption.
- Rugged, durable, and more secure: tamper-resistant, water-resistant, and temperature controlled.
- Customized for your needs: AWS will work with you to help make sure that all your needs are factored in before AWS Snowmobile arrives on site.
- Massively scalable: can transport up to 100 petabytes of data in a single trip.
- Easy data retrieval: offers a fast and inexpensive way to make sure that data can be quickly transferred both into and out of AWS.

## 4.4 AWS Snowmobile use case and case study
- Cloud data migration: offline data transfer with AWS Snowball Edge can overcome the challenge of limited bandwidth.
- DigitalGlobe Case Study: Moving Petabytes of Data Using Snowmobile.

## 4.5 AWS Snow Family for data transfer pricing
- Pay only for what is used.
- Pay a device rental fee for the time you have the device on site. 
- On-demand pricing includes a service fee per job.
- Pricing includes a base number of days of device use and a per-day fee for every additional day you use the device before sending it back to AWS.










# 5. AWS Application Migration Service (CloudEndure Migration)
- Formerly CloudEndure Migration.
- Minimizes time-intensive, error-prone manual processes by automatically converting source servers from physical, virtual, or cloud infrastructure to run natively on AWS.
- Use the same automated process for a wide range of applications.
- By launching nondisruptive tests before migrating, you can be confident that your most critical applications, such as SAP, Oracle, and SQL Server, will work efficiently on AWS.

## 5.1 When to use AWS Application Migration Service
- Primary migration service recommended for lift-and-shift migrations to AWS.
- Migrate your on-premises applications from both physical and virtual infrastructure in to AWS.
- Supports migrations from VMware vSphere, Microsoft Hyper-V, Amazon EC2, and other clouds to AWS.
- Migrate all your applications and databases that run on supported versions of Windows and Linux operating systems.

### 5.1.1 Main differences between AWS Application Migration Service and CloudEndure Migration 
- AWS MGN provides similar capabilities as CloudEndure Migration, but it is available on the AWS Management Console.
- AWS MGN can integrate easily with other AWS services, such as AWS CloudTrail, Amazon CloudWatch, and IAM.


## 5.2 How AWS Application Migration Service works
- Agent installation:
  - Implementation begins by installing the AWS Replication Agent on your source servers.
  - After the agent is installed, you can view and define replication settings.
  - AWS MGN uses these settings to create and manage a Staging Area Subnet.
- Continuous replication: Replication Servers receive data from the agent running on your source servers and write this data to the staging Amazon EBS volumes.
- Testing and cutover: AWS MGN converts your source servers to boot and run natively on AWS automatically.

## 5.3 AWS Application Migration Service pricing
- For each source server that you want to migrate, you can use AWS MGN for a free period of two 160 hours, which is 90 days when used continuously.
- The free period starts as soon as you install the AWS Replication Agent on your source server and continues during active source server replication.









# 6. Resources

## 6.1 Data transfer services (web)
- [AWS Transfer Family](https://aws.amazon.com/aws-transfer-family/?nc2=h_ql_prod_mt_sftp&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
- [AWS DataSync](https://aws.amazon.com/datasync/?nc2=h_ql_prod_mt_ds&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
- [AWS Snow Family](https://aws.amazon.com/datasync/?nc2=h_ql_prod_mt_ds&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
  - [AWS Snowball Edge](https://aws.amazon.com/snowball/?nc=sn&loc=4&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
  - [AWS Snowcone](https://aws.amazon.com/snowcone/?nc=sn&loc=3&whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc)
  - [AWS Snowmobile](https://aws.amazon.com/snowmobile/?nc=sn&loc=5)
- [AWS Application Migration Service (CloudEndure Migration)](https://aws.amazon.com/application-migration-service/?nc2=h_ql_prod_mt_ams)

## 6.2 Data transfer services (documentation)
- [AWS Transfer Family User Guide](https://docs.aws.amazon.com/transfer/latest/userguide/what-is-aws-transfer-family.html)
- [AWS DataSync User Guide](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)
- [AWS Snow Family documentation](https://docs.aws.amazon.com/snowball/?id=docs_gateway)
- [AWS Snowball Edge Developer Guide](https://docs.aws.amazon.com/snowball/latest/developer-guide/whatisedge.html)
- [AWS Snowcone User Guide](https://docs.aws.amazon.com/snowball/latest/snowcone-guide/snowcone-what-is-snowcone.html)
- [AWS Application Migration Service (CloudEndure Migration) User Guide](https://docs.aws.amazon.com/mgn/latest/ug/what-is-application-migration-service.html)

---

Continue to [4. Protecting Your Data in the AWS Cloud](4_Protecting_Your_Data_in_the_AWS_Cloud.md)

[Return to Index](../index.md)
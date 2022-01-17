  - Core storage services and other closely associated services
  - Quickly provision the storage that is best suited for application.
  - Provision storage to do the following:
    - Test new applications
    - Test use cases
    - Try different storage services for your existing ones
  - When finished, storage resources can be deleted. 

  ## 2.1 AWS Storage services
  - Block storage: dedicated, low-latency storage for each host.
    - Amazon EBS: used to attach to Amazon Elastic Compute Cloud (Amazon EC2) instances.
  - File storage: access shared files and require a file system.
    - Amazon EFS: multi-Availability Zone file storage service that uses NFS access protocol. 
    - Amazon FSx for Windows File Server: built using Windows File Server. The access protocol is Server Message Block (SMB).
    - Amazon FSx for Lustre: built using the Lustre file system and is designed for high performance computing (HPC) and machine learning (ML) workloads.
  - Object storage: applications developed in the cloud often take advantage of object storage's vast scalability and metadata characteristics.
    - Amazon S3: object storage in the AWS Cloud.
    - Amazon S3 Glacier: used for archival storage at a lower cost per gigabyte (GB).
  ## 2.2 Edge and hybrid cloud storage services
  - Edge – Local compute and storage: use compute resources and storage services even when disconnected from the AWS Cloud.
  - Hybrid – On-premises cloud storage: provided as part of an AWS Outposts implementation and includes Amazon EBS and Amazon S3 storage services. 
  - Hybrid – On-premises gateways: connects on-premises users and applications using a software appliance with cloud-based storage.
  ## 2.3 Data transfer and migration services
  - File transfer services: fully managed support for file transfers directly into and out of Amazon S3 or Amazon EFS. It includes support for:
    - Secure File Transfer Protocol (SFTP).
    - File Transfer Protocol over SSL (FTPS).
    - File Transfer Protocol (FTP).
  - Data synchronization and online transfer services: online data transfer service that simplifies, automates, and accelerates moving data between on-premises storage systems and AWS Storage services and between AWS Storage services. Used for the following operations:
    - Migrate active datasets to AWS.
    - Archive data to free up on-premises storage capacity.
    - Replicate data to AWS for business continuity.
    - Transfer data to the cloud for analysis and processing.
    
    DataSync can copy data between the following resources or services:
    - Network File System (NFS) shares
    - SMB shares
    - Self-managed object storage
    - AWS Snowcone
    - Amazon S3 buckets
    - Amazon EFS file systems
    - Amazon FSx for Windows File Server file systems
  - Offline data transfer and migration services: performed using AWS Snow Family devices
  - Migration services: AWS Application Migration Service (AWS MGN), which includes CloudEndure Migration, is a highly automated lift-and-shift (rehost) solution.
  ## 2.4 Data protection services
  - Backup and archive: Using AWS Backup, you can centralize and automate data protection across AWS services.
  - Snapshots: create backup copies of your data. Snapshots are stored in a protected part of Amazon S3 as part of the managed service.
  - Replication: available built-in feature for some of the core storage services. Increases availability and protects your data by creating additional copies.
  - Disaster recovery services: cost-effective disaster recovery option for your on-premises servers and applications.

# 2.5 AWS Storage services portfolio

Core storage services
- Block.
  - Amazon EBS
- File.
  - Amazon EFS.
  - Amazon FSx for Windows File Server.
  - Amazon FSx for Lustre.
- Object.
  - Amazon S3.
  - Amazon S3 Glacier.


Edge and hybrid cloud storage and migration services
  - AWS Snow Family.
  - AWS Outposts.
  - AWS Storage Gateway.

Data transfer and migration services
  - AWS Transfer Family.
  - AWS DataSync.
  - AWS Snow Family.
  - Application Migration Services.

Data protection services
  - AWS Backup.
  - Native service snapshots.
  - CloudEndure Disaster Recovery.
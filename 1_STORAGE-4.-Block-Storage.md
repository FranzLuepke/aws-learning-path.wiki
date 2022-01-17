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
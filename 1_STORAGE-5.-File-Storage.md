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
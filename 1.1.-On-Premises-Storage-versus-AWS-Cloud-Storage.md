- Organizations that take the time to identify where and how their data is stored, have a head start in moving their existing workloads to the AWS Cloud.

## 1.1 Why organizations move to the cloud
- Increase organizational agility:
    - On-premise: Resources are required to make changes to on-premises storage infrastructure.
    - Cloud: solutions to address the on-premises storage agility challenges.
- Accelerate ability to innovate:
  - Test and development environment must be flexible to try different designs and workflows and make changes as needed.
- Strengthen security:
    - On-premises: often not uniformly secured from external or internal access.
    - Cloud: inherit all of the controls, tools, best practices, and certifications designed for even the most security-conscious organizations. 
- Reduce costs:
  - With cloud storage, you do not have to purchase hardware, provision storage, or provide capital for "someday" scenarios.
- Operational expense versus capital investment:
  - Shifting expenses from fixed or variable costs to ongoing costs.

## 1.2 Comparison of storage use: What you pay for
- When you acquire new or additional on-premises storage systems:
  -  You purchase the total raw capacity for the system.
  -  Need to host the system in your data center.
  -  Maintain the total capacity.
- With AWS Storage:
  - Add new or expand storage services on demand.
  - AWS hosts and maintains the underlying systems in their data centers. 

### 1.2.1 On-premises storage capacity
- Work backwards from the capacity you need to store your data and provide for growth and performance overhead.
- Purchase the total raw capacity to meet your requirements.
- Anticipate capacity growth.

#### Raw capacity
    The purchased total capacity.

#### Formated capacity
    Intended for:
      - Hardware failure protection overhead.
      - Drive formatting.
      - Operating system overhead.

#### Allocated capacity
    Intended for: 
        - Data protection services, such as snapshots.
        - Add space for performance overhead.

#### Actual data capacity
    Capacity that is actually going to be used. An extra capacity has to be allocated for data growth.



## 1.3 Capacity overhead in AWS Cloud
  - You still have to provision more space to accommodate the following elements in AWS:
    - Formatting.
    - File system.
    - Hardware failure protection.
    - Data protection.
    - Operating system overhead.
  - However, AWS absorbs and manages the extra capacity requirements. AWS considers the systems and maintenance overhead when determining pricing for the storage service. 

## 1.4 Primary AWS storage types
### 1.4.1 Block storage
- Raw storage in which the hardware storage device or drive is a disk or volume that is formatted and attached to the compute system for use.
- Storage is formatted into predefined continuous segments on the storage device, called _**blocks**_.
- Storage devices can be:
  - Hard disk drives (HDDs)
  - Solid state drives (SSDs)
  - Newer types of storage devices:
    - Non-Volatile Memory Express (NVMe).
- It can deploy block storage on storage area network (SAN) systems.
  
#### Blocks
    The basic fixed storage units used to store data on the device.


### 1.4.2 File storage
- Built on top of block storage.
- Serving a:
  - File share.
  - File server.
- The two most common storage protocols for file storage are:
  - Server Message Block (SMB).
  - Network File System (NFS).
- Use network protocols to communicate with remote computers and servers.
- Use server resources or share, open, and edit files.
- The file system can be:
  - Windows Server.
  - Linux.
  - Specialized operating system used on:
    - Network Attached Storage (NAS) devices.
    - Clustered NAS systems.  


#### File storage
    The primary use of storing data as files typically in a directory tree hierarchy.


### 1.3.3 Object storage
- Built on top of block storage.
- Does not differentiate between types of data.
- Type of data or the file type becomes part of the data's metadata.
    
#### Object storage
    Comes from the primary use of storing the data within a binary object.

#### Object
    Made up of a larger set of blocks organized by using a predetermined size. For example, one object storage system uses binary object sizes of 128 megabytes (MB). Smaller files or data are stored at a binary level within the object. Larger data files are stored by spreading the data across multiple objects.
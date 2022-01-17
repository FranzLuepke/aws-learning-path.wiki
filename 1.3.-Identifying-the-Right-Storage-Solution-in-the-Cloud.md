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
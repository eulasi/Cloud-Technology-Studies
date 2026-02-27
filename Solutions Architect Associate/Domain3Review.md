# AWS SAA-C03 Domain 3: Design High-Performing Architectures - Terms & Definitions

## Core Performance Concepts

**High-Performing Architectures**
- Systems optimized across compute, storage, database, networking, and data ingestion layers. Used to achieve optimal performance through data-driven selection of patterns and AWS-specific optimization features.

**Performance Layers**
- Five key areas to optimize: compute, storage, database, networking, and data ingestion/transformation. Used to systematically evaluate and improve architecture performance across all components.

**Benchmarking and Load Testing**
- Process of measuring system performance under various conditions to guide optimization. Used to make data-driven decisions about architecture patterns and service configurations.

**Data-Driven Approach**
- Making architectural decisions based on actual performance metrics rather than organizational defaults. Used to select optimal solutions for specific workload requirements.

## Storage Performance (Task Statement 3.1)

**Storage Types: Object, Block, and File**
- Three fundamental storage categories with different access methods and performance characteristics. Choose based on access patterns, throughput requirements, and update frequency.

**Amazon S3 Performance**
- Object storage with virtually unlimited scalability and 99.999999999% durability. Used for big data, backups, and content distribution with automatic scaling.

**S3 Storage Classes**
- Different tiers optimizing cost and performance: Standard, Intelligent-Tiering, Infrequent Access, Glacier. Used to match storage costs with access patterns and retrieval requirements.

**S3 Multi-Part Uploads**
- Feature for uploading large objects in parts for improved performance and reliability. Used for files over 100MB to enable parallel uploads and resume capability.

**S3 Transfer Acceleration**
- Feature using CloudFront edge locations to accelerate uploads to S3. Used for long-distance transfers and improving upload performance from remote locations.

**S3 Global Resilience**
- S3 is globally resilient service with regional data storage tolerating AZ failures. Used to understand that data is region-specific but service is globally available.

**Amazon EBS (Elastic Block Store)**
- Block storage for EC2 instances with various volume types and performance levels. Used for persistent storage requiring low latency and high IOPS.

**EBS Volume Types**
- Different types including gp3, gp2 (general purpose SSD), io2, io1 (provisioned IOPS SSD), st1 (throughput optimized HDD), sc1 (cold HDD). Choose based on IOPS, throughput, and cost requirements.

**EBS Volume Scaling**
- Manual process of modifying volume type, size, and IOPS while in production. Used to increase capacity without downtime but requires manual intervention.

**EBS Snapshots**
- Point-in-time backups of EBS volumes stored in S3 for regional resilience. Used for backup, disaster recovery, and creating new volumes from existing data.

**Amazon EFS (Elastic File System)**
- Managed NFS file system that automatically scales as files are added or removed. Used for shared storage across multiple Linux instances with no capacity planning needed.

**EFS Performance Modes**
- General Purpose for latency-sensitive workloads; Max I/O for higher aggregate throughput. Used to optimize performance based on application requirements.

**EFS Lifecycle Policies**
- Automatic transition of files between storage classes based on access patterns. Used to optimize costs by moving infrequently accessed files to cheaper storage tiers.

**Amazon FSx for Windows**
- Fully managed Windows file system supporting SMB protocol and NTFS. Used for Windows instances requiring shared file storage with Active Directory integration.

**Amazon FSx for Lustre**
- High-performance file system for compute-intensive workloads. Used for HPC, machine learning, and media processing requiring high throughput.

**AWS Storage Gateway**
- Hybrid cloud storage service connecting on-premises environments to AWS. Used for backup, archiving, and disaster recovery in hybrid architectures.

**Storage Capacity Planning**
- Understanding upper bounds and growth projections for storage solutions. Used to select services that can scale to meet future requirements.

**Low-Latency Storage**
- EBS volumes provide extremely low latency with configurable performance. Used for applications requiring fast data access like databases and transactional systems.

## Compute Performance (Task Statement 3.2)

**Compute Forms: Instances, Containers, Functions**
- Three primary compute models with different management and scaling characteristics. Choose based on workload requirements, operational preferences, and scaling needs.

**Amazon EC2 Instance Families**
- Different instance types optimized for specific workloads: compute-optimized, memory-optimized, storage-optimized, GPU instances. Choose based on application resource requirements.

**EC2 Instance Types**
- Specific configurations within families varying in CPU, memory, storage, and network capacity. Used to match instance capabilities with application performance needs.

**Virtualization Fundamentals**
- Understanding how virtual servers share physical hardware resources. Used to comprehend EC2 instance behavior and resource allocation.

**Amazon ECS (Elastic Container Service)**
- Container orchestration service with two launch types: EC2 and Fargate. Used to run containerized applications with varying levels of infrastructure control.

**ECS with EC2 vs Fargate**
- EC2 launch type provides infrastructure control; Fargate is serverless. Use EC2 for custom configurations, Fargate for operational simplicity.

**Amazon EKS (Elastic Kubernetes Service)**
- Managed Kubernetes service for container orchestration. Used when Kubernetes-specific features are required or existing Kubernetes expertise exists.

**Container Integration**
- Using Application Load Balancers for port mapping and service discovery. Used to expose containerized applications and distribute traffic.

**AWS Lambda**
- Serverless compute service executing code in response to events without managing servers. Used for event-driven workloads, APIs, and data processing with 15-minute execution limit.

**Lambda Runtimes**
- Supported languages including Python, Java, Node.js, Go, .NET. Used to execute code in preferred programming language.

**Lambda Execution Limits**
- 15-minute maximum execution time and memory limits up to 10GB. Used to understand when Lambda is appropriate vs. other compute options.

**AWS Step Functions**
- Serverless workflow orchestration service for coordinating multiple Lambda functions. Used for long-running processes exceeding Lambda's 15-minute limit.

**Lambda@Edge**
- Running Lambda functions at CloudFront edge locations globally. Used to improve responsiveness and performance for global applications.

**Decoupling Compute Components**
- Using SQS and Elastic Load Balancing to enable independent scaling. Used to prevent tight coupling and allow components to scale based on their specific needs.

## Monitoring and Scaling

**Amazon CloudWatch Metrics**
- Time-series data about AWS resources and applications. Used to monitor performance and trigger scaling actions.

**CloudWatch Alarms**
- Automated notifications and actions based on metric thresholds over time. Used to trigger scaling, send notifications, or execute remediation workflows.

**CloudWatch Dashboards**
- Customizable views of metrics and alarms for operational visibility. Used to monitor system health and performance in real-time.

**Custom Metrics**
- User-defined metrics sent to CloudWatch for monitoring. Used for application-specific measurements like memory usage not available by default.

**EC2 Auto Scaling Metrics**
- Metrics used to trigger scaling actions including CPU utilization, network traffic, and custom metrics. Choose based on application bottlenecks and scaling requirements.

**ELB Metrics for Scaling**
- Load balancer metrics like HealthyHostCount and SurgeQueueLength. Used to scale based on application-level health and request queuing.

**Scaling Metrics Selection**
- Choosing appropriate metrics based on application characteristics and bottlenecks. Used to ensure scaling actions align with actual performance needs.

## EC2 Auto Scaling Configuration

**Launch Configurations**
- Templates defining instance configuration for Auto Scaling groups. Used to specify AMI, instance type, security groups, and other launch parameters.

**Auto Scaling Group Capacity**
- Minimum, maximum, and desired number of instances in scaling group. Used to define scaling boundaries and target capacity.

**Auto Scaling Policies**
- Rules defining when and how to scale: target tracking, step scaling, simple scaling. Choose based on scaling responsiveness and complexity requirements.

**Target Tracking Scaling**
- Policy maintaining specific metric at target value like 70% CPU utilization. Used for simple, automatic scaling based on single metric.

**Step Scaling**
- Policy with multiple scaling adjustments based on alarm breach size. Used for more granular control over scaling actions.

**Simple Scaling**
- Basic policy adding or removing fixed number of instances. Used for straightforward scaling scenarios with single adjustment.

## Database Performance (Task Statement 3.3)

**Purpose-Built Database Engines**
- Specialized databases for specific use cases: relational, key-value, document, in-memory, graph, time-series, ledger. Choose based on data model and access patterns.

**Database Selection Criteria**
- Availability, consistency, partition tolerance, latency, durability, scalability, and query capability. Used to select optimal database for specific requirements.

**Amazon RDS Read Replicas**
- Asynchronous database copies for read scaling and cross-region disaster recovery. Used to offload read traffic from primary database.

**Read Replicas vs Multi-AZ**
- Read replicas provide read scaling; Multi-AZ provides high availability without read scaling. Multi-AZ standby cannot be accessed directly.

**Amazon Aurora Architecture**
- Cluster-based architecture with shared storage across multiple AZs. Used for better performance, availability, and faster provisioning than standard RDS.

**Aurora Cluster Components**
- Single primary instance plus zero or more read replicas. Used to provide both read scaling and high availability.

**Aurora Shared Cluster Volume**
- Storage layer separate from compute providing six copies across three AZs. Used for faster provisioning, improved availability, and better performance.

**Aurora Read Replicas**
- Provide both read scaling and high availability benefits unlike RDS read replicas. Used to improve both performance and resilience simultaneously.

**Database Engine Selection**
- Choosing between PostgreSQL, MySQL, MariaDB, Oracle, SQL Server based on requirements. Consider compatibility, features, and performance characteristics.

**Amazon DynamoDB Performance**
- NoSQL database with consistent single-digit millisecond latency at any scale. Used for high-volume applications requiring predictable performance.

**DynamoDB Replication**
- Data automatically replicated across multiple storage nodes within region. Used to provide high availability and durability without configuration.

**DynamoDB Features**
- Automatic backups, point-in-time recovery, encryption at rest, event-driven integration. Used for comprehensive data protection and integration capabilities.

**RDS vs Aurora for Regional Failover**
- RDS handles single AZ failure; Aurora Global Database spans multiple regions. Use Aurora for cross-region disaster recovery requirements.

**Amazon ElastiCache**
- Managed in-memory cache supporting Redis and Memcached engines. Used to reduce database load and improve application response times.

**ElastiCache Engines**
- Redis for advanced data structures and persistence; Memcached for simple caching. Choose based on feature requirements and use case complexity.

**DynamoDB Accelerator (DAX)**
- In-memory cache specifically for DynamoDB with microsecond latency. Used to dramatically improve DynamoDB read performance.

**DAX Caches**
- Item cache for individual items; query cache for query results. Used to cache different access patterns efficiently.

**ElastiCache vs DAX**
- ElastiCache for general caching; DAX specifically for DynamoDB. Use DAX when working with DynamoDB, ElastiCache for other data sources.

**RDS Proxy Benefits**
- Connection pooling reducing database stress and improving scalability. Used for applications with many short-lived connections like Lambda functions.

**RDS Proxy Connection Management**
- Maintains pool of established connections reducing connection overhead. Used to support large numbers of connections without overwhelming database.

**Database Capacity Planning**
- Selecting appropriate instance types, sizes, and storage configurations. Used to ensure database can handle current and future workload requirements.

**RDS Storage Auto Scaling**
- Automatic storage capacity increases based on usage. Used for unpredictable workloads but won't scale if maximum threshold would be exceeded.

**Aurora Serverless**
- On-demand auto-scaling Aurora configuration scaling compute based on application needs. Used for infrequent, intermittent, or unpredictable workloads.

**Aurora Capacity Units (ACUs)**
- Compute and memory capacity units for Aurora Serverless. Used to define minimum and maximum capacity with automatic scaling between values.

**Aurora Serverless Pause**
- Ability to pause cluster during inactivity paying only for storage. Used for significant cost savings during periods of no activity.

## Network Performance (Task Statement 3.4)

**Network Performance Factors**
- Bandwidth, latency, jitter, and throughput affecting application performance. Used to select appropriate networking solutions and configurations.

**Enhanced Networking**
- Higher bandwidth, higher packet per second performance, lower latency. Used for network-intensive applications requiring maximum performance.

**EBS-Optimized Instances**
- Dedicated bandwidth for EBS I/O separate from network traffic. Used to ensure consistent storage performance.

**Network Optimization Features**
- S3 Transfer Acceleration, CloudFront, Route 53 latency routing, VPC endpoints, Direct Connect, Global Accelerator. Choose based on specific performance requirements.

**Network Distance Reduction**
- Placing resources close to users and using edge services. Used to minimize latency and improve user experience.

**Cross-Region Network Design**
- Deploying resources in multiple regions for global performance. Used to serve users from geographically closer locations.

**Placement Groups**
- Logical grouping strategies: cluster (low latency), partition (fault isolation), spread (distinct hardware). Used to optimize network performance for specific workload requirements.

**VPC Design for Performance**
- Building VPCs with appropriate subnets, routing, and connectivity. Used to create secure, high-performance network foundation.

**Hybrid Network Connectivity**
- Connecting on-premises data centers to AWS VPCs privately. Used for secure, high-performance hybrid architectures.

**AWS Site-to-Site VPN**
- Encrypted connection over internet between on-premises and AWS. Used for secure connectivity when dedicated connection isn't required.

**AWS Direct Connect**
- Dedicated network connection bypassing internet for consistent performance. Used for high-bandwidth, low-latency requirements and reduced costs.

**VPN vs Direct Connect**
- VPN uses internet with variable performance; Direct Connect provides dedicated bandwidth. Choose based on performance requirements, data volume, and cost.

**AWS Transit Gateway**
- Central hub connecting multiple VPCs and on-premises networks. Used to simplify network architecture and reduce peering connections.

**AWS Cloud Hub**
- Hub-and-spoke model for connecting multiple remote networks. Used to create centralized connectivity for distributed locations.

**VPC Peering**
- Direct connection between two VPCs for private communication. Used for simple VPC-to-VPC connectivity within or across accounts.

**AWS PrivateLink**
- Private connectivity to services without exposing traffic to internet. Used to securely access services across VPCs without peering overhead.

**VPC Endpoints**
- Private connections to AWS services without internet gateway or NAT. Used to keep traffic within AWS network for S3, DynamoDB, and other services.

**Gateway Endpoints**
- VPC endpoints for S3 and DynamoDB using route table entries. Used to access public AWS services from private subnets without NAT.

**Amazon Route 53 Routing Policies**
- Different routing strategies: simple, weighted, latency-based, failover, geolocation, geoproximity, multivalue. Choose based on traffic distribution requirements.

**Route 53 Geoproximity Routing**
- Routes traffic based on geographic location of users and resources. Used to direct users to nearest regional endpoint.

**Route 53 Latency Routing**
- Routes traffic to region providing lowest latency. Used to optimize performance for global applications.

**AWS Global Accelerator**
- Service improving application performance using AWS global network. Used to route traffic through optimal paths with automatic failover.

**Amazon CloudFront for Performance**
- CDN caching content at edge locations closer to users. Used to reduce latency and improve content delivery performance.

**CloudFront Use Cases**
- Static and dynamic content delivery, video streaming, API acceleration. Used to improve performance for various content types.

## Data Transfer and Migration

**Data Transfer Services**
- AWS DataSync, Snow Family, Transfer Family, Database Migration Service. Choose based on data volume, type, source, and destination.

**AWS DataSync**
- Automated data transfer between on-premises and AWS storage services. Used for one-time migrations and ongoing synchronization.

**AWS Snow Family**
- Physical devices for massive data transfers: Snowcone, Snowball, Snowmobile. Used when network transfer is impractical due to volume or bandwidth.

**AWS Transfer Family**
- Managed file transfer service supporting SFTP, FTPS, FTP. Used for secure file transfers without managing infrastructure.

**AWS Database Migration Service (DMS)**
- Service for migrating databases to AWS with minimal downtime. Used for homogeneous and heterogeneous database migrations.

**Data Transfer Service Selection**
- Choosing appropriate service based on data amount, type, and migration timeline. Consider network bandwidth, security requirements, and cost.

## Load Balancing

**Load Balancer Types**
- Application Load Balancer (Layer 7), Network Load Balancer (Layer 4), Gateway Load Balancer. Choose based on OSI layer and protocol requirements.

**Application Load Balancer (ALB)**
- Layer 7 load balancer for HTTP/HTTPS with content-based routing. Used for web applications requiring advanced routing features.

**Network Load Balancer (NLB)**
- Layer 4 load balancer for TCP/UDP with ultra-low latency. Used for high-performance applications requiring millions of requests per second.

**Gateway Load Balancer**
- Layer 3 load balancer for deploying third-party virtual appliances. Used for firewalls, intrusion detection, and deep packet inspection.

**OSI Model for Load Balancers**
- Understanding which layer each load balancer operates at. Used to select appropriate load balancer for protocol and routing requirements.

**Load Balancer Integration**
- Combining load balancers with Auto Scaling for health checks and traffic distribution. Used to improve application awareness and automated scaling.

## High Availability at Scale

**Self-Healing Environments**
- Systems automatically detecting and recovering from failures. Used to maintain availability without manual intervention.

**Single Point of Failure Elimination**
- Designing redundancy for all critical components. Used to ensure no single component failure causes system outage.

**Automated Monitoring and Failover**
- Using CloudWatch, health checks, and automated responses. Used to detect and respond to failures quickly.

**Active-Standby Configuration**
- Load balancer cluster with backup ready to take over. Used for high availability with automatic failover.

**Route 53 Health Checks**
- DNS-level health monitoring routing traffic to healthy endpoints. Used for global failover and application monitoring.

**Multi-Service High Availability**
- Combining Auto Scaling, CloudWatch Events, Route 53, and Lambda. Used to create comprehensive high availability solutions.

## Serverless Scalability

**Global Serverless Architecture**
- Using S3, Route 53, DynamoDB Global Tables, Lambda for worldwide scale. Used to handle extreme volumes while minimizing costs.

**S3 Static Website Hosting**
- Hosting static content directly from S3 buckets. Used for highly scalable, low-cost website hosting.

**DynamoDB Global Tables**
- Multi-region, multi-master replication for low latency worldwide. Used for global applications requiring local read/write access.

**Route 53 Latency and Failover**
- Combining routing policies for optimal performance and resilience. Used to direct traffic to best-performing healthy endpoint.

**CloudFront with S3**
- Adding CDN layer for improved performance, reliability, and security. Used to cache content globally and reduce origin load.

**S3 Multi-Region Access Points**
- Global Accelerator feature for S3 spanning buckets across regions. Used to improve website security, reliability, and performance.

## Data Ingestion and Transformation (Task Statement 3.5)

**Data Ingestion**
- Process of collecting, curating, and preparing data from source systems. Used to move data to AWS for storage, analytics, and machine learning.

**Homogeneous Data Ingestion**
- Moving data to destination in same format as source. Focus on transfer speed, data protection, and automation.

**Heterogeneous Data Ingestion**
- Transforming data as it's ingested to meet destination requirements. Focus on data type conversion and deriving new attributes.

**ETL Services**
- Extract, Transform, Load services like Athena, EMR, and Glue. Used to process and transform data for analytics.

**Amazon Athena**
- Serverless query service analyzing data in S3 using SQL. Used for ad-hoc analysis without managing infrastructure.

**Amazon EMR (Elastic MapReduce)**
- Managed big data platform using Spark, Hadoop, and other frameworks. Used for large-scale data processing and analytics.

**AWS Glue**
- Serverless data integration service for ETL jobs. Used to discover, prepare, move, and integrate data from multiple sources.

**Glue Use Cases**
- Data cataloging, ETL job execution, schema discovery, data preparation. Used for comprehensive data integration workflows.

## Streaming Data

**Amazon Kinesis**
- Platform for real-time streaming data collection, processing, and analysis. Used for applications requiring immediate data processing.

**Kinesis Data Streams**
- Real-time data streaming service with high scalability and durability. Used for continuous capture of gigabytes per second from multiple sources.

**Kinesis Data Firehose**
- Service for loading streaming data into AWS data stores. Used for simplest approach to capturing and loading data streams.

**Kinesis Data Analytics**
- Service for analyzing streaming data with SQL or Apache Flink. Used for real-time analytics and data transformation.

**Kinesis Video Streams**
- Service for ingesting streaming video data. Used for video analytics and machine learning applications.

**Kinesis Data Streams vs Firehose**
- Data Streams for real-time processing with custom consumers; Firehose for loading into data stores. Choose based on processing requirements.

**Amazon MSK (Managed Streaming for Apache Kafka)**
- Fully managed Apache Kafka service for streaming applications. Used when Kafka-specific features or compatibility is required.

## Data Processing Optimization

**EMR and Glue with S3**
- Processing data stored in S3 at massive scale using distributed computing. Used for large-scale data transformation and analysis.

**S3 Horizontal Scaling**
- S3's ability to scale to handle massive concurrent requests. Used to process data in highly distributed manner.

**EMR/Glue Optimization**
- Adjusting concurrent S3 requests, retry strategies, and object processing. Used to optimize performance for large-scale data processing.

**Data Format Transformation**
- Converting data to Parquet or other optimized formats. Used to improve query performance and reduce storage costs.

**Lambda for Data Transformation**
- Using Lambda functions to transform data in S3-based data lakes. Used for event-driven data processing and transformation.

## Data Lakes

**Data Lake Concept**
- Centralized repository storing structured and unstructured data at any scale. Used for flexible data management and analytics.

**Data Lake Benefits**
- Quick ingestion, elimination of data duplication, centralized governance. Used to manage multiple data types from various sources.

**AWS Lake Formation**
- Service for building, securing, and managing data lakes. Used to simplify data lake creation with built-in security and governance.

**Lake Formation Data Ingestion**
- Multiple methods including Kinesis Firehose, Snow Family, Glue, DataSync, Transfer Family. Choose based on data source and requirements.

**Data Ingestion Frequency**
- Streaming for real-time, batch for periodic updates. Used to determine appropriate ingestion method and services.

## Data Transfer from On-Premises

**On-Premises Transfer Methods**
- Snow Family, Transfer Family, Direct Connect, DMS, DataSync, Storage Gateway. Choose based on data volume, frequency, and connectivity.

**Snow Family for Data Transfer**
- Physical devices for massive one-time or periodic data transfers. Used when network transfer is too slow or expensive.

**Kinesis for Data Transfer**
- Streaming service for continuous real-time data ingestion. Used for applications generating continuous data streams.

## Data Security and Access

**Data Lake Security**
- Access policies, encryption, tagging, and user management. Used to protect data while enabling appropriate access.

**S3 Bucket Policies**
- Resource-based policies controlling access to S3 resources. Used for centralized data lake access management.

**IAM User Policies**
- Identity-based policies controlling user access to data and services. Used to manage permissions for data processing tools.

**S3 Cross-Region Replication**
- Automatic copying of objects to different regions. Used for disaster recovery and compliance requirements.

**S3 Object Lock**
- Write-once-read-many (WORM) protection for objects. Used for compliance and preventing data deletion or modification.

**S3 Versioning**
- Maintaining multiple versions of objects. Used for data protection and recovery from accidental changes.

**Encryption for Data Lakes**
- Using KMS for key management and encryption at rest. Used to protect sensitive data and meet compliance requirements.

**Advanced Data Protection**
- API Gateway, Cognito for access control; CloudHSM for compliance. Used for enhanced security and regulatory requirements.

## Analytics and Visualization

**Amazon QuickSight**
- Business intelligence service for creating dashboards and visualizations. Used for data analysis and sharing insights.

**Data Analytics Services**
- Athena for queries, Lake Formation for data lakes, QuickSight for visualization. Used together for comprehensive analytics solutions.

**Data Visualization Strategies**
- Implementing dashboards, reports, and interactive analytics. Used to make data accessible and actionable for business users.

## Performance Optimization Best Practices

**API Gateway Throttling**
- Configuring rate limits and quotas to prevent API overload. Used to improve overall performance and protect backend services.

**AWS AppSync**
- Managed GraphQL service combining data from multiple sources. Used for building scalable APIs with real-time and offline capabilities.

**GraphQL Fundamentals**
- Query language for APIs providing flexible data fetching. Used to understand AppSync capabilities and use cases.

**Caching Strategies**
- Lazy loading (load on demand) vs write-through (update cache on write). Choose based on data access patterns and consistency requirements.

**Capacity Planning**
- Determining appropriate resources for current and future needs. Used to ensure performance while optimizing costs.

**DynamoDB Capacity Modes**
- On-demand for unpredictable workloads; provisioned for predictable patterns. Choose based on traffic predictability and cost optimization.
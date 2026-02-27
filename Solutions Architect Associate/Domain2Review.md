# AWS SAA-C03 Domain 2: Design Resilient Architectures - Terms & Definitions

## Core Resilience Concepts

**Resilient Workload**
- System with capability to recover when stressed by loads, attacks, or component failures. Used to maintain service availability despite various types of disruptions and ensure business continuity.

**High Availability**
- System design maximizing uptime by quickly replacing or fixing failed components. Used to minimize outages with fast recovery, though brief downtime may occur during failover processes.

**Fault Tolerance**
- System's ability to continue operating despite component failures without service interruption. Used when zero downtime is required, typically more expensive than high availability designs.

**Disaster Recovery**
- Pre-planned process for recovering systems after major disasters or regional failures. Used to restore operations when primary infrastructure is completely unavailable, requires offsite backups and tested procedures.

**Single Point of Failure**
- Component whose failure would cause entire system to fail. Used to identify architectural weaknesses that need redundancy or alternative solutions for resilience.

## Scaling Fundamentals

**Scaling**
- System's ability to increase or decrease capacity based on demand changes. Used to handle varying workloads efficiently while optimizing performance and costs.

**Vertical Scaling (Scale Up)**
- Increasing capacity by adding more power (CPU, RAM) to existing machines. Used for applications that can't be distributed, simpler to implement but has hardware limits.

**Horizontal Scaling (Scale Out)**
- Increasing capacity by adding more machines to resource pool. Used for distributed applications, provides better fault tolerance and theoretically unlimited scaling.

**Elasticity**
- Automated horizontal scaling that matches capacity with demand using real-time metrics. Used to handle unpredictable traffic patterns while optimizing costs through automatic resource adjustment.

**AWS Auto Scaling**
- Service that automatically adjusts capacity across multiple AWS services based on demand. Used to maintain performance and optimize costs across EC2, ECS, DynamoDB, and Aurora.

**Amazon EC2 Auto Scaling**
- Service specifically for automatically adjusting EC2 instance capacity based on conditions. Used to ensure right number of instances running to handle application load.

**Auto Scaling Policies**
- Rules defining when and how to scale resources based on metrics like CPU utilization. Used to automate scaling decisions and maintain optimal performance levels.

## Compute Options and Containers

**Containers vs Serverless vs Virtual Machines**
- Different compute models with varying management overhead and use cases. Containers for consistent deployment, serverless for event-driven workloads, VMs for full control.

**Amazon ECS (Elastic Container Service)**
- Fully managed container orchestration service for Docker containers. Used to run and scale containerized applications without managing underlying infrastructure.

**Amazon EKS (Elastic Kubernetes Service)**
- Managed Kubernetes service for container orchestration. Used when you need Kubernetes-specific features or have existing Kubernetes expertise and workloads.

**AWS Fargate**
- Serverless compute engine for containers removing need to manage servers. Used to run containers without provisioning or managing EC2 instances, paying only for resources used.

**Placement Groups**
- Logical grouping of instances within single Availability Zone for specific networking requirements. Used for high-performance computing workloads requiring low latency or high network throughput.

## Database Scaling and Resilience

**Purpose-Built Databases**
- Specialized database services optimized for specific use cases rather than one-size-fits-all approach. Used to achieve better performance, scalability, and cost-effectiveness for different data patterns.

**Amazon RDS Multi-AZ**
- High availability deployment with synchronous standby replica in different AZ. Used for automatic failover during outages, provides availability but not read scaling.

**RDS Read Replicas**
- Asynchronous copies of database for read scaling and availability. Used to offload read traffic from primary database and provide cross-region disaster recovery.

**Read Replicas vs Caching**
- Read replicas still require database connections and processing; caching provides faster access. Use caching for frequently accessed data, read replicas for scaling read-heavy workloads.

**Amazon RDS Proxy**
- Managed database proxy pooling and sharing connections to improve scalability. Used to reduce database connection overhead and improve failover times by up to 66%.

## Caching Strategies

**Amazon CloudFront**
- Global content delivery network caching content at edge locations. Used to reduce latency for static and dynamic content delivery worldwide.

**Amazon ElastiCache**
- In-memory caching service supporting Redis and Memcached. Used to improve application performance by caching frequently accessed data in memory.

**DynamoDB Accelerator (DAX)**
- In-memory cache specifically for DynamoDB providing microsecond latency. Used to dramatically improve DynamoDB read performance for latency-sensitive applications.

**Caching Use Cases**
- Different caching services for different scenarios: CloudFront for content, ElastiCache for application data, DAX for DynamoDB. Choose based on data type and latency requirements.

## Managed File Transfer

**AWS Transfer Family**
- Managed file transfer service supporting SFTP, FTPS, and FTP protocols. Used to replace self-managed file transfer infrastructure with fully managed, scalable solution.

**Transfer Family Benefits**
- Eliminates need to manage infrastructure, patching, monitoring, and user provisioning. Used when you need secure file transfer without operational overhead.

**Transfer Family Availability**
- Supports up to three Availability Zones with auto-scaling redundant fleet. Used to ensure high availability for critical file transfer operations.

## Microservices and SOA

**Service-Oriented Architecture (SOA)**
- Practice of making software components reusable via service interfaces. Used to create modular applications where components can be independently developed and deployed.

**Microservices Architecture**
- SOA approach with smaller, simpler, more focused services. Used to improve scalability, maintainability, and team autonomy in large applications.

**API-Driven Architecture**
- Services communicate through well-defined APIs rather than direct integration. Used to create loose coupling and enable independent service evolution.

**Event-Driven Architecture**
- Services communicate through events rather than direct calls. Used to create highly scalable, loosely coupled systems that can handle varying loads.

**Data Streaming Architecture**
- Real-time processing of continuous data streams between services. Used for applications requiring immediate processing of high-volume data flows.

## Serverless Fundamentals

**Serverless Definition**
- Operational model with no infrastructure to provision, automatic scaling, pay-per-use billing, and built-in availability. Used to focus on business logic rather than infrastructure management.

**AWS Lambda**
- Event-driven serverless compute service running code without managing servers. Used for processing events, API backends, and data transformation tasks.

**Lambda Concurrency**
- Number of function instances processing events simultaneously. Used to understand scaling behavior and configure appropriate limits for performance.

**Amazon API Gateway**
- Managed service for creating, deploying, and managing REST and WebSocket APIs. Used to expose Lambda functions and other services through scalable API endpoints.

## Decoupling and Messaging

**Decoupling**
- Design pattern where components remain autonomous and unaware of each other. Used to improve system resilience by preventing cascading failures between components.

**Synchronous vs Asynchronous Integration**
- Synchronous requires both components available simultaneously; asynchronous allows independent operation. Use asynchronous for better scalability and resilience.

**Amazon SQS (Simple Queue Service)**
- Managed message queuing service for decoupling application components. Used to buffer messages between services and handle varying processing speeds.

**Amazon SNS (Simple Notification Service)**
- Managed pub/sub messaging service for fanout scenarios. Used to send notifications to multiple subscribers simultaneously.

**Amazon EventBridge**
- Serverless event bus connecting applications using events from AWS services and custom applications. Used to build event-driven architectures with minimal code.

**Synchronous Decoupling**
- Both components must be available for system to function properly. Used when immediate response is required but still want some isolation between components.

**Asynchronous Decoupling**
- Components can operate independently with messages buffered between them. Used for better scalability and resilience when immediate response isn't required.

## Load Balancing and Distribution

**Application Load Balancer (ALB)**
- Layer 7 load balancer distributing HTTP/HTTPS traffic based on content. Used for web applications requiring advanced routing and SSL termination.

**Elastic Load Balancing**
- Service automatically distributing incoming traffic across multiple targets. Used to improve application availability and fault tolerance across multiple AZs.

**Sticky Sessions**
- Feature binding user sessions to specific targets for stateful applications. Used when application stores session data locally rather than in shared storage.

**Load Balancing Algorithms**
- Methods for distributing traffic including round-robin, least connections, and weighted routing. Used to optimize resource utilization and response times.

## Recovery Objectives and Strategies

**Recovery Time Objective (RTO)**
- Maximum acceptable delay between service interruption and restoration. Used to determine appropriate disaster recovery strategy and infrastructure requirements.

**Recovery Point Objective (RPO)**
- Maximum acceptable time since last data recovery point. Used to determine backup frequency and data replication requirements.

**Backup and Restore**
- Simplest DR strategy using periodic backups restored when needed. Used for non-critical applications with higher RTO/RPO tolerance.

**Pilot Light**
- Minimal version of environment always running in DR region. Used to reduce recovery time while minimizing costs for moderately critical applications.

**Warm Standby**
- Scaled-down but functional version of environment running in DR region. Used for faster recovery than pilot light with moderate ongoing costs.

**Multi-Site Active/Active**
- Full production environment running in multiple regions simultaneously. Used for mission-critical applications requiring minimal RTO/RPO.

**Active/Passive Strategies**
- Primary site serves traffic while secondary site remains on standby. Used to balance cost and recovery time objectives for most applications.

## AWS Global Infrastructure for Resilience

**Cross-AZ Resilience**
- Distributing resources across multiple Availability Zones within region. Used to protect against single data center failures while maintaining low latency.

**Cross-Region Resilience**
- Distributing resources across multiple AWS regions for disaster recovery. Used to protect against regional disasters and meet compliance requirements.

**Amazon Route 53**
- DNS service with health checking and traffic routing capabilities. Used for failover routing, latency-based routing, and global load distribution.

**Route 53 Failover Routing**
- DNS routing policy automatically directing traffic to healthy endpoints. Used to implement automatic failover for multi-region architectures.

**AWS Global Accelerator**
- Service improving application performance using AWS global network infrastructure. Used to route traffic through optimal paths and provide automatic failover.

## Storage for Resilience

**Amazon S3 Cross-Region Replication**
- Automatic copying of objects to different region for disaster recovery. Used to protect against regional failures and meet compliance requirements.

**Amazon EFS (Elastic File System)**
- Managed NFS file system that scales automatically and spans multiple AZs. Used for shared storage across multiple instances and containers.

**Amazon FSx**
- Fully managed file systems optimized for specific workloads like Windows and Lustre. Used for high-performance computing and enterprise applications requiring shared storage.

**EBS Snapshots**
- Point-in-time backups of EBS volumes stored in S3. Used for backup, disaster recovery, and creating new volumes from existing data.

## Database Backup and Recovery

**RDS Automated Backups**
- Automatic daily backups with point-in-time recovery capability. Used to protect against data loss and enable recovery to specific timestamps.

**Aurora Global Database**
- Cross-region replication for Aurora with fast failover capabilities. Used for global applications requiring low-latency reads and disaster recovery.

**DynamoDB Global Tables**
- Multi-region, multi-master replication for DynamoDB. Used for globally distributed applications requiring local read/write access.

**Database Backup Strategies**
- Different approaches including automated backups, manual snapshots, and cross-region replication. Choose based on RTO/RPO requirements and compliance needs.

## Automation and Infrastructure as Code

**AWS CloudFormation**
- Infrastructure as Code service for modeling and provisioning AWS resources. Used to create repeatable, version-controlled infrastructure deployments.

**AWS Elastic Beanstalk**
- Platform service for deploying applications without managing underlying infrastructure. Used to quickly deploy applications while maintaining some infrastructure control.

**AWS OpsWorks**
- Configuration management service using Chef and Puppet. Used for complex application deployments requiring detailed configuration management.

**Amazon Machine Images (AMIs)**
- Pre-configured virtual machine images for launching EC2 instances. Used for consistent deployments and disaster recovery scenarios.

**EC2 Image Builder**
- Service for automating creation, management, and deployment of customized AMIs. Used to maintain secure, up-to-date machine images at scale.

## Monitoring and Observability

**Amazon CloudWatch**
- Monitoring service collecting metrics, logs, and events from AWS resources. Used to track performance, set alarms, and trigger automated responses.

**AWS X-Ray**
- Distributed tracing service for analyzing application performance and dependencies. Used to debug performance issues and understand service interactions.

**CloudWatch Alarms**
- Automated notifications and actions based on metric thresholds. Used to trigger scaling actions, notifications, or remediation workflows.

**EventBridge for Automation**
- Service responding to system events in near real-time. Used to trigger automated responses to infrastructure changes and application events.

## Legacy Application Resilience

**AWS Elastic Disaster Recovery**
- Service for replicating on-premises and cloud-based applications to AWS. Used to protect legacy applications that cannot be easily re-architected.

**Amazon Inspector**
- Security assessment service finding vulnerabilities in applications and infrastructure. Used to maintain security posture of legacy and modern applications.

**Amazon CodeGuru**
- Machine learning service for code reviews and application performance recommendations. Used to improve code quality and identify performance issues.

**Legacy Application Strategies**
- Approaches for improving reliability of applications not built for cloud. Include using managed services, adding redundancy, and implementing monitoring.

## Advanced Networking for Resilience

**VPC Peering**
- Direct network connection between VPCs for private communication. Used to connect resources across VPCs while maintaining network isolation.

**AWS Transit Gateway**
- Managed service connecting multiple VPCs and on-premises networks. Used to simplify network architecture and enable scalable connectivity.

**AWS Direct Connect**
- Dedicated network connection from on-premises to AWS. Used for consistent performance and reduced bandwidth costs for hybrid architectures.

**Route Tables**
- Rules determining where network traffic is directed within VPC. Used to control traffic flow and implement network segmentation for security.

## AI/ML Services for Resilience

**Amazon Polly**
- Text-to-speech service creating lifelike speech from text. Used for creating voice-enabled applications and accessibility features in resilient architectures.

**Amazon Comprehend**
- Natural language processing service for text analysis. Used for automated ticket classification and content analysis in operational systems.

**Amazon Connect**
- Cloud-based contact center service with built-in resilience. Used for customer service applications requiring high availability and scalability.

**ML for Operations**
- Using AI/ML services to improve operational efficiency and reduce manual processes. Used for automated incident classification and self-service capabilities.

## Container Storage and State

**Stateful vs Stateless Applications**
- Stateful applications maintain data between requests; stateless applications don't. Stateless applications are easier to scale horizontally and more resilient.

**ECS and EFS Integration**
- Ability to mount EFS file systems to ECS containers for persistent storage. Used to enable stateful containers that can scale horizontally while sharing data.

**Container Volume Storage**
- Network volumes decoupled from container lifecycle for persistent state. Used to maintain data persistence while enabling container mobility and scaling.

**Serverless Storage**
- Storage services that automatically scale and require no infrastructure management. Used to complement containers and serverless compute for cloud-native architectures.

## Performance Optimization

**Read Replica Performance**
- Read replicas improve read performance but still have database connection overhead. Used for scaling read workloads while understanding performance characteristics.

**Caching vs Read Replicas**
- Caching provides faster access than read replicas for frequently accessed data. Use caching for hot data, read replicas for scaling database read capacity.

**Database Connection Pooling**
- Sharing database connections across multiple application requests. Used to reduce connection overhead and improve application scalability.

**Edge Services Performance**
- Using CloudFront, Route 53, and Global Accelerator to improve global performance. Used to reduce latency and improve user experience worldwide.
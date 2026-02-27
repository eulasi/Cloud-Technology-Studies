# AWS Certified Solutions Architect Associate (SAA-C03) - Terms & Definitions

## Core Certification Concepts

**AWS Certified Solutions Architect Associate (SAA-C03)**
- Entry-level AWS certification validating ability to design distributed systems on AWS. Used to demonstrate foundational cloud architecture skills to employers.

**Solutions Architect Role**
- Professional who **designs cloud infrastructure and applications** to meet business requirements. Responsible for creating scalable, secure, and cost-effective AWS solutions.

**AWS Well-Architected Framework**
- Set of best practices across six pillars for designing cloud systems. Used as foundation for architectural decisions and exam questions. [AWS Well Architected Framework]

## AWS Well-Architected Framework Pillars

**Operational Excellence**
- Ability to run and monitor systems while continuously improving processes. Used for automating deployments and gaining operational insights. [AWS Well Architected Framework]

**Security**
- Protecting data, systems, and assets using cloud technologies. Applied to implement identity management, data encryption, and network security. [AWS Well Architected Framework]

**Reliability**
- System's ability to perform intended functions correctly and consistently. Used for designing fault-tolerant architectures with backup and recovery capabilities. [AWS Well Architected Framework]

**Performance Efficiency**
- Using computing resources efficiently to meet requirements as demand changes. Applied when selecting right instance types and implementing auto-scaling. [AWS Well Architected Framework]

**Cost Optimization**
- Running systems to deliver business value at lowest price point. Used for right-sizing resources and implementing cost monitoring tools. [AWS Well Architected Framework]

**Sustainability**
- Minimizing environmental impact of cloud workloads. Applied when selecting energy-efficient services and optimizing resource utilization. [AWS Well Architected Framework]

## Domain 1: Secure Architectures (30%)

**AWS Identity and Access Management (IAM)**
- Service for managing user access and permissions to AWS resources. Used to create users, groups, roles, and policies for secure access control.

**AWS IAM Identity Center (formerly AWS SSO)**
- Centralized service for managing single sign-on access to multiple AWS accounts. Used in enterprise environments for unified user authentication.

**AWS Security Token Service (STS)**
- Service that provides temporary security credentials for AWS resources. Used for cross-account access and federated user authentication.

**AWS Control Tower**
- Service for setting up and governing secure, multi-account AWS environments. Used by enterprises to establish landing zones with built-in security guardrails.

**Service Control Policies (SCPs)**
- IAM policies that define maximum permissions for accounts in AWS Organizations. Used to enforce security boundaries across multiple AWS accounts.

**Amazon Cognito**
- Service for adding user sign-up, sign-in, and access control to applications. Used for mobile and web app authentication with social identity providers.

**Amazon GuardDuty**
- Threat detection service using machine learning to identify malicious activity. Used for continuous security monitoring and incident response.

**Amazon Macie**
- Service that uses machine learning to discover and protect sensitive data. Used for data classification and privacy compliance in S3 buckets.

**AWS Shield**
- DDoS protection service for applications running on AWS. Standard version protects against common attacks; Advanced provides enhanced protection.

**AWS WAF (Web Application Firewall)**
- Service that protects web applications from common web exploits. Used to filter HTTP/HTTPS requests based on custom rules and conditions.

**AWS Secrets Manager**
- Service for storing and managing sensitive information like passwords and API keys. Used to rotate credentials automatically and securely access secrets.

**AWS Key Management Service (KMS)**
- Service for creating and managing encryption keys. Used to encrypt data at rest and in transit across AWS services.

**AWS Certificate Manager**
- Service for provisioning and managing SSL/TLS certificates. Used to secure websites and applications with HTTPS encryption.

## Domain 2: Resilient Architectures (26%)

**Amazon API Gateway**
- Service for creating, deploying, and managing REST and WebSocket APIs. Used to build serverless applications and microservices architectures.

**AWS Transfer Family**
- Managed file transfer service supporting SFTP, FTPS, and FTP protocols. Used for secure file exchanges with trading partners and legacy systems.

**Amazon Simple Queue Service (SQS)**
- Managed message queuing service for decoupling application components. Used to build resilient architectures by buffering messages between services.

**Application Load Balancer (ALB)**
- Layer 7 load balancer that routes HTTP/HTTPS traffic to targets. Used for distributing web application traffic and enabling high availability.

**Amazon Simple Notification Service (SNS)**
- Messaging service for sending notifications to subscribers. Used for pub/sub messaging patterns and triggering automated workflows.

**AWS Fargate**
- Serverless compute engine for containers without managing servers. Used to run containerized applications with automatic scaling and patching.

**AWS Lambda**
- Serverless compute service that runs code in response to events. Used for event-driven architectures and microservices without server management.

**Amazon Elastic Container Service (ECS)**
- Container orchestration service for running Docker containers. Used to deploy and manage containerized applications at scale.

**Amazon Elastic Kubernetes Service (EKS)**
- Managed Kubernetes service for container orchestration. Used for running Kubernetes workloads without managing control plane infrastructure.

**Horizontal vs Vertical Scaling**
- Horizontal: Adding more instances; Vertical: Increasing instance size. Used to handle increased load through different scaling strategies.

**Amazon Route 53**
- DNS web service with health checking and traffic routing. Used for domain registration, DNS resolution, and implementing failover strategies.

**RDS Proxy**
- Database proxy that pools and shares database connections. Used to improve application scalability and availability for RDS databases.

**AWS X-Ray**
- Service for tracing and analyzing distributed applications. Used for debugging performance issues and understanding application dependencies.

**Immutable Infrastructure**
- Practice of replacing rather than modifying infrastructure components. Used in deployment strategies to ensure consistency and reduce configuration drift.

## Domain 3: High-Performing Architectures (24%)

**Amazon CloudFront**
- Content delivery network (CDN) for fast content distribution globally. Used to reduce latency and improve user experience for web applications.

**AWS Direct Connect**
- Dedicated network connection from on-premises to AWS. Used for consistent network performance and reduced bandwidth costs.

**AWS VPN**
- Secure connection between on-premises networks and AWS VPCs. Used for hybrid cloud connectivity and secure remote access.

**AWS PrivateLink**
- Service for accessing AWS services privately without internet gateway. Used to keep traffic within AWS network for enhanced security.

**Amazon S3 (Simple Storage Service)**
- Object storage service for storing and retrieving data. Used for backup, archiving, data lakes, and static website hosting.

**Amazon Elastic File System (EFS)**
- Managed NFS file system that scales automatically. Used for shared storage across multiple EC2 instances and containers.

**Amazon Elastic Block Store (EBS)**
- Block storage volumes for EC2 instances. Used for persistent storage that survives instance termination.

**AWS Batch**
- Service for running batch computing workloads. Used for processing large-scale parallel jobs like data analysis and rendering.

**Amazon ElastiCache**
- In-memory caching service supporting Redis and Memcached. Used to improve application performance by caching frequently accessed data.

**Amazon Athena**
- Serverless query service for analyzing data in S3 using SQL. Used for ad-hoc data analysis without managing infrastructure.

**AWS Lake Formation**
- Service for building and managing data lakes. Used to centralize data from multiple sources with built-in security and governance.

**Amazon QuickSight**
- Business intelligence service for creating dashboards and visualizations. Used for data analysis and sharing insights across organizations.

**AWS DataSync**
- Service for transferring data between on-premises and AWS storage. Used for one-time migrations and ongoing data synchronization.

**AWS Storage Gateway**
- Hybrid cloud storage service connecting on-premises to AWS. Used for backup, archiving, and disaster recovery scenarios.

**AWS Glue**
- Serverless ETL (Extract, Transform, Load) service. Used for data preparation and transformation for analytics workloads.

**Amazon EMR (Elastic MapReduce)**
- Managed big data platform using Apache Spark and Hadoop. Used for processing large datasets and running analytics workloads.

**Amazon Kinesis**
- Platform for streaming data collection and processing. Used for real-time analytics, log processing, and IoT data ingestion.

## Domain 4: Cost-Optimized Architectures (20%)

**AWS Cost Explorer**
- Tool for visualizing and analyzing AWS spending patterns. Used to identify cost optimization opportunities and track budget performance.

**AWS Budgets**
- Service for setting custom cost and usage budgets with alerts. Used to monitor spending and receive notifications when thresholds are exceeded.

**Savings Plans**
- Flexible pricing model offering lower prices for consistent usage. Used to reduce costs for EC2, Lambda, and Fargate workloads.

**Reserved Instances**
- Pricing model offering discounts for committed EC2 usage. Used to reduce costs for predictable workloads with 1 or 3-year commitments.

**AWS Cost and Usage Reports**
- Detailed billing reports with granular cost and usage data. Used for chargeback, cost allocation, and detailed spending analysis.

**Right Sizing**
- Practice of matching instance types and sizes to workload requirements. Used to eliminate over-provisioned resources and reduce costs.

**S3 Lifecycle Policies**
- Rules for automatically transitioning objects between storage classes. Used to optimize storage costs by moving data to cheaper tiers over time.

**AWS Transit Gateway**
- Service for connecting VPCs and on-premises networks through a central hub. Used to simplify network architecture and reduce connectivity costs.

**VPC Peering**
- Connection between two VPCs for private communication. Used to enable resource sharing between VPCs without internet gateway costs.

**Elastic Load Balancer (ELB)**
- Service for distributing incoming traffic across multiple targets. Used to improve application availability and fault tolerance.

## Exam Strategy Terms

**Multiple Choice Questions**
- Questions with one correct answer and three distractors. Requires identifying the single best solution from given options.

**Multiple Response Questions**
- Questions requiring selection of two or more correct answers from five+ options. Tests comprehensive understanding of multiple valid approaches.

**Distractors**
- Incorrect answer choices designed to test knowledge depth. Often contain partially correct information to challenge superficial understanding.
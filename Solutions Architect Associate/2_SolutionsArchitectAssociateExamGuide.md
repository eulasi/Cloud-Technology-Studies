# AWS Certified Solutions Architect Associate (SAA-C03) Exam Guide - Terms & Definitions

## Exam Structure & Scoring

**SAA-C03 Exam**
- AWS certification validating solutions architect skills based on Well-Architected Framework. Used to demonstrate ability to design secure, resilient, high-performing, and cost-optimized architectures.

**Multiple Choice Questions**
- Questions with one correct response and three distractors. Used to test single best solution identification from given options.

**Multiple Response Questions**
- Questions requiring two or more correct responses from five+ options. Used to test comprehensive understanding of multiple valid approaches.

**Distractors**
- Incorrect answers designed to test knowledge depth with plausible but wrong information. Used to challenge candidates with incomplete understanding.

**Unscored Questions**
- 15 questions that don't affect score, used by AWS to evaluate future exam content. Cannot be identified during the exam.

**Scaled Scoring**
- Score range of 100-1,000 with minimum passing score of 720. Used to equate difficulty across different exam versions.

**Compensatory Scoring Model**
- Passing overall exam without needing to pass each individual section. Used to allow strength in some areas to compensate for weaker performance in others.

## Domain Weightings

**Domain 1: Design Secure Architectures (30%)**
- Largest exam section focusing on security controls and access management. Critical for demonstrating security best practices knowledge.

**Domain 2: Design Resilient Architectures (26%)**
- Second largest section covering scalability and fault tolerance. Essential for high availability and disaster recovery scenarios.

**Domain 3: Design High-Performing Architectures (24%)**
- Performance optimization and scalability focus. Used for demonstrating efficient resource utilization and scaling strategies.

**Domain 4: Design Cost-Optimized Architectures (20%)**
- Cost management and optimization strategies. Increasingly important across all AWS certifications for demonstrating financial efficiency.

## Analytics Services

**Amazon Athena**
- Serverless query service for analyzing S3 data using standard SQL. Used for ad-hoc analysis without managing infrastructure or databases.

**AWS Data Pipeline**
- Service for processing and moving data between AWS compute and storage services. Used for ETL workflows and data-driven applications.

**Amazon EMR (Elastic MapReduce)**
- Managed cluster platform for big data frameworks like Apache Spark and Hadoop. Used for processing vast amounts of data cost-effectively.

**AWS Glue**
- Serverless data integration service for ETL jobs. Used to prepare and transform data for analytics and machine learning.

**Amazon Kinesis**
- Platform for real-time streaming data collection, processing, and analysis. Used for building real-time analytics applications and dashboards.

**AWS Lake Formation**
- Service for building, securing, and managing data lakes. Used to centralize data from multiple sources with built-in governance and security.

**Amazon Managed Streaming for Apache Kafka (MSK)**
- Fully managed Apache Kafka service for building real-time streaming applications. Used for high-throughput data streaming and event processing.

**Amazon OpenSearch Service**
- Managed search and analytics engine for log analytics and real-time monitoring. Used for application monitoring, security analytics, and full-text search.

**Amazon QuickSight**
- Business intelligence service for creating interactive dashboards and visualizations. Used for data analysis and sharing insights across organizations.

**Amazon Redshift**
- Fully managed data warehouse service for analytics workloads. Used for running complex queries on petabyte-scale structured data.

## Application Integration Services

**Amazon AppFlow**
- Fully managed integration service for transferring data between SaaS applications and AWS. Used to automate data flows without custom connectors.

**AWS AppSync**
- Managed GraphQL service for building data-driven applications. Used to create real-time and offline-capable mobile and web applications.

**Amazon EventBridge**
- Serverless event bus service for connecting applications using events. Used for building event-driven architectures and microservices communication.

**Amazon MQ**
- Managed message broker service for Apache ActiveMQ and RabbitMQ. Used for migrating existing message broker applications to the cloud.

**AWS Step Functions**
- Serverless workflow service for coordinating distributed applications and microservices. Used to build complex business workflows and state machines.

## Cost Management Services

**AWS Budgets**
- Service for setting custom cost and usage budgets with automated alerts. Used to monitor spending and receive notifications when thresholds are exceeded.

**AWS Cost and Usage Report**
- Most comprehensive billing report with detailed cost and usage data. Used for chargeback, cost allocation, and granular spending analysis.

**AWS Cost Explorer**
- Tool for visualizing, understanding, and managing AWS costs over time. Used to identify cost optimization opportunities and analyze spending patterns.

**Savings Plans**
- Flexible pricing model offering significant savings for consistent compute usage. Used to reduce costs for EC2, Lambda, and Fargate workloads with 1 or 3-year commitments.

## Compute Services

**AWS Batch**
- Fully managed service for running batch computing workloads at any scale. Used for processing large-scale parallel jobs like scientific computing and data analysis.

**Amazon EC2 Auto Scaling**
- Service that automatically adjusts EC2 capacity based on demand. Used to maintain application availability and optimize costs through dynamic scaling.

**AWS Elastic Beanstalk**
- Platform service for deploying and managing web applications and services. Used to quickly deploy applications without worrying about underlying infrastructure.

**AWS Outposts**
- Fully managed service extending AWS infrastructure to on-premises facilities. Used for hybrid cloud deployments requiring low latency or local data processing.

**AWS Serverless Application Repository**
- Repository of serverless applications and components. Used to discover, deploy, and publish serverless applications built by AWS, partners, and community.

**VMware Cloud on AWS**
- Service providing VMware vSphere-based cloud infrastructure. Used for migrating VMware workloads to AWS without re-architecting applications.

**AWS Wavelength**
- Service for deploying applications at 5G edge locations. Used for ultra-low latency applications like IoT, gaming, and augmented reality.

## Container Services

**Amazon ECS Anywhere**
- Feature allowing ECS to manage containers on customer-managed infrastructure. Used for hybrid container deployments across AWS and on-premises.

**Amazon EKS Anywhere**
- Deployment option for running EKS on customer-managed infrastructure. Used for consistent Kubernetes experience across cloud and on-premises environments.

**Amazon EKS Distro**
- Kubernetes distribution based on Amazon EKS. Used for creating reliable and secure Kubernetes clusters on any infrastructure.

**Amazon Elastic Container Registry (ECR)**
- Fully managed Docker container registry for storing and managing container images. Used to securely store, manage, and deploy container images.

## Database Services

**Amazon Aurora**
- MySQL and PostgreSQL-compatible relational database with cloud-native performance. Used for high-performance applications requiring ACID compliance and SQL compatibility.

**Amazon Aurora Serverless**
- On-demand, auto-scaling configuration for Aurora. Used for intermittent, unpredictable workloads where you pay only for database capacity consumed.

**Amazon DocumentDB**
- Managed document database service compatible with MongoDB. Used for content management, catalogs, and user profiles requiring flexible schema.

**Amazon DynamoDB**
- Fully managed NoSQL database service with single-digit millisecond performance. Used for mobile, web, gaming, and IoT applications requiring fast, predictable performance.

**Amazon ElastiCache**
- In-memory caching service supporting Redis and Memcached. Used to improve application performance by retrieving data from fast, managed, in-memory caches.

**Amazon Keyspaces**
- Managed Apache Cassandra-compatible database service. Used for applications requiring wide-column NoSQL database with high availability and scalability.

**Amazon Neptune**
- Fully managed graph database service. Used for applications working with highly connected datasets like social networks, recommendation engines, and fraud detection.

**Amazon QLDB (Quantum Ledger Database)**
- Fully managed ledger database providing transparent, immutable transaction log. Used for applications requiring complete and verifiable history of data changes.

**Amazon RDS**
- Managed relational database service supporting multiple database engines. Used for traditional applications requiring ACID compliance and SQL compatibility.

## Developer Tools

**AWS X-Ray**
- Service for tracing requests through distributed applications. Used for debugging performance bottlenecks and understanding application dependencies and behavior.

## Front-End Web and Mobile

**AWS Amplify**
- Platform for building and deploying secure, scalable full-stack applications. Used for rapid development of web and mobile applications with built-in CI/CD.

**AWS Device Farm**
- Application testing service for testing mobile and web applications on real devices. Used for quality assurance across different device configurations and operating systems.

**Amazon Pinpoint**
- Marketing communications service for engaging customers through multiple channels. Used for targeted messaging, campaign management, and customer analytics.

## Machine Learning Services

**Amazon Comprehend**
- Natural language processing service for extracting insights from text. Used for sentiment analysis, entity recognition, and topic modeling in documents.

**Amazon Forecast**
- Machine learning service for generating accurate time-series forecasts. Used for demand planning, resource planning, and financial planning applications.

**Amazon Fraud Detector**
- Fully managed service for identifying potentially fraudulent activities. Used for online payment fraud, fake account creation, and other fraud detection scenarios.

**Amazon Kendra**
- Intelligent search service powered by machine learning. Used for enterprise search applications requiring natural language query capabilities.

**Amazon Lex**
- Service for building conversational interfaces using voice and text. Used for creating chatbots and virtual assistants with natural language understanding.

**Amazon Polly**
- Text-to-speech service that turns text into lifelike speech. Used for creating audio content, voice-enabled applications, and accessibility features.

**Amazon Rekognition**
- Image and video analysis service using deep learning. Used for facial recognition, object detection, content moderation, and video analysis.

**Amazon SageMaker**
- Fully managed platform for building, training, and deploying machine learning models. Used for end-to-end machine learning workflows from data preparation to model deployment.

**Amazon Textract**
- Service for extracting text and data from documents using machine learning. Used for processing forms, invoices, and other structured documents automatically.

**Amazon Transcribe**
- Automatic speech recognition service for converting speech to text. Used for transcribing audio files, real-time streaming, and creating searchable archives.

**Amazon Translate**
- Neural machine translation service for translating text between languages. Used for localizing content, cross-lingual communication, and multilingual applications.

## Management and Governance

**AWS Auto Scaling**
- Service for scaling multiple resources across multiple services. Used to maintain performance and optimize costs through unified scaling policies.

**AWS CloudFormation**
- Infrastructure as Code service for modeling and provisioning AWS resources. Used for consistent, repeatable deployments and infrastructure management.

**AWS CloudTrail**
- Service for logging, continuously monitoring, and retaining account activity. Used for security analysis, resource change tracking, and compliance auditing.

**Amazon CloudWatch**
- Monitoring and observability service for AWS resources and applications. Used for collecting metrics, monitoring logs, and setting alarms for operational insights.

**AWS Command Line Interface (CLI)**
- Unified tool for managing AWS services from command line. Used for automation, scripting, and programmatic access to AWS services.

**AWS Compute Optimizer**
- Service that recommends optimal AWS compute resources. Used to reduce costs and improve performance by right-sizing EC2 instances, EBS volumes, and Lambda functions.

**AWS Config**
- Service for assessing, auditing, and evaluating AWS resource configurations. Used for compliance monitoring, security analysis, and change management.

**AWS Health Dashboard**
- Service providing personalized view of AWS service health. Used for proactive notifications about AWS events that might affect your resources.

**AWS License Manager**
- Service for managing software licenses across AWS and on-premises environments. Used to control license usage and reduce compliance risks.

**Amazon Managed Grafana**
- Fully managed service for Grafana, an open-source analytics platform. Used for visualizing operational metrics, logs, and traces from multiple data sources.

**Amazon Managed Service for Prometheus**
- Fully managed monitoring service for container metrics. Used for monitoring containerized applications and infrastructure with Prometheus-compatible APIs.

**AWS Organizations**
- Account management service for centrally managing multiple AWS accounts. Used for consolidated billing, access control, and compliance across organizational units.

**AWS Proton**
- Application delivery service for container and serverless applications. Used to automate infrastructure provisioning and code deployments with standardized templates.

**AWS Service Catalog**
- Service for creating and managing catalogs of approved IT services. Used to achieve consistent governance and meet compliance requirements while enabling self-service deployment.

**AWS Systems Manager**
- Unified interface for viewing and controlling AWS infrastructure. Used for operational tasks like patch management, configuration management, and automation.

**AWS Trusted Advisor**
- Service providing real-time guidance to help provision resources following AWS best practices. Used for cost optimization, security, fault tolerance, and performance improvement.

**AWS Well-Architected Tool**
- Service for reviewing architectures against AWS best practices. Used to identify areas for improvement across the six pillars of the Well-Architected Framework.

## Media Services

**Amazon Elastic Transcoder**
- Media transcoding service for converting media files between formats. Used for creating media files optimized for different devices and bandwidth conditions.

**Amazon Kinesis Video Streams**
- Service for streaming video from connected devices to AWS. Used for analytics, machine learning, and other processing applications requiring video data.

## Migration and Transfer

**AWS Application Discovery Service**
- Service for gathering information about on-premises data centers. Used to plan migration projects by collecting configuration and usage data from existing infrastructure.

**AWS Application Migration Service**
- Service for lift-and-shift migration of applications to AWS. Used to migrate physical, virtual, and cloud-based servers with minimal downtime.

**AWS Database Migration Service (DMS)**
- Service for migrating databases to AWS with minimal downtime. Used for homogeneous and heterogeneous database migrations with continuous data replication.

**AWS DataSync**
- Data transfer service for moving large amounts of data between on-premises and AWS. Used for one-time migrations and regular data synchronization tasks.

**AWS Migration Hub**
- Service providing single location to track migration progress across multiple AWS tools. Used for centralized migration tracking and planning across different migration strategies.

**AWS Snow Family**
- Physical data transport solutions for moving large amounts of data. Used when network transfer is impractical due to bandwidth limitations or cost considerations.

## Networking and Content Delivery

**AWS Client VPN**
- Managed client-based VPN service for secure access to AWS resources. Used for remote workforce access to VPC resources and on-premises networks.

**AWS Global Accelerator**
- Networking service that improves performance for global applications. Used to route traffic through AWS global network infrastructure for better performance and availability.

**AWS Site-to-Site VPN**
- Service creating secure connections between on-premises networks and AWS VPCs. Used for hybrid cloud connectivity and secure communication between networks.

## Security, Identity, and Compliance

**AWS Artifact**
- Service providing on-demand access to AWS compliance documentation. Used for downloading security and compliance reports for auditing and regulatory requirements.

**AWS Audit Manager**
- Service for continuously auditing AWS usage to simplify compliance assessments. Used to automate evidence collection and streamline audit preparation processes.

**AWS CloudHSM**
- Cloud-based hardware security module for generating and using encryption keys. Used for applications requiring dedicated hardware for cryptographic operations and key management.

**Amazon Detective**
- Security service for investigating potential security issues using machine learning. Used to analyze and visualize security data to conduct faster and more efficient investigations.

**AWS Directory Service**
- Managed Microsoft Active Directory service in the AWS Cloud. Used for connecting AWS resources with existing on-premises Microsoft Active Directory or creating new directories.

**AWS Firewall Manager**
- Security management service for centrally configuring firewall rules. Used to manage AWS WAF, AWS Shield Advanced, and VPC security groups across multiple accounts.

**Amazon Inspector**
- Automated security assessment service for applications. Used to check for software vulnerabilities and unintended network exposure in EC2 instances and container images.

**AWS Network Firewall**
- Managed firewall service for VPCs providing network-level protection. Used to filter traffic at the perimeter of VPC and between subnets for fine-grained security control.

**AWS Resource Access Manager (RAM)**
- Service for sharing AWS resources across accounts or within organizations. Used to reduce resource duplication and simplify management of shared resources like subnets and Route 53 resolvers.

**AWS Security Hub**
- Cloud security posture management service providing centralized security findings. Used to aggregate security alerts and findings from multiple AWS security services and third-party tools.

## Storage Services

**AWS Backup**
- Centralized backup service across AWS services. Used to automate and centrally manage backups while meeting compliance requirements and reducing operational overhead.

**Amazon FSx**
- Fully managed file systems for compute workloads. Used for high-performance computing, media processing, and applications requiring shared file storage with specific performance characteristics.

**Amazon S3 Glacier**
- Secure, durable, and low-cost storage class for data archiving. Used for long-term backup and archive use cases where retrieval times of minutes to hours are acceptable.

## Key Architectural Concepts

**AWS Shared Responsibility Model**
- Security framework defining AWS and customer security responsibilities. Used to understand which security controls are managed by AWS versus the customer.

**Principle of Least Privilege**
- Security practice of granting minimum permissions necessary for tasks. Used in IAM policies to reduce security risks and limit potential damage from compromised credentials.

**Multi-Factor Authentication (MFA)**
- Security method requiring multiple forms of verification. Used to add extra security layer for AWS account access and sensitive operations.

**Cross-Account Access**
- Method for allowing resources in one AWS account to access resources in another. Used in enterprise environments for centralized management and resource sharing.

**Disaster Recovery Strategies**
- Methods for recovering from system failures including backup/restore, pilot light, warm standby, and active-active. Used to meet RTO and RPO requirements for business continuity.

**Recovery Point Objective (RPO)**
- Maximum acceptable amount of data loss measured in time. Used to determine backup frequency and replication strategies for disaster recovery planning.

**Recovery Time Objective (RTO)**
- Maximum acceptable downtime for system recovery. Used to design disaster recovery solutions and determine appropriate failover mechanisms.

**Immutable Infrastructure**
- Practice of replacing rather than modifying infrastructure components. Used to ensure consistency, reduce configuration drift, and improve deployment reliability.

**Service Quotas and Throttling**
- AWS limits on service usage to prevent abuse and ensure fair resource allocation. Used to understand capacity planning and request limit increases when needed.
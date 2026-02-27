# AWS SAA-C03 Fundamentals - Terms & Definitions

## Core Cloud Computing Concepts

**AWS (Amazon Web Services)**
- Cloud computing platform providing on-demand computing resources and services. Used by organizations to build scalable applications without managing physical infrastructure.

**Cloud Computing**
- Delivery of computing services over the internet including servers, storage, databases, and software. Used to reduce costs, increase agility, and eliminate need for physical data centers.

**Five Criteria of Cloud Computing**
- NIST definition including on-demand self-service, broad network access, resource pooling, rapid elasticity, and measured service. Used to distinguish true cloud services from traditional hosting.

**On-Demand Self-Service**
- Ability to provision computing resources automatically without human interaction. Used for rapid deployment and scaling without waiting for IT approval processes.

**Broad Network Access**
- Services available over network through standard mechanisms and platforms. Used to access resources from anywhere with internet connectivity across different devices.

**Resource Pooling**
- Provider's computing resources pooled to serve multiple consumers using multi-tenant model. Used to achieve economies of scale and efficient resource utilization.

**Rapid Elasticity**
- Capabilities can be elastically provisioned and released to scale with demand. Used to handle traffic spikes and optimize costs by scaling resources up or down automatically.

**Measured Service**
- Cloud systems automatically control and optimize resource use through metering capabilities. Used for transparent billing and resource optimization based on actual usage.

## AWS Global Infrastructure

**AWS Regions**
- Geographical areas containing multiple isolated data centers (Availability Zones). Used to deploy applications close to users for low latency and meet data residency requirements.

**Availability Zones (AZs)**
- Isolated data centers within a Region with independent power, cooling, and networking. Used to design fault-tolerant applications that survive individual data center failures.

**Edge Locations**
- Data centers used by CloudFront for content caching closer to users. Used to reduce latency for content delivery and improve user experience globally.

**Globally Resilient Services**
- Services that can survive entire Region failures and continue operating. Examples include Route 53 and CloudFront, used for maximum availability and disaster recovery.

**Regionally Resilient Services**
- Services that can survive Availability Zone failures but not Region failures. Examples include S3 and DynamoDB, used for high availability within a geographic area.

**Availability Zone Resilient Services**
- Services that operate within single AZ and fail if that AZ fails. Examples include EC2 instances and EBS volumes, used when AZ-level redundancy is sufficient.

## Security and Responsibility

**AWS Shared Responsibility Model**
- Framework defining security responsibilities between AWS and customers. Used to clarify who is responsible for securing different aspects of cloud infrastructure and applications.

**Security "OF" the Cloud**
- AWS responsibility including physical security, host OS patching, and network controls. Used to ensure underlying infrastructure security that customers cannot access or modify.

**Security "IN" the Cloud**
- Customer responsibility including guest OS updates, application security, and data encryption. Used to secure customer-controlled aspects of cloud deployments and applications.

## AWS Well-Architected Framework

**AWS Well-Architected Framework**
- Set of best practices across six pillars for designing cloud systems. Used as foundation for architectural decisions, system reviews, and certification exam questions. [AWS Well Architected Framework]

**Operational Excellence Pillar**
- Running and monitoring systems while continuously improving processes and procedures. Used for automation, deployment practices, and operational insights to deliver business value. [AWS Well Architected Framework]

**Security Pillar**
- Protecting information, systems, and assets while delivering business value through risk assessments. Used for implementing defense in depth, identity management, and data protection. [AWS Well Architected Framework]

**Reliability Pillar**
- Ensuring workload performs intended function correctly and consistently when expected. Used for designing fault-tolerant systems with automatic recovery and testing procedures. [AWS Well Architected Framework]

**Performance Efficiency Pillar**
- Using computing resources efficiently to meet system requirements as demand changes. Used for selecting appropriate resource types and monitoring performance to maintain efficiency. [AWS Well Architected Framework]

**Cost Optimization Pillar**
- Running systems to deliver business value at lowest price point. Used for understanding spending patterns, selecting cost-effective resources, and scaling to business needs. [AWS Well Architected Framework]

**Sustainability Pillar**
- Minimizing environmental impacts of running cloud workloads through efficiency and optimization. Used for reducing energy consumption and maximizing utilization of provisioned resources. [AWS Well Architected Framework]

**AWS Well-Architected Tool**
- Service for reviewing workloads against Well-Architected Framework best practices. Used to identify high-risk issues, track improvements, and measure architecture against AWS recommendations.

**AWS Well-Architected Labs**
- Hands-on exercises for practicing Well-Architected Framework concepts. Used to gain practical experience implementing best practices and architectural patterns.

## Technical Fundamentals

**Networking Fundamentals**
- Understanding of TCP/IP, subnets, routing, and network protocols. Used for designing VPC architectures, troubleshooting connectivity, and implementing network security.

**Virtualization**
- Technology for running multiple virtual machines on single physical hardware. Used to understand EC2 instances, containers, and resource sharing in cloud environments.

**Encryption**
- Process of converting data into coded form to prevent unauthorized access. Used for protecting data at rest and in transit across AWS services and applications.

**Storage Fundamentals**
- Understanding of block, file, and object storage characteristics and use cases. Used for selecting appropriate storage services and designing data architecture solutions.

**Security Fundamentals**
- Core security concepts including authentication, authorization, and access controls. Used for implementing IAM policies, network security, and data protection strategies.

**DNS (Domain Name System)**
- System for translating domain names to IP addresses. Used for understanding Route 53, domain routing, and name resolution in distributed systems.

**DNSSEC (DNS Security Extensions)**
- Security extensions to DNS providing authentication and data integrity. Used for securing DNS queries and preventing DNS spoofing attacks.

**Database Fundamentals**
- Understanding of relational and NoSQL database concepts, ACID properties, and consistency models. Used for selecting appropriate database services and designing data storage solutions.

## Architectural Design Principles

**Resilient Architectures**
- Systems designed to handle and recover from failures automatically. Used to ensure high availability, fault tolerance, and business continuity in cloud applications.

**Failure Design Philosophy**
- AWS principle that "everything fails all the time" requiring proactive failure planning. Used to design systems that gracefully handle component failures and continue operating.

**Fault Tolerance**
- System's ability to continue operating despite component failures. Used to implement redundancy, failover mechanisms, and graceful degradation strategies.

**High Availability**
- System characteristic ensuring operational time meets or exceeds required levels. Used to minimize downtime through redundancy, monitoring, and automated recovery.

**Scalability**
- System's ability to handle increased load by adding resources. Used to accommodate growth and traffic spikes through horizontal or vertical scaling strategies.

**Elasticity**
- System's ability to automatically scale resources up or down based on demand. Used to optimize costs while maintaining performance during varying load conditions.

## Professional Development Context

**Solutions Architect Role**
- Professional responsible for designing cloud infrastructure and applications to meet business requirements. Used to create scalable, secure, and cost-effective solutions using AWS services.

**Developer Role**
- Professional who creates applications designed to handle failures and diagnose system issues. Used to build resilient applications that integrate with cloud services and handle distributed system challenges.

**Certification Depth Requirements**
- Need for comprehensive understanding beyond minimum exam requirements for real-world success. Used to ensure practical skills for actual job performance and career advancement.

**Continuous Learning**
- Ongoing process of updating knowledge as AWS services and best practices evolve. Used to maintain relevance and effectiveness in rapidly changing cloud technology landscape.
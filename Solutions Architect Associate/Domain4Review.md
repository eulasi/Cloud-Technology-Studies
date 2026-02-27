# AWS SAA-C03 Domain 4: Design Cost-Optimized Architectures - Terms & Definitions

## Core Cost Optimization Concepts

**Cost Optimization**
- Ability to deliver business value at the lowest price point without sacrificing requirements. Used to minimize expenses while maintaining performance, security, and reliability standards.

**Cost Optimization Pillar**
- AWS Well-Architected Framework pillar focusing on avoiding unnecessary costs and maximizing ROI. Used as foundation for making cost-effective architectural decisions. [AWS Well Architected Framework]

**Variable Cost Model**
- Cloud pricing where you only pay for resources consumed each month. Used to enable iterative cost optimization and eliminate capital expenses.

**Iterative Cost Optimization**
- Continuous process of monitoring, identifying, and implementing cost improvements monthly. Used to progressively reduce AWS spending through incremental changes.

## Cost Optimization Design Principles

**Right-Sizing**
- First step in cost optimization: selecting cheapest resource type that meets performance requirements. Used to eliminate over-provisioning and reduce waste across all services.

**Increase Elasticity**
- Using resources only when needed through auto-scaling and scheduling. Used to implement pay-for-what-you-use model and eliminate idle resource costs.

**Choose Right Pricing Model**
- Selecting appropriate purchasing options like On-Demand, Reserved, Savings Plans, or Spot. Used to maximize discounts based on usage patterns and commitment levels.

**Match Storage to Usage**
- Selecting appropriate storage tiers and types based on access patterns. Used to minimize storage costs while meeting performance requirements.

**Continual Improvement**
- Ongoing monitoring, measuring, and optimizing architecture based on actual usage. Used to adapt to changing requirements and identify new optimization opportunities.

## Storage Cost Optimization (Task Statement 4.1)

**Ephemeral Storage**
- Local instance storage included in EC2 hourly rate, not persistent. Used for temporary data and lowest compute-related storage cost.

**EBS Cost Optimization**
- Right-sizing volumes, choosing appropriate volume types, and deleting unattached volumes. Used to minimize block storage costs while meeting performance needs.

**EBS Volume Type Selection**
- Choosing between gp3, gp2, io2, io1, st1, sc1 based on IOPS and throughput needs. Used to avoid paying for performance you don't use.

**Provisioned IOPS vs GP2**
- Provisioned IOPS for consistent high performance; GP2 for bursting workloads. Switch to GP2 if bursting meets needs to save costs.

**Unattached EBS Volumes**
- Volumes not connected to instances still incurring charges. AWS Trusted Advisor identifies these for deletion to reduce costs.

**Amazon S3 Cost Optimization**
- Using appropriate storage classes, lifecycle policies, and Intelligent-Tiering. Used to minimize object storage costs based on access patterns.

**S3 Storage Classes**
- Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier Instant Retrieval, Glacier Flexible Retrieval, Glacier Deep Archive. Choose based on access frequency and retrieval time requirements.

**S3 Storage Class Tradeoffs**
- Lower storage costs come with higher retrieval costs and longer retrieval times. Used to balance storage and access costs based on usage patterns.

**S3 Lifecycle Configurations**
- Rules automatically transitioning objects between storage classes based on age. Used to move data to cheaper tiers as it becomes less frequently accessed.

**S3 Intelligent-Tiering**
- Storage class automatically moving objects between access tiers based on usage patterns. Used when access patterns are unknown or changing, eliminates manual lifecycle management.

**S3 Requester Pays**
- Configuration where requester pays for requests and data downloads instead of bucket owner. Used to shift costs to data consumers for shared datasets.

## Cost Monitoring and Management

**AWS Cost Explorer**
- Tool providing high-level interactive financial reports with drill-down capabilities. Used to visualize spending patterns and identify optimization opportunities.

**AWS Cost and Usage Report**
- Detailed billing report breaking down costs by hour, day, month, product, and resource tags. Used for granular cost analysis and chargeback.

**Cost Allocation Tags**
- Tags used to categorize and track AWS costs across resources. Used to filter views in Cost Explorer and allocate costs to departments or projects.

**Tagging Strategy**
- Consistent approach to applying tags across resources for cost tracking. Used to enable accurate cost allocation and analysis.

**AWS Budgets**
- Service for setting custom cost and usage budgets with automated alerts. Used to monitor spending and trigger actions when thresholds are exceeded.

**Budget Threshold Actions**
- Automated responses triggered when budget limits are reached. Used to prevent cost overruns through notifications or automated remediation.

**AWS Organizations Consolidated Billing**
- Centralized billing across multiple accounts with volume discounts. Used to simplify billing management and maximize savings through aggregated usage.

**AWS Trusted Advisor**
- Service providing recommendations for cost optimization, security, and performance. Used to identify underutilized resources and cost-saving opportunities.

**AWS Well-Architected Tool**
- Service for reviewing architectures against best practices including cost optimization. Used to identify areas for improvement and track remediation progress.

**Amazon CloudWatch for Cost**
- Monitoring service tracking resource utilization metrics for right-sizing decisions. Used to identify over-provisioned or underutilized resources.

## Data Transfer Cost Optimization

**Hybrid Storage Cost Optimization**
- Using DataSync, Snow Family, Transfer Family, and Storage Gateway efficiently. Choose based on data volume, frequency, and transfer speed requirements.

**AWS Snowball for Data Transfer**
- Physical device for secure, fast transfer of terabytes to petabytes. Used when network transfer is too slow, expensive, or impractical.

**AWS Snowmobile**
- Exabyte-scale data transfer service using shipping container. Used for massive data migrations exceeding 10 petabytes.

**Direct Connect for Data Transfer**
- Dedicated connection reducing data transfer costs for high-volume transfers. Used when consistent bandwidth and reduced transfer costs justify connection fees.

**Data Transfer Cost Minimization**
- Using CloudFront for caching and Direct Connect for dedicated bandwidth. Used to reduce data egress charges and improve performance.

**Amazon Data Lifecycle Manager**
- Service automating creation, retention, and deletion of EBS snapshots. Used to reduce storage costs by automatically deleting old backups.

**AWS Backup**
- Centralized backup service with automated retention policies. Used to manage backup lifecycle and eliminate unnecessary backup storage costs.

## Compute Cost Optimization (Task Statement 4.2)

**EC2 Pricing Models**
- On-Demand, Savings Plans, Reserved Instances, Spot Instances, Dedicated Hosts, Dedicated Instances. Choose based on workload characteristics and commitment level.

**On-Demand Instances**
- Pay-per-hour pricing with no commitments or upfront costs. Used for unpredictable workloads and short-term applications.

**Savings Plans**
- Flexible pricing offering significant savings for consistent compute usage. Used for EC2, Lambda, and Fargate with 1 or 3-year commitments.

**Reserved Instances**
- Discounted pricing for committed EC2 usage with 1 or 3-year terms. Used for predictable workloads with steady-state usage.

**Spot Instances**
- Up to 90% discount using spare EC2 capacity with possible interruptions. Used for fault-tolerant workloads like batch processing, HPC, and big data.

**Spot Instance Use Cases**
- Stateless web servers, batch processing, HPC, big data, CI/CD. Used when applications can tolerate interruptions and use fleet of servers.

**Dedicated Hosts**
- Physical servers dedicated to your use for compliance and licensing. Used when software licenses are tied to physical cores or sockets.

**Dedicated Instances**
- Instances running on hardware dedicated to single customer. Used for compliance requirements without managing physical servers.

**Scheduled Instances**
- Reserved capacity for specific time windows. Used for predictable recurring workloads running on specific schedule.

**Capacity Reservations**
- Reserved capacity in specific AZ without commitment discount. Used to ensure capacity availability for critical workloads.

**Instance Family Selection**
- Choosing compute-optimized, memory-optimized, storage-optimized, or general-purpose families. Used to match instance capabilities with workload requirements.

**Horizontal vs Vertical Scaling for Cost**
- Horizontal scaling (more smaller instances) often more cost-effective than vertical (larger instances). Used with auto-scaling to optimize costs dynamically.

**Managed Services for Cost Reduction**
- Using AWS-managed services to eliminate server management overhead. Used to reduce operational costs and focus on business value.

**AWS Outposts Pricing**
- Charged only for managed services by usage, excluding underlying EC2 and EBS. Used to understand hybrid infrastructure costs.

**Edge Computing Cost Benefits**
- Eliminating data center operations and server management costs. Used with CloudFront and IoT solutions for distributed computing.

**Auto Scaling for Cost**
- Scaling down during non-business hours and low-demand periods. Used to implement pay-for-what-you-use model automatically.

**Instance Size Selection**
- Choosing appropriate instance size based on actual resource requirements. Used to avoid over-provisioning and reduce costs.

**Smaller Instance Strategy**
- Using more smaller instances instead of fewer large ones for better granularity. Used to scale more precisely and reduce waste.

**CloudFormation for Scheduling**
- Using templates with tags to automate resource scheduling. Used to start/stop resources based on business hours.

## Load Balancer Cost Optimization

**Load Balancer Selection**
- Choosing ALB, NLB, or GLB based on requirements and cost implications. Consider both functionality needs and pricing differences.

**Application Load Balancer Cost**
- Charged per hour and per Load Balancer Capacity Unit (LCU). Used for HTTP/HTTPS traffic with content-based routing.

**Network Load Balancer Cost**
- Charged per hour and per Network Load Balancer Capacity Unit (NLCU). Used for TCP/UDP traffic requiring ultra-low latency.

**Gateway Load Balancer Cost**
- Charged per hour and per Gateway Load Balancer Capacity Unit (GLCU). Used for deploying third-party virtual appliances.

**ELB with Auto Scaling**
- Using load balancer metrics for scaling decisions and health checks. Used to optimize instance count based on actual traffic.

**RequestCountPerTarget Metric**
- ALB metric for scaling based on requests per instance. Used to scale proportionally to actual application load.

## Database Cost Optimization (Task Statement 4.3)

**Database Service Selection**
- Choosing appropriate database type based on access patterns and scale. Used to avoid expensive relational databases for all data types.

**Data Store Migration Strategies**
- Moving subsets to EC2/RDS, large objects to S3, or data to NoSQL. Used to optimize costs by using appropriate storage for each data type.

**DynamoDB Cost Benefits**
- Offloading administrative burdens and eliminating database management overhead. Used to reduce operational costs and improve scalability.

**Aurora Serverless vs Aurora**
- Aurora Serverless more cost-effective for intermittent, unpredictable workloads. Used when workload doesn't require constant database capacity.

**RDS Storage Auto Scaling**
- Automatic storage capacity increases based on usage. Used to avoid over-provisioning while ensuring capacity availability.

**Read Replica for Cost Optimization**
- Adding read replicas often more cost-effective than scaling up instance size. Used to handle read-heavy workloads without expensive vertical scaling.

**Caching vs Scaling Up**
- Using ElastiCache or DAX instead of larger database instances. Used to reduce database costs while improving performance.

**Database Backup Optimization**
- Setting appropriate retention periods to avoid unnecessary storage costs. Used to meet RPO requirements without over-retaining backups.

**Point-in-Time Recovery**
- Understanding which services support PITR and associated costs. Used to balance recovery capabilities with storage costs.

**RDS Engine Selection**
- Choosing between MySQL, PostgreSQL, MariaDB, Oracle, SQL Server. Consider licensing costs and feature requirements.

**Managed Database Services**
- Using RDS, Aurora, DynamoDB instead of self-managed databases. Used to reduce operational costs and eliminate server management.

## Network Cost Optimization (Task Statement 4.4)

**AWS Managed Networking**
- No need to manage physical network equipment, pay only for what you use. Used to eliminate capital expenses and operational overhead.

**API Call and Data Transfer Costs**
- Often-forgotten costs that can significantly impact bills. Used to understand complete cost picture of architectures.

**Hybrid Network Cost Optimization**
- Choosing appropriate connectivity options based on cost and requirements. Balance throughput, security, and cost considerations.

**Site-to-Site VPN vs Direct Connect**
- VPN more cost-effective for most use cases; Direct Connect for high throughput needs. Choose based on bandwidth requirements and cost sensitivity.

**EC2 Instance Connectivity Methods**
- SSH/RDP, Systems Manager Session Manager, EC2 Instance Connect. Understand cost implications of each method.

**VPC Peering vs Transit Gateway**
- VPC peering more cost-effective for simple connections; Transit Gateway for complex topologies. Consider data transfer charges and management overhead.

**Cross-Region Data Transfer Costs**
- Charges incurred when transferring data between AWS Regions. Used to understand when to keep resources in same region.

**VPC Gateway Endpoints**
- Free connectivity to S3 and DynamoDB within same region. Used to eliminate data transfer charges for these services.

**Cross-AZ Data Transfer**
- Charges for traffic crossing Availability Zone boundaries. Use resources from local AZ whenever possible to minimize costs.

**NAT Gateway Cost Optimization**
- Using shared NAT Gateway in development; per-AZ NAT Gateways in production. Balance cost savings with availability requirements.

**Single NAT Gateway Strategy**
- Deploying one NAT Gateway for development environments. Used to reduce costs when high availability isn't critical.

**Per-AZ NAT Gateway Strategy**
- Deploying NAT Gateway in each AZ for production. Used to ensure high availability despite higher costs.

**API Gateway Throttling**
- Controlling transaction rates per customer using usage plans and API keys. Used to manage costs and prevent abuse.

**API Gateway Usage Plans**
- Configuring limits and quotas for API access. Used to control costs and provide tiered service levels.

**Direct Connect Failover**
- Using Site-to-Site VPN as cost-effective backup for Direct Connect. Used to ensure connectivity without doubling Direct Connect costs.

**S3 API Call Costs**
- Charges for requests made to S3 in addition to storage and transfer. Used to understand complete S3 cost structure.

**S3 Data Transfer Costs**
- Charges for data transferred out of S3 buckets. Used to identify opportunities for CloudFront caching.

**CloudFront for Cost Optimization**
- Reducing S3 data transfer and API calls through edge caching. Used to lower costs while improving performance.

**CloudFront with S3 Origins**
- No charge for data transfer from S3 to CloudFront edge locations. Used to reduce origin costs and improve performance.

**CloudFront Regional Edge Caches**
- Additional caching layer at no extra cost reducing origin load. Used to decrease operational burden and lower operating costs.

**Data Transfer Within AWS**
- Strategies to minimize costs by keeping data in same AZ and Region. Used to avoid unnecessary data transfer charges.

**Regional Cost Differences**
- Some AWS Regions cost more than others. Select less expensive regions when location flexibility exists.

**Free Tier Utilization**
- Taking advantage of free tier offerings for many AWS services. Used to minimize costs for small workloads and testing.

## Monitoring for Cost Optimization

**CloudWatch for Cost Monitoring**
- Tracking resource utilization to identify right-sizing opportunities. Used to find over-provisioned or underutilized resources.

**AWS Health Dashboard**
- Monitoring service health and performance issues affecting costs. Used to identify problems impacting resource efficiency.

**VPC Reachability Analyzer**
- Analyzing network paths to identify connectivity issues. Used to troubleshoot and optimize network configurations.

**Transit Gateway Network Manager**
- Monitoring and managing Transit Gateway networks. Used to optimize complex network topologies.

**AWS Config**
- Tracking resource configurations and changes over time. Used to identify configuration drift affecting costs.

**Route Analyzer**
- Analyzing routing configurations for optimization opportunities. Used to ensure efficient traffic routing.

**Historical Cost Pattern Analysis**
- Reviewing past spending to identify trends and opportunities. Used to make data-driven optimization decisions.

**Same AZ/Region Strategy**
- Keeping data and compute in same location to avoid transfer costs. Used to minimize data transfer charges.

## Comprehensive Cost Optimization

**Measurable Cost Impact**
- Ability to see immediate cost reductions from architectural changes. Used to demonstrate value of optimization efforts.

**Monthly Optimization Cycle**
- Implementing different cost optimizations each month iteratively. Used to continuously reduce spending over time.

**Right-Sizing EC2 Instances**
- Adjusting instance types and sizes based on actual utilization. Used to eliminate waste from over-provisioned resources.

**Lambda Cost Optimization**
- Writing efficient functions consuming fewer resources and running faster. Used to reduce Lambda charges based on resource consumption and duration.

**Container Cost Optimization**
- Using smaller, lightweight containers and appropriate compute platforms. Used to reduce costs for containerized workloads.

**Compute Service Pricing Models**
- Understanding pricing for EC2, Lambda, Fargate, and other compute services. Used to select most cost-effective option for each workload.

**Cost Reporting with Tags**
- Configuring tags for use with Cost Explorer and other reporting tools. Used to enable detailed cost allocation and analysis.

**S3 Storage Class Automation**
- Using Intelligent-Tiering or Lifecycle Configurations for automatic transitions. Choose based on whether access patterns are predictable.

**Production Log Storage Example**
- Lifecycle Configurations for predictable access patterns (30 days IA, 90 days archive). Used when you know exactly when access patterns change.

**EBS Volume Lifecycle Management**
- Managing snapshot retention and deleting old backups. Used to reduce storage costs while meeting recovery requirements.

**Database Query Optimization**
- Tweaking queries and database design to reduce resource consumption. Used to improve performance and reduce costs simultaneously.

**Deep Service Knowledge Requirement**
- Understanding services, configurations, and pricing models thoroughly. Used to make informed cost optimization decisions.

**Requirements-First Approach**
- Finding solutions that meet requirements before optimizing for cost. Used to ensure functionality isn't sacrificed for cost savings.

**Multiple Design Evaluation**
- Creating several designs meeting requirements, then comparing costs. Used to select most cost-effective solution from viable options.

**VPC Cost Minimization**
- Optimizing NAT Gateway usage, network routes, and data transfer patterns. Used to reduce networking costs in development and production.

**Network Route Optimization**
- Configuring routes to minimize data transfer costs between regions, AZs, and services. Used to reduce unnecessary data transfer charges.

**Global Accelerator Cost Considerations**
- Understanding when Global Accelerator provides value versus cost. Used to balance performance improvements with additional expenses.
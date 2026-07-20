# AWS SAA-C03 Top 100 Facts to Memorize

Use this as a fast active-recall sheet. Cover the answer column and ask yourself: "What service or pattern does this clue point to?"

## How to Drill This File

1. Read 20 facts at a time.
2. Say the answer out loud before reading the explanation.
3. Mark any fact you miss.
4. Redrill missed facts the next day.
5. Practice explaining why the distractor is wrong.

## Security and Identity

| # | Memorize This | Exam Clue | Common Trap |
|---|---|---|---|
| 1 | IAM roles are preferred over IAM users for AWS services. | EC2, Lambda, ECS, or other AWS service needs AWS API permissions. | Hard-coding access keys. |
| 2 | IAM policies grant permissions; SCPs set maximum permissions for accounts/OUs. | Prevent every account in an OU from doing something. | Thinking SCPs grant access. |
| 3 | Explicit deny beats explicit allow. | Conflicting IAM, resource, or SCP permissions. | Assuming an allow overrides a deny. |
| 4 | IAM is global, not regional. | Identity applies across AWS account. | Looking for regional IAM setup. |
| 5 | The root user should be protected with MFA and avoided for daily tasks. | Account owner, billing, break-glass access. | Using root for automation. |
| 6 | STS provides temporary credentials. | Cross-account access, federation, AssumeRole. | Sharing long-term keys between accounts. |
| 7 | Resource-based policies are attached to resources like S3 buckets, SQS queues, KMS keys, and Lambda functions. | Cross-account access to a specific resource. | Only using identity policies. |
| 8 | Cognito is for application users, not AWS workforce administration. | Customer sign-up/sign-in for web or mobile app. | Creating IAM users for app customers. |
| 9 | IAM Identity Center is for workforce SSO to AWS accounts and apps. | Employees need centralized AWS account access. | Using Cognito for employees managing AWS. |
| 10 | KMS manages encryption keys; Secrets Manager stores and rotates secrets. | Encrypt data at rest vs rotate DB password. | Using KMS as a password vault. |
| 11 | Customer managed KMS keys give more control than AWS managed keys. | Need key policy control, rotation choices, audit separation. | Choosing AWS managed key for strict key-control requirement. |
| 12 | KMS key policies matter, especially for cross-account access. | Another account must use a KMS key. | IAM policy alone may not be enough. |
| 13 | Secrets Manager supports automatic rotation for supported secrets. | Rotate RDS credentials automatically. | Parameter Store when rotation is the main requirement. |
| 14 | Parameter Store is good for hierarchical config and simple secure strings. | Store app config like `/prod/db/host`. | Paying for Secrets Manager when rotation is not needed. |
| 15 | AWS WAF protects Layer 7 web apps from HTTP/S attacks. | SQL injection, XSS, rate-based web blocking. | Using SG/NACL for application-layer filtering. |
| 16 | AWS Shield Standard is automatic DDoS protection; Shield Advanced adds enhanced protection and support. | Business-critical DDoS protection. | Using WAF alone for DDoS response. |
| 17 | GuardDuty detects threats from logs and network signals. | Suspicious API calls, crypto mining, unusual DNS/network behavior. | Using Inspector for threat behavior. |
| 18 | Inspector scans vulnerabilities in EC2, ECR container images, and Lambda. | Find CVEs or vulnerable packages. | Using Macie for vulnerabilities. |
| 19 | Macie discovers sensitive data in S3. | Find PII in S3 buckets. | Using GuardDuty to classify data. |
| 20 | Security Hub centralizes security findings and compliance posture. | Aggregate findings from multiple AWS security services. | Treating Security Hub as the scanner itself. |

## Networking and Content Delivery

| # | Memorize This | Exam Clue | Common Trap |
|---|---|---|---|
| 21 | A VPC is regional; subnets are AZ-specific. | Design across multiple AZs. | Treating a subnet as regional. |
| 22 | Public subnets need a route to an Internet Gateway. | Internet-facing ALB or public EC2. | Public subnet without route table path. |
| 23 | Private subnet instances should use NAT Gateway for outbound IPv4 internet access. | Private EC2 needs OS updates. | Putting NAT Gateway in a private subnet. |
| 24 | NAT Gateway allows outbound-initiated traffic, not inbound public access. | Private resources call external APIs. | Using NAT for inbound web traffic. |
| 25 | For production HA, place NAT Gateways in each AZ and route same-AZ private subnets to them. | Avoid AZ dependency and cross-AZ data cost. | One NAT Gateway for mission-critical production. |
| 26 | Egress-only Internet Gateway is for outbound IPv6 from private subnets. | Private IPv6 resources need internet egress. | Using NAT Gateway for IPv6 egress. |
| 27 | Security groups are stateful and allow-only. | Return traffic automatically allowed. | Trying to create a deny rule. |
| 28 | NACLs are stateless and support allow and deny rules. | Subnet-level explicit deny. | Forgetting ephemeral return ports. |
| 29 | Gateway endpoints are for S3 and DynamoDB. | Private access without NAT cost to S3/DynamoDB. | Using gateway endpoint for CloudWatch or SSM. |
| 30 | Interface endpoints use PrivateLink ENIs for many AWS services. | Private access to Secrets Manager, CloudWatch, SSM, KMS, etc. | Assuming interface endpoints are free. |
| 31 | VPC peering is non-transitive. | A peers with B and B peers with C. A cannot route through B to C. | Designing peering as a hub. |
| 32 | Transit Gateway is the scalable hub for many VPCs and hybrid networks. | Many VPCs, central routing, VPN/DX attachments. | Using peering mesh at large scale. |
| 33 | Site-to-Site VPN is quick and encrypted over the internet. | Fast hybrid setup, lower cost. | Expecting dedicated consistent bandwidth. |
| 34 | Direct Connect provides dedicated private connectivity with more predictable performance. | Consistent bandwidth, lower latency, hybrid enterprise link. | Assuming it is encrypted by default. |
| 35 | ALB is Layer 7 for HTTP/HTTPS routing. | Path-based or host-based routing. | Choosing NLB for URL path rules. |
| 36 | NLB is Layer 4 for TCP/UDP/TLS, high performance, and static IP support. | UDP, source IP preservation, static IP. | Choosing ALB for UDP. |
| 37 | Gateway Load Balancer is for third-party network appliances. | Firewall/inspection appliance fleet. | Using ALB for transparent appliance insertion. |
| 38 | CloudFront caches HTTP/S content at edge locations. | Static assets, global low latency, S3 origin, signed URLs. | Choosing Global Accelerator for cacheable content. |
| 39 | Global Accelerator improves network path with anycast static IPs but does not cache. | Non-cacheable TCP/UDP, static IP, fast regional failover. | Choosing CloudFront for gaming UDP. |
| 40 | Route 53 is DNS with routing policies and health checks. | Weighted, latency, failover, geolocation DNS. | Treating Route 53 as a load balancer replacement. |

## Storage

| # | Memorize This | Exam Clue | Common Trap |
|---|---|---|---|
| 41 | S3 is object storage, not block or file storage. | Static content, backups, archives, data lake. | Using S3 as an EC2 boot disk. |
| 42 | S3 is region-scoped for data, but designed for AZ failure durability. | Regional bucket, high durability. | Calling S3 a single-AZ service. |
| 43 | S3 Standard is for frequently accessed data. | Hot objects, low latency. | Using IA for hot reads. |
| 44 | S3 Intelligent-Tiering is for unknown or changing access patterns. | "Access pattern is unpredictable." | Using lifecycle rules when no pattern is known. |
| 45 | S3 Standard-IA is for infrequent access with multi-AZ resilience. | Rare access but quick retrieval. | Using Deep Archive for immediate access. |
| 46 | S3 One Zone-IA is cheaper but stores data in one AZ. | Re-creatable, infrequently accessed data. | Using it for critical data. |
| 47 | Glacier Instant Retrieval is archive storage with milliseconds retrieval. | Rare access but immediate retrieval required. | Choosing Deep Archive. |
| 48 | Glacier Flexible Retrieval is archive with minutes-to-hours retrieval. | Archive where retrieval can wait. | Choosing it for real-time restore. |
| 49 | Glacier Deep Archive is lowest-cost long-term archive with hours retrieval. | Compliance archive rarely restored. | Choosing it for urgent access. |
| 50 | S3 lifecycle policies transition or expire objects automatically. | Move logs to archive after 90 days. | Manually moving objects. |
| 51 | S3 versioning helps recover overwritten or deleted objects. | Accidental delete protection. | Thinking replication alone is backup. |
| 52 | S3 Object Lock supports WORM retention. | Compliance, cannot delete or modify for retention period. | Using versioning alone for WORM. |
| 53 | S3 Cross-Region Replication requires versioning. | Copy objects to another region for DR/compliance. | Forgetting versioning. |
| 54 | S3 Transfer Acceleration speeds long-distance uploads using edge locations. | Global users upload to S3 faster. | Using CloudFront for upload acceleration. |
| 55 | Use CloudFront OAC/OAI to keep S3 origins private. | Serve private S3 content through CloudFront. | Making the S3 bucket public. |
| 56 | EBS is block storage for EC2 and is AZ-scoped. | Boot volume or database disk. | Sharing it broadly across AZs. |
| 57 | EBS snapshots are point-in-time backups stored in AWS-managed S3 infrastructure. | Back up EBS or create volume in another AZ/region. | Treating snapshot as live replication. |
| 58 | gp3 is the general-purpose EBS default answer for cost/performance flexibility. | General EC2 volume with configurable IOPS/throughput. | Overusing io2 for normal workloads. |
| 59 | io2/io2 Block Express is for highest-performance, mission-critical IOPS needs. | Very high IOPS, low latency database. | Choosing gp3 when provisioned high IOPS is required. |
| 60 | Instance store is temporary storage tied to the physical host. | Scratch, cache, temporary data. | Storing persistent critical data. |
| 61 | EFS is managed NFS shared file storage for Linux across AZs. | Many EC2 instances need same file system. | Choosing EBS for shared Linux files. |
| 62 | EFS One Zone is cheaper but less resilient than regional EFS. | Cost-sensitive, noncritical shared files. | Using it for critical multi-AZ requirement. |
| 63 | FSx for Windows is for SMB, NTFS, and Active Directory integration. | Windows file share. | Choosing EFS. |
| 64 | FSx for Lustre is for high-performance HPC/ML/media workloads. | Lustre, scratch, high throughput, S3 integration. | Choosing EFS for HPC. |
| 65 | Storage Gateway bridges on-premises apps to AWS storage. | Local cache with cloud-backed storage. | Using DataSync for ongoing local gateway semantics. |

## Databases and Caching

| # | Memorize This | Exam Clue | Common Trap |
|---|---|---|---|
| 66 | RDS is managed relational database for standard engines. | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server. | Choosing DynamoDB for SQL joins. |
| 67 | RDS Multi-AZ is for high availability and automatic failover. | Survive AZ failure. | Using Multi-AZ for read scaling. |
| 68 | RDS read replicas are for read scaling and some DR patterns. | Offload read-heavy traffic. | Assuming automatic failover like Multi-AZ. |
| 69 | RDS backups support point-in-time recovery within retention. | Restore database to earlier time. | Confusing backup with read replica. |
| 70 | RDS Proxy pools database connections. | Lambda or many app connections overwhelm RDS. | Scaling DB connections directly without proxy/cache. |
| 71 | Aurora is MySQL/PostgreSQL-compatible and AWS-optimized. | Better performance/failover than standard RDS. | Choosing Aurora for unsupported engines. |
| 72 | Aurora storage is distributed across multiple AZs. | Shared cluster volume and high availability. | Thinking it works like one EBS volume. |
| 73 | Aurora replicas support read scaling and failover targets. | Read traffic plus HA. | Treating them exactly like standard RDS replicas. |
| 74 | Aurora Global Database is for global reads and cross-region DR. | Low-latency reads worldwide, fast regional recovery. | Using basic Multi-AZ for regional disaster. |
| 75 | Aurora Serverless fits intermittent or unpredictable relational workloads. | Variable usage, scale capacity automatically. | Using provisioned capacity for sporadic workload. |
| 76 | DynamoDB is serverless NoSQL key-value/document storage. | Massive scale, single-digit millisecond latency. | Using it for complex joins. |
| 77 | DynamoDB partition key design controls scalability and hot partition risk. | Uneven traffic to one key. | Ignoring access patterns. |
| 78 | DynamoDB on-demand capacity is for unpredictable traffic. | Unknown or spiky request volume. | Provisioned capacity without predictable demand. |
| 79 | DynamoDB provisioned capacity with auto scaling is for predictable workloads. | Known steady traffic and cost control. | On-demand for stable high volume when provisioned is cheaper. |
| 80 | DynamoDB Global Tables provide multi-region active-active access. | Local reads/writes in multiple regions. | Using RDS read replica for active-active NoSQL. |
| 81 | DAX is a DynamoDB-specific in-memory cache. | Microsecond DynamoDB reads. | Using DAX for RDS/Aurora. |
| 82 | ElastiCache is a general in-memory cache for app/database acceleration. | Reduce database load, cache sessions or query results. | Treating cache as durable primary database. |
| 83 | Redis supports richer data structures and persistence features than Memcached. | Sorted sets, pub/sub, replication, persistence. | Choosing Memcached when Redis features are required. |
| 84 | Memcached is simpler for disposable distributed cache. | Simple cache, no persistence needed. | Choosing it for HA/persistence requirements. |
| 85 | Redshift is for analytical data warehousing, not OLTP app transactions. | BI, columnar analytics, warehouse. | Using Redshift as app backend database. |

## Compute, Scaling, and Resilience

| # | Memorize This | Exam Clue | Common Trap |
|---|---|---|---|
| 86 | Lambda is serverless event-driven compute with a 15-minute maximum runtime. | Short event processing, API backend, automation. | Choosing Lambda for long-running jobs. |
| 87 | Lambda memory setting also affects CPU allocation. | Function is slow and CPU-bound. | Only increasing timeout. |
| 88 | Provisioned Concurrency reduces Lambda cold-start impact. | Predictable low-latency serverless requirement. | Using it for every function regardless of cost. |
| 89 | API Gateway exposes REST, HTTP, and WebSocket APIs. | Managed API front door for Lambda/services. | Using ALB when API management features are required. |
| 90 | Step Functions orchestrates workflows with state, retries, branches, and long-running processes. | Coordinate multiple Lambdas/services. | One Lambda trying to manage complex workflow state. |
| 91 | ECS is AWS-native container orchestration. | Run Docker containers without Kubernetes requirement. | Choosing EKS whenever containers appear. |
| 92 | EKS is managed Kubernetes. | Existing Kubernetes workloads, portability, Kubernetes APIs. | Choosing EKS for simple AWS-native containers. |
| 93 | Fargate runs containers without managing EC2 hosts. | Serverless containers. | Needing host-level customization, GPUs, or custom agents. |
| 94 | EC2 Auto Scaling replaces unhealthy instances and adjusts capacity. | Maintain desired capacity across AZs. | Load balancer alone replacing instances. |
| 95 | Target tracking scaling keeps a metric near a target value. | Keep average CPU around 50 percent. | Overcomplicating with step scaling. |
| 96 | ALB health checks plus Auto Scaling improve app availability. | Route only to healthy targets and replace bad ones. | Health check without replacement mechanism. |
| 97 | Horizontal scaling adds more instances; vertical scaling uses bigger instances. | Scale out vs scale up. | Choosing scale up for a distributed web tier when scale out fits. |
| 98 | Multi-AZ protects against AZ failure; multi-region protects against regional failure. | DR scope. | Paying for multi-region when Multi-AZ meets requirement. |
| 99 | RTO is how long recovery can take; RPO is how much data loss is acceptable. | Choose backup/pilot/warm/active-active. | Mixing up time to recover and data loss window. |
| 100 | DR cost and speed increase together: backup and restore, pilot light, warm standby, active-active. | Cheapest DR that meets RTO/RPO. | Choosing active-active when warm standby satisfies requirements. |

## Bonus Facts Worth Knowing

| # | Memorize This | Exam Clue | Common Trap |
|---|---|---|---|
| B1 | SQS Standard has maximum throughput with best-effort ordering and possible duplicates. | Scale queue processing. | Assuming exactly-once ordering. |
| B2 | SQS FIFO preserves order within message groups and supports deduplication. | Strict order or exactly-once processing. | Using FIFO when ordering is not required. |
| B3 | Visibility timeout hides a message while a consumer processes it. | Same message processed twice. | Setting visibility timeout too short. |
| B4 | Dead-letter queues collect messages that fail repeatedly. | Troubleshoot poison messages. | Letting failed messages retry forever. |
| B5 | SNS is for pub/sub fanout. | One message to many subscribers. | Using SQS alone for fanout. |
| B6 | EventBridge is for event bus routing, SaaS integrations, schedules, archive, and replay. | Rule-based event routing. | Using it as a simple worker queue. |
| B7 | Kinesis Data Streams is for custom real-time stream processing and replay. | Multiple consumers process ordered stream records. | Choosing SQS for streaming analytics. |
| B8 | Kinesis Firehose delivers streaming data to destinations with minimal management. | Stream into S3/Redshift/OpenSearch. | Building consumers when Firehose is enough. |
| B9 | Athena is serverless SQL over data in S3. | Query logs/data lake without infrastructure. | Using RDS for ad-hoc S3 queries. |
| B10 | Glue provides ETL, crawlers, and the Data Catalog. | Discover schema and transform data. | Using Athena for ETL. |
| B11 | EMR is managed Spark/Hadoop big data processing. | Big data framework requirement. | Using EMR for simple serverless SQL. |
| B12 | QuickSight is BI visualization. | Dashboards for business users. | Treating it as ETL or warehouse. |
| B13 | CloudWatch is for metrics, logs, alarms, dashboards, and events. | Alarm on CPU, collect app logs. | Using it to identify API caller. |
| B14 | CloudTrail records AWS API activity. | Who changed or deleted a resource. | Using it for performance metrics. |
| B15 | AWS Config tracks resource configuration and compliance. | Was this bucket public? Is this config compliant? | Using CloudTrail as compliance state engine. |
| B16 | X-Ray traces requests through distributed applications. | Find latency bottleneck in microservices. | Using X-Ray for billing or API audit. |
| B17 | Cost Explorer analyzes cost trends. | Visualize spend by service/account/tag. | Using Budgets for deep historical analysis. |
| B18 | AWS Budgets alerts on cost/usage thresholds. | Notify when forecasted spend exceeds limit. | Expecting Budgets to stop resources automatically by default. |
| B19 | Cost and Usage Report is the most detailed billing dataset. | Detailed billing export to S3/Athena/Redshift. | Using Cost Explorer when raw detail is required. |
| B20 | Trusted Advisor gives best-practice recommendations. | Identify idle resources, service limits, security gaps. | Treating it as a full monitoring system. |
| B21 | Savings Plans discount steady compute usage across supported services. | EC2, Lambda, Fargate commitment. | Using Spot for non-interruptible steady workloads. |
| B22 | Reserved Instances discount specific steady resources like EC2/RDS. | Predictable database or instance usage. | Choosing RI when broad compute flexibility is required. |
| B23 | Spot Instances are cheapest for interruptible fault-tolerant workloads. | Batch, stateless workers, flexible start/end. | Using Spot for critical database primary. |
| B24 | Data transfer out to the internet usually costs money. | Global users downloading content. | Ignoring egress costs. |
| B25 | CloudFront can reduce origin load and improve latency. | S3/ALB content served worldwide. | Thinking it only improves performance, not cost. |

## One-Page Memory Map

| Category | Fast Rule |
|---|---|
| Object storage | S3 |
| Block storage | EBS |
| Shared Linux file system | EFS |
| Windows SMB file system | FSx for Windows |
| HPC file system | FSx for Lustre |
| Standard relational DB | RDS |
| High-performance MySQL/PostgreSQL | Aurora |
| Serverless NoSQL | DynamoDB |
| General cache | ElastiCache |
| DynamoDB cache | DAX |
| Queue | SQS |
| Fanout | SNS |
| Event routing | EventBridge |
| Workflow orchestration | Step Functions |
| Short event compute | Lambda |
| Containers without hosts | Fargate |
| Kubernetes | EKS |
| Public internet for VPC | Internet Gateway |
| Private outbound IPv4 | NAT Gateway |
| Private S3/DynamoDB access | Gateway endpoint |
| Private AWS API access | Interface endpoint |
| Two VPCs | VPC peering |
| Many VPCs | Transit Gateway |
| HTTP routing | ALB |
| TCP/UDP/static IP | NLB |
| Edge cache | CloudFront |
| Static anycast IP acceleration | Global Accelerator |
| DNS routing | Route 53 |
| Web exploit protection | WAF |
| DDoS protection | Shield |
| Threat detection | GuardDuty |
| Vulnerability scanning | Inspector |
| Sensitive S3 data | Macie |
| API audit | CloudTrail |
| Metrics/logs/alarms | CloudWatch |
| Config compliance | AWS Config |
| Request tracing | X-Ray |

## Final Drill Questions

| Question | Answer |
|---|---|
| Which service gives private S3 access from a VPC without NAT charges? | Gateway endpoint |
| Which service should Lambda use to avoid overwhelming RDS connections? | RDS Proxy |
| Which database supports multi-region active-active key-value access? | DynamoDB Global Tables |
| Which routing policy sends users to the lowest-latency region? | Route 53 latency-based routing |
| Which DR strategy is cheapest but slowest? | Backup and restore |
| Which service identifies who changed a security group? | CloudTrail |
| Which service finds PII in S3? | Macie |
| Which service blocks SQL injection at the edge or ALB? | AWS WAF |
| Which load balancer supports UDP? | Network Load Balancer |
| Which S3 class is lowest cost for long-term archive? | Glacier Deep Archive |


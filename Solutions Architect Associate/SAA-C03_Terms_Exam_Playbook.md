# AWS SAA-C03 Terms Exam Playbook

This guide expands the high-yield AWS terms already mentioned in the SAA-C03 notes. Use it when a question gives requirements and expects you to recognize the best-fit service from security, resilience, performance, and cost clues.

## Quick Architecture Diagram

```mermaid
flowchart LR
    Users[Users] --> R53[Route 53]
    R53 --> CF[CloudFront]
    CF --> WAF[AWS WAF]
    WAF --> ALB[Application Load Balancer]
    ALB --> ASG[EC2 Auto Scaling Group]
    ALB --> ECS[ECS or EKS Service]
    ALB --> Lambda[Lambda via API Gateway]
    ASG --> RDS[(RDS or Aurora)]
    ECS --> DDB[(DynamoDB)]
    Lambda --> SQS[SQS Queue]
    SNS[SNS Topic] --> SQS
    EventBridge[EventBridge Bus] --> Lambda
    ASG --> EFS[(EFS)]
    ASG --> EBS[(EBS)]
    CF --> S3[(S3 Origin)]
    PrivateSubnets[Private Subnets] --> NAT[NAT Gateway]
    PrivateSubnets --> VPCE[VPC Endpoints]
    OnPrem[On-Premises] --> DX[Direct Connect or VPN]
    DX --> TGW[Transit Gateway]
    TGW --> PrivateSubnets
    IAM[IAM, KMS, CloudTrail, CloudWatch, GuardDuty] -. secure and observe .-> ASG
```

## Amazon S3

| Topic | Exam Notes |
|---|---|
| What it is | Regional object storage for durable, massively scalable storage of objects in buckets. |
| When AWS wants you to use it | Static websites, backups, archives, data lakes, logs, media, cross-region replication, event sources, and CloudFront origins. |
| When NOT to use it | Block storage for operating systems, low-latency file locking, shared POSIX file systems, or frequently changing small database records. |
| Common exam scenarios | Store static assets behind CloudFront, lifecycle objects to Glacier, enable versioning and Object Lock, CRR for DR, presigned URLs for temporary access. |
| Pricing considerations | Pay for storage class, requests, retrievals, replication, lifecycle transitions, and data transfer out. Intelligent-Tiering has monitoring fees. |
| Security considerations | Block Public Access, bucket policies, IAM, ACLs only when needed, SSE-S3, SSE-KMS, bucket keys, access logs, CloudTrail data events. |
| Performance considerations | Automatically scales, use multipart upload for large files, Transfer Acceleration for distant uploads, prefix partitioning is usually automatic now. |
| Common distractor answers | EBS for static websites, EFS for object archives, Glacier directly for hot access, public bucket instead of CloudFront OAC. |
| Memory tricks | S3 means "stuff storage": objects, not disks or mounted file systems. |
| Comparison table | Object storage: S3. Block storage: EBS. Shared file storage: EFS or FSx. |
| Architecture diagram | Users -> CloudFront -> S3 bucket with OAC; apps -> VPC Gateway Endpoint -> S3. |
| Exam tips | If the clue says 11 9s durability, lifecycle, data lake, or static website, S3 is probably involved. |

## Amazon EBS

| Topic | Exam Notes |
|---|---|
| What it is | AZ-scoped block storage volumes attached to EC2 instances. |
| When AWS wants you to use it | EC2 boot volumes, databases on EC2, low-latency block storage, predictable IOPS or throughput. |
| When NOT to use it | Shared multi-instance file storage across AZs, object storage, serverless storage, or storage independent of EC2. |
| Common exam scenarios | Choose gp3 for general purpose, io2 Block Express for highest IOPS, snapshots for backup, DLM for lifecycle, encryption with KMS. |
| Pricing considerations | Pay for provisioned GB, provisioned IOPS or throughput on some types, snapshots, and cross-region snapshot copies. Unattached volumes still cost money. |
| Security considerations | Encrypt volumes and snapshots with KMS, use IAM for snapshot sharing, avoid public snapshots. |
| Performance considerations | gp3 separates size from IOPS and throughput, io2 for mission-critical low latency, st1 for throughput-intensive sequential workloads. |
| Common distractor answers | EFS for boot volume, S3 for mounted database volume, instance store for persistent data. |
| Memory tricks | EBS is "Elastic Block for Servers": disk-like storage for EC2. |
| Comparison table | EBS is single-AZ block; EFS is multi-AZ NFS; FSx is managed specialty file storage. |
| Architecture diagram | EC2 instance in one AZ -> attached EBS volume -> snapshot stored in S3-managed storage. |
| Exam tips | If a question says "attached to an EC2 instance" or "boot volume," think EBS. |

## Amazon EFS

| Topic | Exam Notes |
|---|---|
| What it is | Managed elastic NFS file system for Linux workloads across multiple AZs. |
| When AWS wants you to use it | Shared file storage for many EC2 instances, containers, Lambda functions, content repositories, home directories. |
| When NOT to use it | Windows-native SMB workloads, high-performance HPC scratch storage, object archives, or single-instance block workloads. |
| Common exam scenarios | Mount to instances in multiple AZs, use lifecycle to EFS-IA, choose regional for HA or One Zone for cost-sensitive workloads. |
| Pricing considerations | Pay for storage used, throughput mode, IA retrievals, and optional provisioned throughput. One Zone is cheaper but less resilient. |
| Security considerations | Security groups on mount targets, IAM authorization, access points, encryption in transit and at rest. |
| Performance considerations | General Purpose mode for latency-sensitive workloads, Max I/O for massive parallelism, Elastic Throughput for variable workloads. |
| Common distractor answers | EBS when multiple instances need shared files, FSx for Linux NFS without special requirements, S3 for POSIX semantics. |
| Memory tricks | EFS is "Elastic File Share" for Linux. |
| Comparison table | Use EFS when the requirement says shared NFS and Linux. |
| Architecture diagram | EC2 instances in private subnets -> EFS mount targets in each AZ -> one regional file system. |
| Exam tips | "Multiple EC2 instances need the same file system" is the classic EFS clue. |

## Amazon FSx

| Topic | Exam Notes |
|---|---|
| What it is | Managed file systems for specialized workloads: Windows File Server, Lustre, NetApp ONTAP, and OpenZFS. |
| When AWS wants you to use it | Windows SMB shares, Active Directory integration, HPC, ML, media processing, or enterprise file migrations. |
| When NOT to use it | Generic Linux NFS with simple needs, object storage, or block storage for one EC2 instance. |
| Common exam scenarios | FSx for Windows for SMB and AD, FSx for Lustre for high-throughput compute linked to S3. |
| Pricing considerations | Pay for storage, throughput capacity, backups, and data transfer. Lustre can be scratch or persistent. |
| Security considerations | VPC-only access, security groups, AD integration for Windows, KMS encryption. |
| Performance considerations | Lustre is optimized for high throughput and low latency at scale; Windows FSx supports SMB and Windows ACLs. |
| Common distractor answers | EFS for Windows SMB, S3 for HPC file system, EBS for many-host shared storage. |
| Memory tricks | FSx means "file system extra": pick the flavor that matches the workload. |
| Comparison table | EFS equals NFS/Linux; FSx for Windows equals SMB/AD; FSx for Lustre equals HPC. |
| Architecture diagram | HPC fleet -> FSx for Lustre -> linked S3 bucket for input and output. |
| Exam tips | If the exam names Windows, SMB, AD, Lustre, or HPC, FSx is usually the signal. |

## Amazon RDS

| Topic | Exam Notes |
|---|---|
| What it is | Managed relational database service for engines such as MySQL, PostgreSQL, MariaDB, Oracle, and SQL Server. |
| When AWS wants you to use it | Managed relational databases with SQL, joins, transactions, backups, patching, Multi-AZ, and read replicas. |
| When NOT to use it | Massive key-value scale, unpredictable serverless NoSQL access, graph queries, or when you need full OS-level database control. |
| Common exam scenarios | Multi-AZ for HA, read replicas for read scaling, RDS Proxy for Lambda connection pooling, automated backups for PITR. |
| Pricing considerations | Pay for instance, storage, IOPS, backups beyond included retention, read replicas, Multi-AZ standby, and data transfer. Reserved DB instances can reduce steady costs. |
| Security considerations | Private subnets, security groups, IAM authentication for supported engines, KMS encryption, Secrets Manager, no public access unless required. |
| Performance considerations | Scale vertically, add read replicas, use Performance Insights, use Proxy for connection storms, choose storage type carefully. |
| Common distractor answers | Multi-AZ for read scaling, read replica for automatic failover only, DynamoDB for SQL joins. |
| Memory tricks | RDS is "relational database service": SQL first. |
| Comparison table | RDS gives managed standard engines; Aurora gives cloud-native relational performance and storage architecture. |
| Architecture diagram | App in private subnet -> RDS primary in AZ A -> synchronous standby in AZ B. |
| Exam tips | Multi-AZ equals availability; read replica equals read performance. |

## Amazon Aurora

| Topic | Exam Notes |
|---|---|
| What it is | AWS cloud-optimized relational database compatible with MySQL and PostgreSQL, using distributed shared storage. |
| When AWS wants you to use it | High-performance relational workloads, fast failover, many read replicas, global databases, serverless relational capacity. |
| When NOT to use it | Non-relational access patterns, unsupported database engines, lowest-cost small databases, or strict engine feature compatibility that standard RDS handles better. |
| Common exam scenarios | Aurora Replicas for HA and reads, Aurora Global Database for low-latency global reads and DR, Aurora Serverless for intermittent workloads. |
| Pricing considerations | Pay for instances or ACUs, storage, I/O, backup, global replication, and data transfer. Often more capable but not always cheapest. |
| Security considerations | KMS encryption, IAM auth, private subnets, security groups, Secrets Manager, audit logs. |
| Performance considerations | Shared storage has six copies across three AZs, fast replica lag, faster failover than traditional RDS. |
| Common distractor answers | RDS read replica when the clue asks for fastest cross-region DR, DynamoDB when SQL joins are required. |
| Memory tricks | Aurora is "AWS relational turbo mode." |
| Comparison table | Aurora is relational like RDS, but more AWS-native for scaling and resilience. |
| Architecture diagram | Aurora writer -> shared cluster volume across 3 AZs -> Aurora readers -> optional global secondary region. |
| Exam tips | If the clue says MySQL/PostgreSQL compatible plus high performance or global database, Aurora rises to the top. |

## Amazon DynamoDB

| Topic | Exam Notes |
|---|---|
| What it is | Fully managed serverless NoSQL key-value and document database. |
| When AWS wants you to use it | Massive scale, predictable single-digit millisecond latency, simple key-based access, serverless applications, event-driven streams. |
| When NOT to use it | Complex joins, ad-hoc SQL analytics, highly relational data, or frequent multi-item transactional patterns beyond DynamoDB's design. |
| Common exam scenarios | On-demand capacity for unpredictable traffic, provisioned with auto scaling for predictable traffic, Global Tables for multi-region active-active, DAX for microsecond reads. |
| Pricing considerations | Pay for read/write capacity or on-demand requests, storage, streams, backups, global table replication, and DAX if used. |
| Security considerations | IAM fine-grained access, KMS encryption, VPC gateway endpoint, PITR, backups, resource policies. |
| Performance considerations | Design partition keys to avoid hot partitions, use GSIs for alternate access patterns, DAX for read-heavy low-latency workloads. |
| Common distractor answers | Aurora for simple key-value at huge scale, ElastiCache as durable database, RDS for serverless NoSQL. |
| Memory tricks | DynamoDB is "durable dictionary at scale." |
| Comparison table | DynamoDB is NoSQL and access-pattern driven; Aurora is relational and query driven. |
| Architecture diagram | API Gateway -> Lambda -> DynamoDB table -> Streams -> Lambda consumer. |
| Exam tips | If the question says "any scale," "key-value," "serverless," or "single-digit millisecond," think DynamoDB. |

## AWS Lambda

| Topic | Exam Notes |
|---|---|
| What it is | Serverless function compute that runs code in response to events. |
| When AWS wants you to use it | Event processing, lightweight APIs, automation, data transformation, glue logic, unpredictable or spiky workloads. |
| When NOT to use it | Long-running tasks over 15 minutes, workloads needing persistent local state, custom OS access, or steady heavy compute where containers or EC2 are cheaper. |
| Common exam scenarios | Trigger from S3, SQS, EventBridge, API Gateway; use reserved concurrency; use RDS Proxy for relational DB connections. |
| Pricing considerations | Pay per request and duration based on memory. Provisioned Concurrency adds cost. Free tier can help small workloads. |
| Security considerations | Execution roles, least privilege, environment variable encryption, VPC access only when needed, Secrets Manager for secrets. |
| Performance considerations | Memory controls CPU allocation, cold starts matter, keep dependencies small, use Provisioned Concurrency for predictable low latency. |
| Common distractor answers | Lambda for 2-hour jobs, Lambda for Kubernetes orchestration, EC2 for tiny event glue. |
| Memory tricks | Lambda is "run this when that happens." |
| Comparison table | Lambda for functions; Fargate for containers; EC2 for server control. |
| Architecture diagram | Event source -> Lambda -> downstream AWS service. |
| Exam tips | Watch for 15-minute maximum duration and concurrency clues. |

## Amazon ECS, Amazon EKS, and AWS Fargate

| Topic | Exam Notes |
|---|---|
| What it is | ECS is AWS-native container orchestration, EKS is managed Kubernetes, and Fargate is serverless compute for containers. |
| When AWS wants you to use it | ECS for simple AWS-managed containers, EKS for Kubernetes requirements, Fargate when you do not want to manage EC2 hosts. |
| When NOT to use it | Lambda-sized event tasks, workloads requiring full VM control, or simple static sites. |
| Common exam scenarios | ECS on Fargate for operational simplicity, ECS on EC2 for host control, EKS for Kubernetes portability, ALB for container routing. |
| Pricing considerations | ECS control plane has no separate charge, EKS cluster control plane costs money, Fargate charges per vCPU and memory, EC2 launch type charges for instances. |
| Security considerations | Task roles, execution roles, image scanning in ECR, private subnets, security groups, Secrets Manager, least privilege. |
| Performance considerations | Fargate removes host tuning; EC2 launch type allows instance choice, placement, GPUs, and custom agents. |
| Common distractor answers | EKS when Kubernetes is not mentioned, Lambda for long-running containers, Fargate when host-level customization is required. |
| Memory tricks | ECS is AWS containers, EKS is Kubernetes, Fargate is no servers. |
| Comparison table | ECS/EKS orchestrate; Fargate runs containers without host management. |
| Architecture diagram | ALB -> ECS/EKS service -> tasks or pods on Fargate or EC2. |
| Exam tips | If the clue says Kubernetes, pick EKS. If it says reduce operations for containers, pick Fargate. |

## Amazon SQS

| Topic | Exam Notes |
|---|---|
| What it is | Managed message queue for asynchronous decoupling between producers and consumers. |
| When AWS wants you to use it | Buffer work, smooth traffic spikes, prevent cascading failures, fanout target from SNS, retry failed processing. |
| When NOT to use it | Broadcast push to many protocols, complex event routing, real-time streaming analytics, or synchronous request-response. |
| Common exam scenarios | Standard queue for maximum throughput, FIFO for ordering and exactly-once processing, DLQ for failed messages, visibility timeout tuning. |
| Pricing considerations | Pay per API request and payload size chunks; long polling reduces empty receive costs. |
| Security considerations | IAM policies, queue policies, SSE-SQS or SSE-KMS, VPC endpoints, least privilege. |
| Performance considerations | Standard scales nearly unlimited with best-effort ordering; FIFO preserves order within message groups with lower throughput. |
| Common distractor answers | SNS when a queue is required, EventBridge when buffering and worker polling are required, FIFO when ordering is not required. |
| Memory tricks | SQS is "someone queues stuff." |
| Comparison table | SQS queues work; SNS pushes notifications; EventBridge routes events. |
| Architecture diagram | Producer -> SQS queue -> worker Auto Scaling group or Lambda. |
| Exam tips | If one component is faster than another, SQS is often the buffer. |

## Amazon SNS

| Topic | Exam Notes |
|---|---|
| What it is | Managed pub/sub notification service that pushes messages to subscribers. |
| When AWS wants you to use it | Fanout to multiple SQS queues, Lambda functions, HTTP endpoints, SMS, email, or mobile push. |
| When NOT to use it | Durable worker queue by itself, complex filtering across SaaS/event sources, ordered task processing unless using FIFO topics with FIFO queues. |
| Common exam scenarios | SNS -> multiple SQS queues for parallel processing, notification alerts, mobile push, message filtering. |
| Pricing considerations | Pay per publish, delivery attempts, and protocol-specific delivery costs such as SMS. |
| Security considerations | Topic policies, IAM, KMS encryption, private publishing through VPC endpoints where applicable. |
| Performance considerations | Push-based fanout, high throughput, filtering reduces downstream work. |
| Common distractor answers | SQS for fanout by itself, EventBridge for simple pub/sub notification, SNS when durable polling queue is required. |
| Memory tricks | SNS is "send notification simultaneously." |
| Comparison table | SNS broadcasts; SQS buffers; EventBridge routes. |
| Architecture diagram | App -> SNS topic -> SQS queue A, SQS queue B, Lambda, email. |
| Exam tips | If the clue says "fanout," SNS is the usual answer. |

## Amazon EventBridge

| Topic | Exam Notes |
|---|---|
| What it is | Serverless event bus for routing events from AWS services, SaaS apps, and custom applications. |
| When AWS wants you to use it | Event-driven architectures, scheduled events, SaaS integrations, rule-based routing to multiple AWS targets. |
| When NOT to use it | Simple high-throughput queue buffering, mobile push notifications, ordered task processing. |
| Common exam scenarios | Route S3 or AWS service events to Lambda, build custom event buses, use Scheduler for cron-like tasks, archive and replay events. |
| Pricing considerations | Pay per event published, archive, replay, and some scheduler invocations. |
| Security considerations | IAM, event bus policies for cross-account events, KMS where supported, least privilege target permissions. |
| Performance considerations | Good for routing and filtering; not a streaming data platform like Kinesis. |
| Common distractor answers | SNS for SaaS event routing, SQS for event bus, Kinesis for low-volume service events. |
| Memory tricks | EventBridge is "event router with rules." |
| Comparison table | EventBridge decides where events go; SNS broadcasts; SQS waits for workers. |
| Architecture diagram | SaaS/AWS/custom source -> EventBridge bus -> rules -> Lambda, Step Functions, SQS. |
| Exam tips | "SaaS integration," "event bus," or "rule-based routing" points to EventBridge. |

## Amazon CloudFront

| Topic | Exam Notes |
|---|---|
| What it is | Content delivery network that caches content at edge locations. |
| When AWS wants you to use it | Global low-latency delivery for websites, APIs, S3 content, signed URLs/cookies, TLS at edge, origin protection. |
| When NOT to use it | Non-HTTP TCP/UDP acceleration, static private network connectivity, or regional load balancing only. |
| Common exam scenarios | S3 origin with OAC, ALB origin, WAF at edge, signed URLs, cache policies, origin failover. |
| Pricing considerations | Pay for data transfer out, HTTP requests, invalidations beyond free tier, functions, and Lambda@Edge. Can reduce origin data transfer. |
| Security considerations | OAC for S3, WAF, Shield Standard, TLS certificates in us-east-1 for distributions, geo restrictions, signed access. |
| Performance considerations | Cache hit ratio matters, choose TTLs and cache keys carefully, edge locations reduce latency. |
| Common distractor answers | Global Accelerator for cacheable HTTP content, S3 Transfer Acceleration for content delivery, Route 53 for caching. |
| Memory tricks | CloudFront puts content in front of users. |
| Comparison table | CloudFront caches HTTP; Global Accelerator accelerates TCP/UDP without caching. |
| Architecture diagram | Users worldwide -> CloudFront edge -> regional ALB or S3 origin. |
| Exam tips | If the question says cache static content globally, pick CloudFront. |

## AWS Global Accelerator

| Topic | Exam Notes |
|---|---|
| What it is | Networking service that uses static anycast IPs and the AWS global network to improve availability and performance. |
| When AWS wants you to use it | Low-latency global routing for TCP/UDP apps, static IPs, fast regional failover, gaming or non-HTTP workloads. |
| When NOT to use it | Cacheable web content, DNS-only routing, private VPC connectivity, or replacing CloudFront for static assets. |
| Common exam scenarios | Route users to nearest healthy ALB/NLB/EC2/EIP endpoint, preserve static IPs, fail over across regions quickly. |
| Pricing considerations | Pay hourly accelerator charge and data transfer premium. |
| Security considerations | Works with public endpoints, combine with Shield, security groups, NACLs, and WAF when endpoint is ALB. |
| Performance considerations | Improves network path and failover, but does not cache. |
| Common distractor answers | CloudFront for TCP gaming, Route 53 when static anycast IPs are required, Direct Connect for internet user acceleration. |
| Memory tricks | Global Accelerator accelerates the path, not the content. |
| Comparison table | CloudFront equals edge cache; Global Accelerator equals optimized global network path. |
| Architecture diagram | Users -> anycast static IPs -> AWS edge -> nearest healthy regional endpoint. |
| Exam tips | Static IP plus global failover is a strong Global Accelerator clue. |

## Amazon Route 53

| Topic | Exam Notes |
|---|---|
| What it is | Managed DNS service with domain registration, health checks, and routing policies. |
| When AWS wants you to use it | DNS resolution, failover routing, latency routing, weighted routing, geolocation, private hosted zones. |
| When NOT to use it | Content caching, network packet filtering, application-layer routing after traffic reaches a load balancer. |
| Common exam scenarios | Failover to DR site, latency-based routing, weighted blue/green deployments, alias records to AWS resources. |
| Pricing considerations | Pay for hosted zones, queries, health checks, and domain registration. |
| Security considerations | IAM, DNSSEC for domains where applicable, private hosted zones for internal records. |
| Performance considerations | DNS TTL controls failover responsiveness; Route 53 health checks can route away from unhealthy endpoints. |
| Common distractor answers | CloudFront for DNS failover, ALB for cross-region DNS, Global Accelerator when only DNS routing is needed. |
| Memory tricks | Route 53 routes names to endpoints. |
| Comparison table | Route 53 chooses DNS answers; ALB distributes HTTP traffic; Global Accelerator uses anycast IPs. |
| Architecture diagram | Client resolver -> Route 53 hosted zone -> ALB, CloudFront, or DR endpoint. |
| Exam tips | Know alias records and routing policies cold. |

## VPC

| Topic | Exam Notes |
|---|---|
| What it is | Regional logically isolated network for AWS resources. |
| When AWS wants you to use it | Network segmentation, private subnets, routing, security groups, NACLs, gateways, endpoints, hybrid connectivity. |
| When NOT to use it | Global identity management, object storage configuration, or services that are global and not placed in a VPC. |
| Common exam scenarios | Public web tier, private app and DB tiers, NAT for outbound private traffic, endpoints for private AWS service access. |
| Pricing considerations | VPC itself is free, but NAT Gateways, endpoints, data transfer, VPN, Transit Gateway, and flow logs can cost money. |
| Security considerations | Use private subnets for internal resources, SGs and NACLs, flow logs, endpoints, least-privilege routing. |
| Performance considerations | Keep traffic in the same AZ when possible, use endpoints to reduce NAT dependency, design CIDRs to avoid overlap. |
| Common distractor answers | Security group as subnet firewall, NACL as stateful instance firewall, NAT Gateway for inbound public access. |
| Memory tricks | VPC is your AWS network boundary. |
| Comparison table | Subnets are AZ-specific slices of a regional VPC. |
| Architecture diagram | VPC -> public subnets with ALB/NAT, private subnets with app/db, route tables decide paths. |
| Exam tips | Route tables determine reachability. Security groups and NACLs filter traffic. |

## Internet Gateway

| Topic | Exam Notes |
|---|---|
| What it is | Horizontally scaled VPC component that enables internet connectivity for public subnets. |
| When AWS wants you to use it | Public IPv4/IPv6 resources need inbound and outbound internet access. |
| When NOT to use it | Private subnet outbound-only access, private AWS service access, VPC-to-VPC connectivity. |
| Common exam scenarios | Attach IGW to VPC, add route `0.0.0.0/0` to IGW, assign public IP to instance or use ALB. |
| Pricing considerations | IGW itself has no hourly charge, but data transfer out applies. |
| Security considerations | Public route plus public IP exposes resources; use SGs, NACLs, ALB, WAF, and least privilege. |
| Performance considerations | Managed and horizontally scaled; bottlenecks are usually instances or network design. |
| Common distractor answers | NAT Gateway for inbound internet, VPC endpoint for public websites, Transit Gateway for internet egress. |
| Memory tricks | IGW is the front door to the internet. |
| Comparison table | IGW is bidirectional for public subnets; NAT Gateway is outbound for private subnets. |
| Architecture diagram | Public subnet route table -> IGW -> internet. |
| Exam tips | A public subnet needs a route to IGW, and the resource needs a public IPv4 or IPv6 path. |

## NAT Gateway

| Topic | Exam Notes |
|---|---|
| What it is | Managed NAT service that allows private subnet resources to initiate outbound internet access. |
| When AWS wants you to use it | Private EC2 instances need software updates or external API calls without inbound internet reachability. |
| When NOT to use it | Inbound access from internet, private access to S3/DynamoDB when gateway endpoints fit, IPv6-only outbound where egress-only IGW is better. |
| Common exam scenarios | NAT Gateway in public subnet, route private subnet `0.0.0.0/0` to NAT, one NAT per AZ for production HA. |
| Pricing considerations | Hourly charge and per-GB processing charge. Cross-AZ NAT traffic adds data transfer cost. |
| Security considerations | Does not allow unsolicited inbound connections; still use SGs and NACLs. |
| Performance considerations | Managed scaling, but AZ placement matters for availability and cost. |
| Common distractor answers | Internet Gateway for private outbound-only traffic, NAT Gateway in private subnet, one NAT for highly available production. |
| Memory tricks | NAT lets private things call out. |
| Comparison table | NAT Gateway equals outbound private IPv4; egress-only IGW equals outbound private IPv6. |
| Architecture diagram | Private subnet -> route table -> NAT Gateway in public subnet -> IGW -> internet. |
| Exam tips | The NAT Gateway must be in a public subnet with a route to an IGW. |

## Security Groups

| Topic | Exam Notes |
|---|---|
| What it is | Stateful virtual firewall attached to elastic network interfaces and resources. |
| When AWS wants you to use it | Instance, ALB, RDS, Lambda ENI, and service-level traffic control. |
| When NOT to use it | Explicit deny rules, subnet-wide stateless filtering, blocking known bad IPs at edge. |
| Common exam scenarios | Allow ALB to EC2 on app port, allow app SG to RDS SG on database port, no need for return rules. |
| Pricing considerations | No direct charge. |
| Security considerations | Least privilege inbound and outbound, reference SGs instead of IPs when possible. |
| Performance considerations | Stateful and managed; rule complexity usually matters more for operations than performance. |
| Common distractor answers | Add deny rule to SG, use SG for subnet-wide firewall, open database to `0.0.0.0/0`. |
| Memory tricks | Security groups are stateful resource guards. |
| Comparison table | SGs are stateful allow-only; NACLs are stateless allow and deny. |
| Architecture diagram | ALB SG -> allows app SG; app SG -> allows DB SG. |
| Exam tips | If return traffic is mentioned, remember SGs automatically allow it. |

## Network ACLs

| Topic | Exam Notes |
|---|---|
| What it is | Stateless subnet-level firewall with numbered allow and deny rules. |
| When AWS wants you to use it | Broad subnet guardrails, explicit denies, blocking specific IP ranges, extra network layer controls. |
| When NOT to use it | Fine-grained app-to-database resource relationships or stateful return traffic handling. |
| Common exam scenarios | Allow ephemeral ports for return traffic, rules evaluated lowest number first, default NACL allows all, custom NACL denies all until rules added. |
| Pricing considerations | No direct charge. |
| Security considerations | Must configure inbound and outbound separately; explicit deny is possible. |
| Performance considerations | Keep rules clear and ordered; incorrect ephemeral ports cause connectivity failures. |
| Common distractor answers | Rely on NACL statefulness, use SG deny rule, ignore outbound return traffic. |
| Memory tricks | NACLs need rules in and out. |
| Comparison table | NACL equals subnet and stateless; SG equals resource and stateful. |
| Architecture diagram | Subnet boundary -> NACL rules -> resources with SGs. |
| Exam tips | If the answer mentions explicit deny at subnet level, NACL is likely. |

## VPC Endpoints and AWS PrivateLink

| Topic | Exam Notes |
|---|---|
| What it is | Private connectivity from VPCs to AWS services or endpoint services without public internet paths. |
| When AWS wants you to use it | Keep traffic private, avoid NAT Gateway costs for supported services, connect privately to S3, DynamoDB, APIs, or partner services. |
| When NOT to use it | Public internet access, cross-VPC full mesh routing, on-premises dedicated connectivity by itself. |
| Common exam scenarios | Gateway endpoint for S3/DynamoDB, interface endpoint for most other AWS services, endpoint policies for access control. |
| Pricing considerations | Gateway endpoints have no hourly charge; interface endpoints charge hourly per AZ plus data processing. |
| Security considerations | Endpoint policies, SGs on interface endpoints, private DNS, IAM, no public IP required. |
| Performance considerations | Reduces dependency on NAT/IGW and keeps traffic on AWS network. |
| Common distractor answers | NAT Gateway for S3 access from private subnet, gateway endpoint for CloudWatch, interface endpoint as free option. |
| Memory tricks | Gateway endpoints are the S3/DynamoDB special case. |
| Comparison table | Gateway endpoint: route table target. Interface endpoint: ENI with private IP. |
| Architecture diagram | Private subnet -> route table gateway endpoint -> S3; private subnet -> interface endpoint ENI -> AWS API. |
| Exam tips | S3 and DynamoDB should trigger gateway endpoint unless the question specifically needs interface endpoint features. |

## VPC Peering

| Topic | Exam Notes |
|---|---|
| What it is | Direct private network connection between two VPCs. |
| When AWS wants you to use it | Simple one-to-one VPC connectivity with non-overlapping CIDRs. |
| When NOT to use it | Large hub-and-spoke networks, transitive routing, overlapping CIDRs, many VPCs at scale. |
| Common exam scenarios | Connect two VPCs in same or different accounts/regions, update route tables on both sides. |
| Pricing considerations | No hourly charge, but data transfer charges apply, especially cross-AZ or cross-region. |
| Security considerations | No transitive routing; control routes and SG references where supported. |
| Performance considerations | Private connectivity with no gateway bottleneck, but route management grows with each connection. |
| Common distractor answers | Peering for hundreds of VPCs, peering through a peered VPC, peering with overlapping CIDRs. |
| Memory tricks | Peering is a direct handshake, not a hub. |
| Comparison table | VPC Peering for simple pairings; Transit Gateway for scalable hub-and-spoke. |
| Architecture diagram | VPC A <-> VPC B with route tables pointing to peering connection. |
| Exam tips | "No transitive routing" is the key exam phrase. |

## AWS Transit Gateway

| Topic | Exam Notes |
|---|---|
| What it is | Regional network transit hub connecting VPCs, VPNs, and Direct Connect through a central router. |
| When AWS wants you to use it | Many VPCs, hub-and-spoke routing, centralized inspection, hybrid network simplification. |
| When NOT to use it | One or two simple VPC connections where peering is cheaper and sufficient. |
| Common exam scenarios | Replace many peering links, connect on-premises to many VPCs, share through AWS RAM, use route tables for segmentation. |
| Pricing considerations | Hourly attachment charges and data processing charges. Can reduce operational complexity despite cost. |
| Security considerations | Route table segmentation, centralized firewalling, RAM sharing controls, no overlapping CIDRs. |
| Performance considerations | Scales better operationally than peering mesh; regional service with inter-region peering available. |
| Common distractor answers | VPC peering for large network mesh, NAT Gateway for VPC-to-VPC routing, IGW for private hybrid connectivity. |
| Memory tricks | Transit Gateway is the cloud network hub. |
| Comparison table | Peering is point-to-point; Transit Gateway is hub-and-spoke. |
| Architecture diagram | VPCs + VPN + Direct Connect Gateway -> Transit Gateway -> route tables. |
| Exam tips | If there are many VPCs or simplified routing is required, Transit Gateway wins. |

## AWS Direct Connect and VPN

| Topic | Exam Notes |
|---|---|
| What it is | Direct Connect is dedicated private connectivity to AWS; Site-to-Site VPN is encrypted connectivity over the internet. |
| When AWS wants you to use it | Direct Connect for consistent high bandwidth and lower latency; VPN for quick, encrypted, lower-cost hybrid connectivity. |
| When NOT to use it | Internet user acceleration, VPC-internal routing only, or managed file transfer by itself. |
| Common exam scenarios | VPN backup for Direct Connect, Direct Connect Gateway for multi-region VPC access, VPN for fast setup. |
| Pricing considerations | Direct Connect has port-hour and data transfer charges; VPN has hourly tunnel charges and data transfer. |
| Security considerations | VPN encrypts over internet; Direct Connect is private but often paired with VPN or MACsec for encryption requirements. |
| Performance considerations | Direct Connect gives more predictable bandwidth; VPN depends on internet path and tunnel limits. |
| Common distractor answers | Direct Connect when the requirement says immediate setup, VPN when dedicated bandwidth is mandatory. |
| Memory tricks | VPN is fast to start; Direct Connect is steady and dedicated. |
| Comparison table | VPN equals encrypted internet tunnel; Direct Connect equals dedicated private circuit. |
| Architecture diagram | On-premises router -> VPN or Direct Connect -> VGW/TGW -> VPCs. |
| Exam tips | "Consistent performance" is Direct Connect; "quick and cost-effective" is VPN. |

## Elastic Load Balancing

| Topic | Exam Notes |
|---|---|
| What it is | Managed service distributing traffic across multiple targets such as EC2, containers, IPs, and Lambda. |
| When AWS wants you to use it | High availability across AZs, health checks, traffic distribution, SSL termination, path or host routing. |
| When NOT to use it | DNS-level global routing only, message buffering, static content caching. |
| Common exam scenarios | ALB for HTTP/HTTPS Layer 7, NLB for TCP/UDP Layer 4 and static IP, Gateway Load Balancer for network appliances. |
| Pricing considerations | Pay per hour and load balancer capacity units or equivalent usage dimensions. |
| Security considerations | SGs for ALB, TLS listeners, WAF integration for ALB, private/internal load balancers. |
| Performance considerations | ALB for advanced HTTP routing, NLB for very high performance and low latency TCP/UDP. |
| Common distractor answers | ALB for UDP, NLB for path-based routing, Route 53 as full replacement for health-aware load balancing. |
| Memory tricks | ALB sees HTTP; NLB sees connections; GLB sees appliances. |
| Comparison table | ALB L7, NLB L4, GWLB appliance insertion. |
| Architecture diagram | Internet -> ALB -> target groups across multiple AZs. |
| Exam tips | Path-based routing means ALB. Extreme TCP performance or static IP means NLB. |

## Amazon Route 53 Health Checks and Disaster Recovery

| Topic | Exam Notes |
|---|---|
| What it is | DNS health monitoring and routing used with DR patterns. |
| When AWS wants you to use it | Failover routing, active-passive DR, latency routing, weighted deployments. |
| When NOT to use it | Sub-second failover, stateful database replication by itself, application-layer routing inside one region. |
| Common exam scenarios | Backup and restore, pilot light, warm standby, multi-site active-active, RTO/RPO matching. |
| Pricing considerations | Higher resilience costs more: backup and restore is cheapest; active-active is most expensive. |
| Security considerations | Replicate encrypted backups, least privilege in DR account/region, test failover procedures. |
| Performance considerations | DNS TTL affects failover speed; active-active improves latency but adds complexity. |
| Common distractor answers | Backup and restore for near-zero RTO, active-active for lowest cost, read replica as full app DR. |
| Memory tricks | DR choices trade cost for speed. |
| Comparison table | Backup < pilot light < warm standby < active-active by cost and recovery speed. |
| Architecture diagram | Primary region + standby region + Route 53 failover health checks. |
| Exam tips | Match the cheapest architecture that satisfies RTO and RPO. |

## IAM

| Topic | Exam Notes |
|---|---|
| What it is | Global identity and access management service for users, groups, roles, and policies. |
| When AWS wants you to use it | Least privilege, service roles, cross-account access, federation, permissions boundaries, temporary credentials. |
| When NOT to use it | Application end-user sign-up/sign-in where Cognito fits, network firewalling, encryption key management by itself. |
| Common exam scenarios | Use roles for EC2/Lambda, avoid hard-coded credentials, STS for temporary access, SCPs for organization guardrails. |
| Pricing considerations | IAM has no direct charge. |
| Security considerations | MFA, least privilege, explicit deny wins, rotate access keys, prefer roles, protect root user. |
| Performance considerations | IAM is global; eventual consistency can matter briefly after policy changes. |
| Common distractor answers | Store access keys in code, use root user for automation, use users instead of roles for AWS services. |
| Memory tricks | IAM answers "who can do what to which resource under what conditions." |
| Comparison table | IAM controls permissions; KMS controls encryption keys; Cognito controls app users. |
| Architecture diagram | Principal -> IAM policy evaluation -> AWS API action -> resource. |
| Exam tips | Prefer temporary credentials and roles almost every time. |

## AWS Organizations, SCPs, and Control Tower

| Topic | Exam Notes |
|---|---|
| What it is | Organizations manages accounts, SCPs set permission guardrails, Control Tower creates governed landing zones. |
| When AWS wants you to use it | Multi-account governance, consolidated billing, preventive guardrails, account factory, environment isolation. |
| When NOT to use it | Single-account permission grants only, replacing IAM identity policies, or application authentication. |
| Common exam scenarios | SCP denies leaving approved regions, separate prod/dev/security accounts, Control Tower for automated landing zone. |
| Pricing considerations | Organizations and SCPs have no direct charge; member account resources still cost money. Control Tower uses underlying services. |
| Security considerations | SCPs do not grant permissions; they only limit maximum permissions. Use OUs, centralized logging, and audit accounts. |
| Performance considerations | Not a runtime performance service. |
| Common distractor answers | SCP to grant S3 access, IAM policy to restrict every account globally when SCP is asked, Control Tower for one EC2 role. |
| Memory tricks | SCPs are permission ceilings, not permission grants. |
| Comparison table | Organizations groups accounts; SCPs restrict accounts; Control Tower sets up governance. |
| Architecture diagram | Organization root -> OUs -> accounts -> SCP guardrails. |
| Exam tips | If the requirement says "all accounts in an OU must be prevented," think SCP. |

## AWS KMS

| Topic | Exam Notes |
|---|---|
| What it is | Managed key service for creating and controlling cryptographic keys. |
| When AWS wants you to use it | Encryption at rest for EBS, S3, RDS, DynamoDB, Lambda env vars, Secrets Manager, CloudTrail logs. |
| When NOT to use it | Storing secrets directly, TLS certificate issuance, application authentication. |
| Common exam scenarios | Customer managed keys for key policy control, automatic rotation, cross-account key use, SSE-KMS for S3. |
| Pricing considerations | Customer managed keys and API requests cost money; AWS managed keys generally have lower management overhead. |
| Security considerations | Key policies, IAM policies, grants, rotation, separation of duties, CloudTrail auditing. |
| Performance considerations | KMS API quotas can matter for very high request volumes; use data key caching where appropriate. |
| Common distractor answers | Secrets Manager for encryption keys, ACM for data-at-rest encryption, IAM policy without key policy for cross-account KMS use. |
| Memory tricks | KMS manages keys, not secrets. |
| Comparison table | KMS encrypts; Secrets Manager stores and rotates secrets; ACM manages public/private TLS certificates. |
| Architecture diagram | Service -> KMS key -> encrypt/decrypt data key -> encrypted data at rest. |
| Exam tips | For compliance and customer control of encryption keys, choose customer managed KMS keys. |

## AWS Secrets Manager and Systems Manager Parameter Store

| Topic | Exam Notes |
|---|---|
| What it is | Services for storing configuration and secrets; Secrets Manager specializes in secret rotation. |
| When AWS wants you to use it | Secrets Manager for database credentials and rotation; Parameter Store for hierarchical config and lower-cost simple secure strings. |
| When NOT to use it | Encryption key lifecycle management, public certificates, hard-coded app config. |
| Common exam scenarios | Rotate RDS credentials automatically, retrieve secrets from Lambda/ECS, store application config by environment path. |
| Pricing considerations | Secrets Manager charges per secret and API calls; Parameter Store standard parameters can be cheaper. |
| Security considerations | KMS encryption, IAM path-based access, resource policies where supported, no plaintext env vars for sensitive values. |
| Performance considerations | Cache secrets client-side for high-volume apps to reduce latency and cost. |
| Common distractor answers | KMS to store DB password, plain environment variables, S3 text file for secrets. |
| Memory tricks | Secrets Manager rotates secrets; Parameter Store stores parameters. |
| Comparison table | Need rotation: Secrets Manager. Need low-cost config hierarchy: Parameter Store. |
| Architecture diagram | App role -> Secrets Manager -> KMS decrypt -> database credentials. |
| Exam tips | The word "automatic rotation" is a Secrets Manager clue. |

## Amazon Cognito

| Topic | Exam Notes |
|---|---|
| What it is | Managed identity service for application users. |
| When AWS wants you to use it | User sign-up/sign-in, social federation, mobile/web app authentication, temporary AWS credentials through identity pools. |
| When NOT to use it | Workforce access to AWS accounts, service-to-service roles, encryption key management. |
| Common exam scenarios | User pools authenticate users; identity pools provide temporary AWS credentials for app users. |
| Pricing considerations | Monthly active users and advanced security features can affect cost. |
| Security considerations | MFA, hosted UI, app clients, identity providers, token validation, least-privilege IAM roles for identity pools. |
| Performance considerations | Managed service; design token caching and refresh correctly. |
| Common distractor answers | IAM users for millions of app users, IAM Identity Center for app customer login, Secrets Manager for auth. |
| Memory tricks | Cognito is customer/app identity. |
| Comparison table | Cognito for app users; IAM Identity Center for workforce; IAM for AWS principals. |
| Architecture diagram | User -> Cognito User Pool -> JWT -> API Gateway/Lambda. |
| Exam tips | If the app needs user registration and login, Cognito is the exam-friendly choice. |

## AWS WAF and AWS Shield

| Topic | Exam Notes |
|---|---|
| What it is | WAF filters Layer 7 web requests; Shield protects against DDoS attacks. |
| When AWS wants you to use it | WAF for SQL injection, XSS, IP sets, bot control; Shield Advanced for enhanced DDoS protection and support. |
| When NOT to use it | Instance-level port control, malware scanning, identity permissions, DDoS-independent data classification. |
| Common exam scenarios | Attach WAF to CloudFront, ALB, API Gateway, AppSync; Shield Standard included automatically; Shield Advanced for business-critical DDoS. |
| Pricing considerations | WAF charges for web ACLs, rules, and requests; Shield Advanced has monthly cost. |
| Security considerations | Managed rules, rate-based rules, logging, least privilege admin access, combine with CloudFront/ALB. |
| Performance considerations | Edge deployment with CloudFront can block bad traffic before origin. |
| Common distractor answers | Security group for SQL injection, GuardDuty to block web exploits directly, NACL for HTTP header filtering. |
| Memory tricks | WAF reads web requests; Shield absorbs DDoS. |
| Comparison table | WAF equals app-layer filtering; Shield equals DDoS protection. |
| Architecture diagram | Internet -> CloudFront -> WAF -> ALB -> app. |
| Exam tips | SQL injection and XSS are WAF clues. DDoS response is Shield. |

## GuardDuty, Inspector, Macie, Detective, and Security Hub

| Topic | Exam Notes |
|---|---|
| What it is | Security detection, vulnerability, sensitive data, investigation, and posture aggregation services. |
| When AWS wants you to use it | GuardDuty for threat detection, Inspector for vulnerability scanning, Macie for S3 sensitive data discovery, Detective for investigations, Security Hub for centralized findings. |
| When NOT to use it | Replacing IAM/SCP guardrails, encrypting data, or blocking web exploits directly. |
| Common exam scenarios | GuardDuty finds suspicious API/network behavior, Inspector scans EC2/ECR/Lambda vulnerabilities, Macie finds PII in S3, Security Hub aggregates findings. |
| Pricing considerations | Each service has usage-based charges; enable where findings justify cost and compliance needs. |
| Security considerations | Centralize findings, integrate with EventBridge for response, delegate admin accounts, least privilege. |
| Performance considerations | Mostly out-of-band analysis; not in the application request path. |
| Common distractor answers | Macie for EC2 vulnerabilities, Inspector for S3 PII, GuardDuty for compliance aggregation dashboard. |
| Memory tricks | GuardDuty guards threats; Inspector inspects vulnerabilities; Macie maps sensitive S3 data. |
| Comparison table | See the security comparison file for detailed service choice. |
| Architecture diagram | Logs/resources -> detection services -> Security Hub -> EventBridge -> response workflow. |
| Exam tips | Match the service to the finding type, not just the word "security." |

## Amazon CloudWatch, CloudTrail, AWS Config, and X-Ray

| Topic | Exam Notes |
|---|---|
| What it is | Observability and audit services: metrics/logs/events, API audit, configuration compliance, and distributed tracing. |
| When AWS wants you to use it | CloudWatch for metrics/logs/alarms, CloudTrail for who did what, Config for resource configuration history/compliance, X-Ray for request tracing. |
| When NOT to use it | CloudTrail for CPU alarms, CloudWatch for historical API identity audit only, Config for app latency tracing. |
| Common exam scenarios | Trigger Auto Scaling from CloudWatch alarms, investigate API changes with CloudTrail, detect noncompliant S3 buckets with Config, trace microservices with X-Ray. |
| Pricing considerations | Logs ingestion/storage, custom metrics, dashboards, alarms, trails, Config items/rules, and X-Ray traces can all cost money. |
| Security considerations | Encrypt logs, centralize audit account, protect log integrity, use least-privilege access. |
| Performance considerations | Custom metrics and detailed monitoring improve responsiveness; X-Ray sampling avoids excessive overhead. |
| Common distractor answers | CloudWatch as audit trail, CloudTrail as performance dashboard, Config as threat detection. |
| Memory tricks | CloudWatch watches operations; CloudTrail trails API calls; Config remembers resource states; X-Ray traces requests. |
| Comparison table | Metrics: CloudWatch. API audit: CloudTrail. Compliance state: Config. Trace: X-Ray. |
| Architecture diagram | AWS services -> CloudWatch/CloudTrail/Config/X-Ray -> alarms/findings -> SNS/EventBridge. |
| Exam tips | "Who changed this?" is CloudTrail. "Is this resource compliant?" is Config. |

## Amazon API Gateway and AWS Step Functions

| Topic | Exam Notes |
|---|---|
| What it is | API Gateway exposes managed APIs; Step Functions orchestrates workflows and state machines. |
| When AWS wants you to use it | API Gateway for REST/HTTP/WebSocket front doors, throttling, auth integration; Step Functions for multi-step workflows and long-running orchestration. |
| When NOT to use it | API Gateway for internal queue buffering, Step Functions for single simple function calls with no workflow state. |
| Common exam scenarios | API Gateway -> Lambda, throttling and usage plans, Step Functions to coordinate Lambdas beyond 15 minutes or with retries/branches. |
| Pricing considerations | API requests, data transfer, cache, Step Functions state transitions or duration for Express workflows. |
| Security considerations | IAM, Lambda authorizers, Cognito authorizers, WAF, resource policies, private APIs. |
| Performance considerations | API Gateway caching and throttling; Step Functions Standard for durable workflows, Express for high-volume short workflows. |
| Common distractor answers | Lambda alone for a 3-hour workflow, ALB when API management features are required, SQS for branching workflow state. |
| Memory tricks | API Gateway is the front door; Step Functions is the flow chart. |
| Comparison table | API Gateway exposes requests; Step Functions coordinates steps. |
| Architecture diagram | Client -> API Gateway -> Lambda -> Step Functions -> services. |
| Exam tips | "Orchestrate," "retry," "branch," or "state" means Step Functions. |

## Amazon Kinesis, AWS Glue, Athena, EMR, Redshift, and QuickSight

| Topic | Exam Notes |
|---|---|
| What it is | Analytics stack for streaming, ETL, querying, big data processing, warehousing, and visualization. |
| When AWS wants you to use it | Kinesis for streaming data, Glue for ETL/catalog, Athena for serverless S3 SQL, EMR for Spark/Hadoop, Redshift for data warehouse, QuickSight for BI dashboards. |
| When NOT to use it | OLTP app database, simple queue buffering, or low-volume event routing where SQS/EventBridge fits better. |
| Common exam scenarios | Firehose delivers streams to S3/Redshift/OpenSearch, Athena queries S3 data lake, Glue crawlers create Data Catalog, EMR runs big Spark jobs. |
| Pricing considerations | Kinesis shards/throughput or Firehose volume, Glue DPUs, Athena per TB scanned, EMR cluster resources, Redshift nodes/serverless usage, QuickSight users. |
| Security considerations | KMS encryption, IAM, Lake Formation permissions, VPC endpoints, private subnets for clusters. |
| Performance considerations | Partition and compress S3 data for Athena, size shards for Kinesis, use columnar formats, choose EMR for heavy distributed processing. |
| Common distractor answers | Athena for transactional writes, Kinesis for simple delayed worker queue, Redshift for raw object storage. |
| Memory tricks | Kinesis streams, Glue prepares, Athena asks, Redshift warehouses, QuickSight shows. |
| Comparison table | Streaming: Kinesis. ETL: Glue/EMR. Query S3: Athena. Warehouse: Redshift. Dashboard: QuickSight. |
| Architecture diagram | Sources -> Kinesis/Firehose -> S3 data lake -> Glue Catalog -> Athena/Redshift -> QuickSight. |
| Exam tips | "Serverless SQL on S3" is Athena; "managed Spark/Hadoop" is EMR. |

## AWS DataSync, Storage Gateway, Transfer Family, and Snow Family

| Topic | Exam Notes |
|---|---|
| What it is | Data transfer and hybrid storage services. |
| When AWS wants you to use it | DataSync for online transfers/sync, Storage Gateway for hybrid storage access, Transfer Family for SFTP/FTPS/FTP, Snow Family for offline large data moves. |
| When NOT to use it | App messaging, database replication only, CDN delivery, or private network routing. |
| Common exam scenarios | Migrate NFS/SMB to S3/EFS/FSx with DataSync, expose SFTP backed by S3, use Snowball when bandwidth is too slow. |
| Pricing considerations | DataSync per-GB transfer, Storage Gateway storage/requests, Transfer endpoint/protocol costs, Snow device/job/shipping costs. |
| Security considerations | Encryption in transit and at rest, IAM roles, endpoint access, private network options, chain of custody for Snow. |
| Performance considerations | DataSync accelerates and verifies transfers, Snow bypasses network limits, Storage Gateway caches local access. |
| Common distractor answers | Direct Connect for one-time petabyte transfer, Snowball for small frequent syncs, Transfer Family for general file system mounting. |
| Memory tricks | DataSync syncs, Gateway bridges, Transfer speaks SFTP, Snow ships disks. |
| Comparison table | Online sync: DataSync. Hybrid access: Storage Gateway. Managed FTP: Transfer Family. Offline bulk: Snow. |
| Architecture diagram | On-premises storage -> DataSync agent -> S3/EFS/FSx; or on-premises users -> Transfer Family -> S3. |
| Exam tips | Bandwidth math often reveals Snowball as the only practical answer. |

## Cost Tools and Pricing Models

| Topic | Exam Notes |
|---|---|
| What it is | Services and pricing options for monitoring and reducing AWS spend. |
| When AWS wants you to use it | Cost Explorer for analysis, Budgets for alerts, CUR for detailed reports, Trusted Advisor for recommendations, Savings Plans/RIs/Spot for compute discounts. |
| When NOT to use it | Security detection, application monitoring only, or replacing right architecture choices. |
| Common exam scenarios | Compute Savings Plans for flexible steady usage, Reserved Instances for specific steady EC2/RDS, Spot for fault-tolerant batch, lifecycle policies for storage. |
| Pricing considerations | Cheapest answer must still meet requirements. Watch data transfer, NAT Gateway, idle resources, overprovisioned databases, and storage class retrieval fees. |
| Security considerations | Use cost allocation tags without leaking sensitive data, restrict billing console access. |
| Performance considerations | Cost optimization must not violate performance or availability requirements. |
| Common distractor answers | Spot for non-interruptible workloads, Glacier for frequently accessed data, one NAT Gateway for production HA without accepting risk. |
| Memory tricks | Pay less by matching commitment, interruption tolerance, and access pattern. |
| Comparison table | Savings Plans are flexible compute commitments; RIs are reservation commitments; Spot uses spare capacity. |
| Architecture diagram | Usage -> CUR/Cost Explorer/Budgets -> optimization actions -> rightsizing/lifecycle/commitments. |
| Exam tips | SAA-C03 often asks for "most cost-effective" while hiding a hard availability or performance requirement. Do not ignore it. |

## Mini Comparison Table

| Requirement | Best First Thought | Watch Out For |
|---|---|---|
| Static website or object archive | S3 | Need CloudFront/OAC for secure global delivery |
| Shared Linux file system | EFS | Windows SMB points to FSx for Windows |
| EC2 boot or database disk | EBS | AZ-scoped and not broadly shared |
| SQL relational database | RDS or Aurora | Multi-AZ is not read scaling |
| Key-value serverless database | DynamoDB | Design access patterns first |
| Fanout notifications | SNS | Use SQS subscribers for durable processing |
| Worker buffering | SQS | FIFO only when ordering/deduplication is required |
| Event routing from SaaS/AWS apps | EventBridge | Not a queue replacement |
| Cache web content globally | CloudFront | Global Accelerator does not cache |
| Static IP global acceleration | Global Accelerator | CloudFront is better for cacheable HTTP content |
| Private subnet outbound IPv4 | NAT Gateway | Use endpoints for S3/DynamoDB to cut cost |
| Private S3/DynamoDB access | Gateway endpoint | Interface endpoints cost hourly |
| Many VPCs and hybrid routing | Transit Gateway | VPC peering is simpler for two VPCs |
| Customer/app login | Cognito | IAM users are not for app customers |
| API audit | CloudTrail | CloudWatch is metrics/logs/alarms |
| Configuration compliance | AWS Config | GuardDuty is threat detection |

## Final Exam Tips

1. Choose the service that satisfies every requirement, then optimize cost.
2. Multi-AZ usually means availability; read replica usually means read scaling.
3. Prefer managed services unless the question explicitly requires OS or engine-level control.
4. Prefer IAM roles and temporary credentials over long-term access keys.
5. Use private subnets for application and database tiers; expose only load balancers or edge services.
6. If a service-specific word appears, trust it: Kubernetes means EKS, SMB means FSx for Windows, NFS means EFS, fanout means SNS, queue means SQS.
7. Read "most cost-effective" carefully. The cheapest option that fails HA, latency, or compliance is not the correct answer.

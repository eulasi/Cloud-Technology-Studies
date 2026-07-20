# AWS SAA-C03 Architecture Decision Trees

Use this file when practice questions feel like several AWS services could work. The goal is to identify the strongest requirement, eliminate distractors, and choose the simplest managed architecture that satisfies security, resilience, performance, and cost.

## How to Use These Trees

1. Find the hard requirement first: availability, latency, ordering, compliance, private connectivity, cost, or operational simplicity.
2. Choose the managed service that directly matches that requirement.
3. Reject answers that are technically possible but more complex than needed.
4. Treat "most cost-effective" as "cheapest option that still meets every requirement."

## Master Decision Flow

```mermaid
flowchart TD
    Start[Read the scenario] --> Need{What is the main need?}
    Need --> Storage[Storage]
    Need --> Database[Database]
    Need --> Compute[Compute]
    Need --> Integration[Integration]
    Need --> Network[Networking]
    Need --> Security[Security]
    Need --> DR[Resilience and DR]
    Need --> Analytics[Analytics]
    Need --> Cost[Cost optimization]

    Storage --> S3[S3, EBS, EFS, FSx, Storage Gateway]
    Database --> DB[RDS, Aurora, DynamoDB, ElastiCache, Redshift]
    Compute --> CPU[EC2, Auto Scaling, ECS, EKS, Fargate, Lambda]
    Integration --> INT[SQS, SNS, EventBridge, Step Functions, Kinesis]
    Network --> NET[VPC, NAT, IGW, endpoints, peering, TGW, DX, VPN]
    Security --> SEC[IAM, KMS, WAF, Shield, GuardDuty, Inspector, Macie]
    DR --> RPO[RTO/RPO, Multi-AZ, replicas, backups, Route 53]
    Analytics --> ANA[Athena, Glue, EMR, Kinesis, Redshift, QuickSight]
    Cost --> MONEY[Spot, Savings Plans, lifecycle, right sizing, endpoints]
```

## Storage Decision Tree

```mermaid
flowchart TD
    A[Need to store data] --> B{Access type?}
    B -->|Object, backup, archive, static content, data lake| S3[S3]
    B -->|Block disk attached to EC2| EBS[EBS]
    B -->|Shared file system| C{Protocol/workload?}
    C -->|Linux NFS, many instances, elastic| EFS[EFS]
    C -->|Windows SMB, NTFS, Active Directory| FSXW[FSx for Windows]
    C -->|HPC, ML, media, Lustre| FSXL[FSx for Lustre]
    B -->|Hybrid on-premises access to cloud storage| SG[Storage Gateway]
    B -->|Online migration or sync| DS[DataSync]
    B -->|Offline huge migration| Snow[Snow Family]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Static website, object archive, data lake, 11 9s durability | S3 | Do not choose EBS/EFS for object storage. |
| EC2 boot volume or low-latency disk | EBS | EBS is AZ-scoped and not a cross-AZ shared file system. |
| Multiple Linux EC2 instances need shared files | EFS | Do not choose EBS unless the workload is one instance or limited Multi-Attach use case. |
| Windows file share, SMB, NTFS, Active Directory | FSx for Windows | EFS is NFS/Linux-oriented. |
| HPC, ML training, media processing, Lustre | FSx for Lustre | EFS is usually not the highest-performance HPC answer. |
| On-premises apps need local cached access to cloud-backed storage | Storage Gateway | DataSync migrates/syncs; it does not provide the same gateway access pattern. |
| Transfer many TB/PB and network would take too long | Snowball or Snowmobile | Direct Connect still may not be fast enough for one-time massive migration. |

**Scenario checkpoint:** A web app serves images globally and needs low latency. Choose `S3 + CloudFront`, not EFS.

## S3 Storage Class Decision Tree

```mermaid
flowchart TD
    A[S3 object storage] --> B{Access pattern known?}
    B -->|Frequent access| Standard[S3 Standard]
    B -->|Unknown or changing| IT[S3 Intelligent-Tiering]
    B -->|Infrequent but quick access| IA{Resilience requirement?}
    IA -->|Multi-AZ| StandardIA[S3 Standard-IA]
    IA -->|Re-creatable data, lower cost| OneZone[S3 One Zone-IA]
    B -->|Archive| Archive{Retrieval speed?}
    Archive -->|Milliseconds| GIR[Glacier Instant Retrieval]
    Archive -->|Minutes to hours| GFR[Glacier Flexible Retrieval]
    Archive -->|Hours, lowest cost| GDA[Glacier Deep Archive]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Unknown access pattern | Intelligent-Tiering | Do not lifecycle blindly if access is unpredictable. |
| Rarely accessed but must be available immediately | Standard-IA or Glacier Instant Retrieval | Deep Archive is too slow. |
| Lowest cost long-term compliance archive | Glacier Deep Archive | Not for urgent restores. |
| Re-creatable infrequent data | One Zone-IA | Not for critical data needing AZ resilience. |
| Automatically move objects over time | Lifecycle policy | Manual movement is not the exam-friendly answer. |

**Scenario checkpoint:** Logs are accessed for 30 days, then rarely for 7 years. Choose lifecycle transitions to archival classes.

## Database Decision Tree

```mermaid
flowchart TD
    A[Need a database] --> B{Data model?}
    B -->|Relational SQL, joins, transactions| SQL{Engine/performance need?}
    SQL -->|Standard MySQL/PostgreSQL/MariaDB/Oracle/SQL Server| RDS[RDS]
    SQL -->|High-performance MySQL/PostgreSQL, fast failover, global DB| Aurora[Aurora]
    SQL -->|Data warehouse analytics| Redshift[Redshift]
    B -->|Key-value/document, massive scale, serverless| DDB[DynamoDB]
    B -->|In-memory cache| Cache{Source?}
    Cache -->|DynamoDB read cache| DAX[DAX]
    Cache -->|General app/database cache| ElastiCache[ElastiCache]
    B -->|Graph relationships| Neptune[Neptune]
    B -->|Ledger, immutable journal| QLDB[QLDB]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| SQL joins, transactions, standard engines | RDS | DynamoDB is not a relational join engine. |
| MySQL/PostgreSQL plus high availability, high performance, global reads | Aurora | Standard RDS may be less suitable for global relational DR. |
| Key-value at any scale, serverless, single-digit ms | DynamoDB | Aurora is not the answer just because it is powerful. |
| Read-heavy relational workload | Read replicas or Aurora replicas | Multi-AZ standby is not for read scaling in classic RDS. |
| Relational HA and automatic failover | Multi-AZ | Read replicas are asynchronous and usually manual promotion. |
| Many Lambda functions connecting to RDS | RDS Proxy | Do not let Lambda overwhelm DB connections. |
| Microsecond reads from DynamoDB | DAX | ElastiCache is general-purpose; DAX is DynamoDB-specific. |
| BI warehouse and complex analytics SQL | Redshift | RDS is OLTP, not the usual warehouse answer. |

**Scenario checkpoint:** A shopping cart needs key-value scale and no server management. Choose `DynamoDB`, not Aurora.

## Compute Decision Tree

```mermaid
flowchart TD
    A[Need compute] --> B{Workload shape?}
    B -->|Need full OS/server control| EC2[EC2]
    B -->|Short event-driven code| Lambda[Lambda]
    B -->|Containerized app| C{Kubernetes required?}
    C -->|Yes| EKS[EKS]
    C -->|No| ECS[ECS]
    ECS --> D{Manage hosts?}
    EKS --> D
    D -->|No| Fargate[Fargate]
    D -->|Yes, custom host, GPU, agents| EC2Launch[EC2 launch type]
    B -->|Batch jobs| Batch[AWS Batch]
    B -->|Managed app deployment platform| Beanstalk[Elastic Beanstalk]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Event-driven, intermittent, short-running | Lambda | Lambda has a 15-minute maximum runtime. |
| Long-running process, custom OS, special agents | EC2 | Lambda/Fargate remove low-level control. |
| Docker containers and AWS-native orchestration | ECS | EKS is not required unless Kubernetes is mentioned. |
| Kubernetes ecosystem or existing Kubernetes workloads | EKS | ECS is simpler but not Kubernetes. |
| Containers without managing servers | Fargate | Fargate is compute mode, not an orchestrator by itself. |
| Fault-tolerant batch processing | AWS Batch with Spot where suitable | Do not use Spot for non-interruptible workloads. |
| Scale EC2 based on demand | EC2 Auto Scaling | Manual scaling is usually a distractor. |

**Scenario checkpoint:** Existing Kubernetes manifests must run on AWS with managed control plane. Choose `EKS`.

## Messaging and Integration Decision Tree

```mermaid
flowchart TD
    A[Need integration] --> B{Pattern?}
    B -->|Buffer work between producers and consumers| SQS[SQS]
    B -->|Fanout notification to many subscribers| SNS[SNS]
    B -->|Event bus, SaaS, schedules, rule routing| EB[EventBridge]
    B -->|Workflow orchestration with retries/branches/state| SFN[Step Functions]
    B -->|Real-time ordered stream and replay| KDS[Kinesis Data Streams]
    B -->|Deliver streaming data to S3/Redshift/OpenSearch| Firehose[Kinesis Firehose]
    B -->|Managed ActiveMQ/RabbitMQ compatibility| MQ[Amazon MQ]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Decouple app tiers, buffer spikes, workers poll | SQS | SNS does not store work for polling consumers by itself. |
| Same message to many systems | SNS fanout | SQS alone is not fanout. |
| Ordered processing and deduplication | SQS FIFO | Standard queues provide best-effort ordering. |
| SaaS integration, event bus, scheduled event, rule matching | EventBridge | SQS is not an event bus. |
| Coordinate multi-step process with retries and branches | Step Functions | Lambda alone is not ideal for complex workflow state. |
| Real-time stream with replay and multiple consumers | Kinesis Data Streams | Firehose is simpler delivery, not custom stream processing. |
| Load stream into S3 with minimal management | Kinesis Firehose | Data Streams requires consumer logic. |

**Scenario checkpoint:** Orders must be accepted even when the processing service is down. Choose `SQS`.

## Networking Decision Tree

```mermaid
flowchart TD
    A[Need network connectivity] --> B{Destination?}
    B -->|Internet from public subnet| IGW[Internet Gateway]
    B -->|Outbound IPv4 from private subnet| NAT[NAT Gateway]
    B -->|Outbound IPv6 from private subnet| EOIGW[Egress-only Internet Gateway]
    B -->|Private access to S3 or DynamoDB| GWEP[Gateway Endpoint]
    B -->|Private access to other AWS APIs or endpoint services| IFEP[Interface Endpoint]
    B -->|Two VPCs| Peer[VPC Peering]
    B -->|Many VPCs or hybrid hub| TGW[Transit Gateway]
    B -->|On-premises quick encrypted connection| VPN[Site-to-Site VPN]
    B -->|On-premises dedicated consistent bandwidth| DX[Direct Connect]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Public subnet instances need internet | Internet Gateway | A route to IGW plus public IP path is required. |
| Private subnet instances need software updates | NAT Gateway | NAT must be in a public subnet. |
| Private subnet access to S3/DynamoDB | Gateway endpoint | Avoid NAT cost if gateway endpoint satisfies requirements. |
| Private subnet access to CloudWatch, SSM, Secrets Manager, etc. | Interface endpoint | Gateway endpoints only support S3 and DynamoDB. |
| Connect two VPCs simply | VPC Peering | Peering has no transitive routing. |
| Connect many VPCs and on-prem networks | Transit Gateway | Peering mesh becomes operationally messy. |
| Fast setup hybrid connection | Site-to-Site VPN | Performance depends on internet path. |
| Predictable high bandwidth hybrid connection | Direct Connect | Direct Connect is not instant and is not encrypted by default. |

**Scenario checkpoint:** Private EC2 needs to download OS updates. Choose `NAT Gateway`, not Internet Gateway directly.

## Load Balancing and Edge Decision Tree

```mermaid
flowchart TD
    A[Need traffic distribution or acceleration] --> B{Traffic type?}
    B -->|HTTP/HTTPS app routing| ALB[Application Load Balancer]
    B -->|TCP/UDP/TLS, static IP, extreme performance| NLB[Network Load Balancer]
    B -->|Third-party firewall appliances| GWLB[Gateway Load Balancer]
    B -->|Cache HTTP content globally| CF[CloudFront]
    B -->|Global static anycast IPs, TCP/UDP acceleration| GA[Global Accelerator]
    B -->|DNS routing policies| R53[Route 53]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Path-based or host-based routing | ALB | NLB does not do Layer 7 routing. |
| UDP, TCP, static IP, preserve source IP | NLB | ALB is for HTTP/HTTPS. |
| Insert scalable network appliances | Gateway Load Balancer | ALB/NLB are not transparent appliance insertion services. |
| Static content, edge cache, signed URLs | CloudFront | Global Accelerator does not cache. |
| Non-cacheable TCP/UDP global performance, static anycast IPs | Global Accelerator | CloudFront is HTTP cache-focused. |
| Weighted, latency, geolocation, failover DNS | Route 53 | DNS routing is not the same as a load balancer. |

**Scenario checkpoint:** A game uses UDP and needs global acceleration. Choose `Global Accelerator`, not CloudFront.

## Security Decision Tree

```mermaid
flowchart TD
    A[Need security control] --> B{Security need?}
    B -->|AWS permissions| IAM[IAM roles and policies]
    B -->|Organization-wide guardrails| SCP[SCPs in AWS Organizations]
    B -->|Application user login| Cognito[Cognito]
    B -->|Encryption keys| KMS[KMS]
    B -->|Secrets and rotation| Secrets[Secrets Manager]
    B -->|Web exploit filtering| WAF[AWS WAF]
    B -->|DDoS protection| Shield[AWS Shield]
    B -->|Threat detection| GD[GuardDuty]
    B -->|Vulnerability scanning| Inspector[Inspector]
    B -->|Sensitive S3 data discovery| Macie[Macie]
    B -->|Central findings| Hub[Security Hub]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| EC2/Lambda needs AWS API access | IAM role | Do not hard-code access keys. |
| Prevent all accounts in OU from using a service/region | SCP | SCPs do not grant permissions. |
| Customer app sign-up/sign-in | Cognito | IAM users are not for app customers. |
| Encrypt data at rest with customer control | KMS customer managed key | Secrets Manager stores secrets, not encryption keys. |
| Rotate database credentials automatically | Secrets Manager | KMS does not rotate DB passwords. |
| SQL injection, XSS, HTTP rate limits | AWS WAF | Security groups cannot inspect HTTP payloads. |
| DDoS protection and response | Shield Advanced | WAF is Layer 7 filtering, not full DDoS response by itself. |
| Suspicious API calls, crypto mining, unusual network behavior | GuardDuty | Inspector scans vulnerabilities. |
| CVEs in EC2, ECR, Lambda | Inspector | Macie is for S3 sensitive data. |
| PII or sensitive data in S3 | Macie | GuardDuty is threat detection. |

**Scenario checkpoint:** A company must stop every dev account from launching resources outside approved regions. Choose `SCP`.

## Monitoring, Audit, and Operations Decision Tree

```mermaid
flowchart TD
    A[Need visibility] --> B{Question asks what?}
    B -->|Metrics, logs, alarms, dashboards| CW[CloudWatch]
    B -->|Who called which AWS API| CT[CloudTrail]
    B -->|Resource configuration history/compliance| Config[AWS Config]
    B -->|Distributed request tracing| XRay[X-Ray]
    B -->|Cost trends and analysis| CE[Cost Explorer]
    B -->|Budget alerts| Budgets[AWS Budgets]
    B -->|Detailed billing export| CUR[Cost and Usage Report]
    B -->|Operational best-practice checks| TA[Trusted Advisor]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Alarm when CPU exceeds threshold | CloudWatch Alarm | CloudTrail is not metrics monitoring. |
| Find who deleted an S3 bucket or changed a SG | CloudTrail | CloudWatch logs may not answer API identity by default. |
| Detect noncompliant public S3 bucket configuration | AWS Config | GuardDuty detects threats, not broad config compliance. |
| Trace latency through microservices | X-Ray | CloudTrail cannot trace app request paths. |
| Analyze monthly spend trends | Cost Explorer | Budgets alerts; Cost Explorer analyzes. |
| Alert when spend exceeds threshold | Budgets | CUR is detailed raw billing data. |
| Most detailed cost and usage records | CUR | Cost Explorer is less granular. |

**Scenario checkpoint:** The question asks "who changed this route table?" Choose `CloudTrail`.

## Resilience and Disaster Recovery Decision Tree

```mermaid
flowchart TD
    A[Need resilience or DR] --> B{Failure scope?}
    B -->|Single instance failure| ASG[Auto Scaling group]
    B -->|Single AZ failure| MultiAZ[Multi-AZ architecture]
    B -->|Database HA| RDSMAZ[RDS Multi-AZ or Aurora replicas]
    B -->|Read scaling| RR[Read replicas]
    B -->|Regional disaster| C{RTO/RPO requirement?}
    C -->|Hours acceptable, lowest cost| Backup[Backup and restore]
    C -->|Moderate RTO, low cost| Pilot[Pilot light]
    C -->|Minutes, scaled-down running| Warm[Warm standby]
    C -->|Near zero, highest cost| Active[Multi-site active-active]
    B -->|Global DNS failover| R53[Route 53 failover]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Replace unhealthy EC2 instances | Auto Scaling group | Load balancer alone does not replace instances. |
| Survive AZ failure | Multi-AZ design | Single-AZ lowest cost may fail requirement. |
| RDS automatic failover | Multi-AZ | Read replica usually requires promotion. |
| Scale database reads | Read replica | Multi-AZ standby is not read target in classic RDS. |
| Lowest-cost DR, high RTO/RPO tolerated | Backup and restore | Not for fast recovery. |
| Minimal DR core always running | Pilot light | Warm standby has a scaled-down full environment running. |
| Fast recovery with smaller full environment | Warm standby | More cost than pilot light, less than active-active. |
| Near-zero RTO/RPO, global traffic | Active-active | Highest cost and complexity. |

**Scenario checkpoint:** Requirement says "must recover in minutes, but cost matters." Choose `warm standby`, not active-active.

## Analytics and Data Processing Decision Tree

```mermaid
flowchart TD
    A[Need analytics or processing] --> B{Workload?}
    B -->|SQL query data in S3, serverless| Athena[Athena]
    B -->|ETL, crawlers, data catalog| Glue[AWS Glue]
    B -->|Spark/Hadoop big data processing| EMR[EMR]
    B -->|Data warehouse BI analytics| Redshift[Redshift]
    B -->|Real-time stream ingestion| Kinesis[Kinesis]
    B -->|Dashboard visualization| QS[QuickSight]
    B -->|Search/log analytics| OS[OpenSearch]
    B -->|Govern data lake permissions| Lake[Lake Formation]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Serverless SQL over S3 | Athena | Redshift is a warehouse, not the simplest S3 query answer. |
| Discover schema and transform data | Glue | Athena queries; Glue catalogs/transforms. |
| Managed Spark/Hadoop | EMR | Glue can do ETL, but EMR is the big framework clue. |
| BI data warehouse | Redshift | RDS is OLTP. |
| Streaming records from apps/devices | Kinesis | SQS is a queue, not analytics streaming. |
| Deliver stream to S3 with minimal code | Kinesis Firehose | Data Streams needs consumers. |
| Dashboards for business users | QuickSight | QuickSight visualizes; it does not ingest raw streams. |

**Scenario checkpoint:** Analysts need ad-hoc SQL on files in S3 without servers. Choose `Athena`.

## Cost Optimization Decision Tree

```mermaid
flowchart TD
    A[Need lower cost] --> B{Cost area?}
    B -->|Predictable compute usage| SP[Savings Plans or Reserved Instances]
    B -->|Fault-tolerant interruptible compute| Spot[Spot Instances]
    B -->|Unknown variable demand| Serverless[Serverless or Auto Scaling]
    B -->|Infrequent object access| Lifecycle[S3 lifecycle or Intelligent-Tiering]
    B -->|Private S3/DynamoDB through NAT| Endpoint[Gateway endpoint]
    B -->|Idle or oversized resources| RightSize[Right-size and delete unused]
    B -->|Data transfer out to users| CF[CloudFront caching]
    B -->|Dev private subnet outbound| NATChoice[Single NAT if HA not required]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Steady predictable compute | Savings Plans or Reserved Instances | On-Demand is flexible but more expensive long term. |
| Fault-tolerant batch/HPC | Spot Instances | Never choose Spot for workloads that cannot be interrupted. |
| Spiky or intermittent app | Lambda, Fargate, Aurora Serverless, Auto Scaling | Provisioned always-on capacity may waste money. |
| Objects age into archive pattern | S3 lifecycle | Manual transitions are less operationally efficient. |
| Unknown S3 access | Intelligent-Tiering | Deep Archive can create restore delays. |
| Private subnet accesses S3 through NAT | Gateway endpoint | NAT Gateway data processing can be an avoidable cost. |
| Global static content from S3 | CloudFront | Repeated direct S3 egress may cost more and perform worse. |
| Dev environment, HA not critical | Single NAT Gateway may be acceptable | Production usually needs per-AZ NAT for resilience. |

**Scenario checkpoint:** Batch jobs can restart if interrupted and must be cheapest. Choose `Spot`.

## Migration and Hybrid Decision Tree

```mermaid
flowchart TD
    A[Need migration or hybrid] --> B{Requirement?}
    B -->|Online file/object transfer| DataSync[DataSync]
    B -->|Managed SFTP/FTPS/FTP endpoint| Transfer[Transfer Family]
    B -->|Local cache with cloud-backed storage| Gateway[Storage Gateway]
    B -->|Huge offline transfer| Snow[Snow Family]
    B -->|Database migration with minimal downtime| DMS[AWS DMS]
    B -->|Dedicated network to AWS| DX[Direct Connect]
    B -->|Encrypted network quickly| VPN[Site-to-Site VPN]
```

| If the question says | Usually choose | Avoid this trap |
|---|---|---|
| Migrate NFS/SMB data to S3/EFS/FSx over network | DataSync | Transfer Family is protocol access, not bulk sync. |
| Keep SFTP interface but store in S3/EFS | Transfer Family | Do not manage EC2 SFTP servers if managed service fits. |
| On-prem app needs local low-latency cached files backed by AWS | Storage Gateway | DataSync does not provide ongoing local cache semantics. |
| Network upload would take weeks/months | Snowball or Snowmobile | Bigger internet connection may not meet the timeline. |
| Migrate databases continuously | DMS | DataSync is not the database migration service. |
| Hybrid dedicated throughput | Direct Connect | VPN is quicker and encrypted, but less predictable. |

**Scenario checkpoint:** A company must keep SFTP clients unchanged while storing uploaded files in S3. Choose `Transfer Family`.

## Common Architecture Patterns

### Highly Available Three-Tier Web App

```mermaid
flowchart LR
    Users[Users] --> R53[Route 53]
    R53 --> CF[CloudFront]
    CF --> WAF[AWS WAF]
    WAF --> ALB[ALB in public subnets]
    ALB --> ASG[EC2 Auto Scaling in private subnets]
    ASG --> RDS[(RDS Multi-AZ in private subnets)]
    ASG --> S3[(S3 for assets/backups)]
```

Choose this when the question wants traditional web architecture, HA across AZs, private app/database tiers, and managed relational storage.

### Serverless API

```mermaid
flowchart LR
    Client[Client] --> APIGW[API Gateway]
    APIGW --> Lambda[Lambda]
    Lambda --> DDB[(DynamoDB)]
    Lambda --> SQS[SQS]
    SQS --> Worker[Lambda worker]
```

Choose this when the workload is event-driven, spiky, low-ops, and can fit Lambda duration/runtime limits.

### Static Website with Secure S3 Origin

```mermaid
flowchart LR
    Users[Users] --> R53[Route 53]
    R53 --> CF[CloudFront]
    CF --> OAC[Origin Access Control]
    OAC --> S3[(Private S3 bucket)]
```

Choose this when the question asks for low-cost global static content delivery without public S3 bucket access.

### Event-Driven Fanout

```mermaid
flowchart LR
    App[Publisher] --> SNS[SNS Topic]
    SNS --> Q1[SQS Queue A]
    SNS --> Q2[SQS Queue B]
    SNS --> Lambda[Lambda subscriber]
    Q1 --> WorkerA[Worker A]
    Q2 --> WorkerB[Worker B]
```

Choose this when multiple independent consumers need the same event and each consumer needs durable processing.

### Multi-Region Disaster Recovery

```mermaid
flowchart LR
    Users[Users] --> R53[Route 53 Failover]
    R53 --> Primary[Primary Region]
    R53 --> Secondary[Secondary Region]
    Primary --> Backup[Replicated backups or data]
    Backup --> Secondary
```

Choose the DR pattern by RTO/RPO: backup and restore, pilot light, warm standby, or active-active.

## Fast Elimination Rules

| Requirement | Eliminate | Prefer |
|---|---|---|
| Must be managed with minimal operations | Self-managed EC2 solution | Managed service/serverless |
| Must be lowest cost and interruption is acceptable | On-Demand only | Spot |
| Must not be interrupted | Spot | On-Demand, RI, Savings Plans, managed HA |
| Must scale reads | Multi-AZ standby | Read replicas or cache |
| Must automatically fail over database | Read replica only | Multi-AZ or Aurora |
| Must preserve strict queue ordering | SQS Standard | SQS FIFO |
| Must broadcast to many consumers | SQS alone | SNS fanout, often SNS to SQS |
| Must route SaaS/custom events by rule | SNS/SQS only | EventBridge |
| Must privately reach S3/DynamoDB | NAT Gateway | Gateway endpoint |
| Must block SQL injection | SG/NACL | AWS WAF |
| Must identify API caller | CloudWatch | CloudTrail |
| Must check resource compliance | CloudTrail only | AWS Config |
| Must store app customer identities | IAM users | Cognito |

## Final Exam Drill

For each practice question, write down:

1. The main requirement.
2. The service clue.
3. The wrong-but-plausible distractor.
4. The reason the correct answer is simpler or better managed.

Example:

| Scenario | Main requirement | Correct answer | Distractor | Why |
|---|---|---|---|---|
| Private EC2 instances need S3 access without internet and lowest network cost | Private S3 access, cost | Gateway endpoint | NAT Gateway | Gateway endpoints for S3 avoid NAT processing charges. |
| App needs to process payments in order exactly once | Ordered queue processing | SQS FIFO | SQS Standard | Standard can duplicate and reorder messages. |
| Need to stop all accounts in an OU from disabling CloudTrail | Org-wide preventive control | SCP | IAM policy | SCP sets the maximum permissions for accounts. |
| Need global static content with private S3 origin | Cached HTTP delivery | CloudFront with OAC | Public S3 website | OAC keeps bucket private while CloudFront serves content. |
| Need to know who modified a security group | API audit | CloudTrail | CloudWatch | CloudTrail records AWS API activity. |


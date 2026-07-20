# AWS SAA-C03 Service Comparison Charts

Use this file for exam questions that ask you to choose between similar services. The strongest SAA-C03 pattern is: identify the hard requirement, eliminate distractors, then choose the simplest managed service that satisfies it.

## EBS vs EFS vs FSx vs S3

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| EBS | Block storage for EC2 | Low latency, boot volumes, provisioned performance | AZ-scoped, attached to EC2, not a general shared file system | Choosing EBS for multiple instances across AZs | Need disk for one EC2 instance: EBS |
| EFS | Managed Linux NFS file system | Multi-AZ shared access, elastic capacity, Linux-friendly | Higher latency than EBS, not Windows SMB-native | Choosing EFS for Windows file shares | Need shared Linux files: EFS |
| FSx for Windows | Managed Windows SMB file system | SMB, NTFS, Active Directory integration | Specialized and more configuration-specific | Choosing EFS for SMB/AD workloads | Windows file share: FSx for Windows |
| FSx for Lustre | High-performance file system | HPC, ML, media, S3 integration | Specialized for compute-heavy workloads | Choosing EFS for HPC throughput | HPC or Lustre clue: FSx for Lustre |
| S3 | Object storage | Massive durability, lifecycle, static hosting, data lakes | Not POSIX file system or block storage | Mounting S3 as boot disk or shared file system | Object, backup, archive, static content: S3 |

## Aurora vs RDS

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| RDS | Managed standard relational engines | Familiar engines, backups, patching, Multi-AZ, read replicas | Less cloud-native scaling than Aurora | Multi-AZ standby used for read scaling | Need standard engine compatibility or lower complexity: RDS |
| Aurora | AWS-optimized MySQL/PostgreSQL-compatible database | Shared storage, fast failover, many replicas, Global Database, Serverless | Not every RDS engine, can cost more | Choosing standard RDS for global low-RPO relational DR | Need high-performance MySQL/PostgreSQL or global relational DR: Aurora |

## DynamoDB vs Aurora vs RDS

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| DynamoDB | Serverless NoSQL key-value/document | Huge scale, low latency, no servers, Global Tables | Access-pattern design, limited joins | Choosing DynamoDB for complex SQL joins | Key-value at scale or serverless NoSQL: DynamoDB |
| Aurora | Cloud-native relational | SQL, transactions, high performance, global options | Engine compatibility limited to MySQL/PostgreSQL | Choosing Aurora when NoSQL scale is required | Relational plus high performance: Aurora |
| RDS | Managed relational | Broad engine support, simple managed DB | Scaling less advanced than Aurora | Read replica confused with Multi-AZ | Standard relational database: RDS |

## SNS vs SQS

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| SNS | Pub/sub push notifications | Fanout, many subscriber types, filtering | Not a worker queue by itself | Using SNS alone for durable worker buffering | Need to notify many subscribers: SNS |
| SQS | Queue for asynchronous processing | Buffering, retries, DLQ, worker decoupling | Polling model, not broadcast by itself | Using SQS for push fanout without SNS | Need to queue work for consumers: SQS |

## EventBridge vs SNS vs SQS

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| EventBridge | Event bus and rule-based router | SaaS/AWS/custom events, filtering, schedules, replay | Not mainly a high-throughput work queue | Choosing EventBridge just because async is mentioned | Event routing, SaaS, schedule, rules: EventBridge |
| SNS | Pub/sub broadcast | Simple fanout and push notifications | Less rich event routing than EventBridge | Choosing SNS for SaaS event bus integration | Fanout to many endpoints: SNS |
| SQS | Durable queue | Decoupled workers and traffic smoothing | Does not push to many subscriber protocols | Choosing SQS for broadcast notification | Buffer work: SQS |

## NAT Gateway vs Internet Gateway vs Egress-Only Internet Gateway

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Internet Gateway | Public internet access for VPC | Horizontally scaled, bidirectional public access | Requires public route and public IP path | Using IGW for private-only outbound EC2 | Public subnet internet: IGW |
| NAT Gateway | Outbound IPv4 from private subnets | Managed, no unsolicited inbound access | Hourly and per-GB cost, public subnet placement required | Placing NAT in private subnet | Private IPv4 outbound: NAT Gateway |
| Egress-Only IGW | Outbound IPv6 from private subnets | Allows outbound IPv6 without inbound initiation | IPv6 only | Choosing NAT Gateway for IPv6 egress | Private IPv6 outbound: egress-only IGW |

## Security Group vs NACL

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Security Group | Stateful resource firewall | Simple allow rules, SG references, return traffic automatic | No explicit deny | Trying to create deny rule in SG | Instance/resource firewall: SG |
| NACL | Stateless subnet firewall | Allow and deny rules, subnet-wide controls | Must handle inbound and outbound including ephemeral ports | Forgetting return traffic rules | Subnet explicit deny or broad guardrail: NACL |

## VPC Peering vs Transit Gateway

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| VPC Peering | Direct VPC-to-VPC private connection | Simple, no hourly charge, good for few VPCs | No transitive routing, route sprawl at scale, no overlapping CIDRs | Expecting A->B->C routing through peering | Two or few VPCs: peering |
| Transit Gateway | Hub-and-spoke network transit | Scales many VPCs/VPN/DX, centralized routing | Attachment and processing charges | Choosing TGW for one simple connection when cost matters | Many VPCs or hybrid hub: Transit Gateway |

## Gateway Endpoint vs Interface Endpoint

| Endpoint | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Gateway Endpoint | Private S3/DynamoDB route target | No hourly charge, simple route table integration | Only S3 and DynamoDB | Choosing gateway endpoint for CloudWatch or SSM | S3/DynamoDB private access: gateway endpoint |
| Interface Endpoint | PrivateLink ENI for AWS/private services | Supports many services, private IP, SGs, private DNS | Hourly and data processing charges | Assuming it is free like gateway endpoint | Most other AWS APIs privately: interface endpoint |

## CloudFront vs Global Accelerator vs Route 53

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| CloudFront | CDN and edge cache | Caches HTTP/S content, WAF at edge, signed URLs | Not for generic TCP/UDP acceleration | Choosing Global Accelerator for cacheable static content | Cache web content globally: CloudFront |
| Global Accelerator | Anycast static IP and network acceleration | Static IPs, TCP/UDP, fast regional failover | Does not cache | Choosing CloudFront for non-HTTP gaming traffic | Static IP global acceleration: Global Accelerator |
| Route 53 | DNS and routing policies | Failover, weighted, latency, geolocation DNS | DNS TTL limits failover speed | Using Route 53 when static anycast IPs are required | DNS routing decision: Route 53 |

## ECS vs EKS vs Fargate vs Lambda vs EC2

| Compute | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| EC2 | Virtual machines | Full control, custom agents, any workload | Highest ops responsibility | Choosing EC2 when managed/serverless is requested | Need OS/server control: EC2 |
| ECS | AWS-native container orchestration | Simple managed containers, integrates well with AWS | Less portable than Kubernetes | Choosing EKS without Kubernetes requirement | Containers on AWS without Kubernetes: ECS |
| EKS | Managed Kubernetes | Kubernetes ecosystem and portability | More operational complexity, cluster cost | Choosing EKS only because containers are mentioned | Kubernetes required: EKS |
| Fargate | Serverless container runtime | No host management, works with ECS/EKS | Less host customization, per-vCPU/memory cost | Using Fargate when GPU/custom host access required | Containers without managing servers: Fargate |
| Lambda | Serverless functions | Event-driven, scale to zero, pay per invocation | 15-minute max, cold starts, package/runtime limits | Choosing Lambda for long-running container services | Short event-driven code: Lambda |

## Multi-AZ vs Read Replica vs Global Database

| Pattern | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| RDS Multi-AZ | High availability standby | Automatic failover, synchronous replication | Standby is not read target in classic Multi-AZ | Choosing Multi-AZ for read scaling | Need HA: Multi-AZ |
| RDS Read Replica | Read scaling | Offload reads, can be cross-region | Asynchronous, manual promotion for DR | Choosing read replica for automatic HA only | Need read scale: read replica |
| Aurora Replicas | HA and read scaling | Fast replica lag, failover targets | Aurora-specific | Treating them like standard RDS replicas only | Aurora read scale and HA: Aurora replicas |
| Aurora Global Database | Cross-region reads and DR | Low-latency global reads, fast regional recovery | More cost and complexity | Using standard Multi-AZ for regional disaster | Need relational cross-region DR: Aurora Global Database |

## SQS Standard Queue vs FIFO Queue

| Queue Type | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Standard | Maximum-throughput queue | Nearly unlimited throughput, best-effort ordering | Possible duplicates and out-of-order delivery | Picking FIFO when order is irrelevant | Need scale and can handle duplicates: Standard |
| FIFO | Ordered queue | Exactly-once processing, ordered by message group | Lower throughput and stricter design | Expecting global ordering across all message groups | Need ordering/deduplication: FIFO |

## WAF vs Shield

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| AWS WAF | Layer 7 request filtering | Blocks SQL injection, XSS, bots, rate patterns | Does not replace DDoS service or SGs | Using SG/NACL for HTTP header inspection | Web exploit filtering: WAF |
| Shield Standard | Basic DDoS protection | Automatically included for AWS services | Less support/visibility than Advanced | Paying for Shield Advanced when Standard satisfies simple requirement | Baseline DDoS: Shield Standard |
| Shield Advanced | Enhanced DDoS protection | 24/7 DRT support, cost protection, advanced detection | Extra monthly cost | Choosing WAF alone for major DDoS protection | Business-critical DDoS protection: Shield Advanced |

## Inspector vs GuardDuty vs Macie vs Detective vs Security Hub

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Inspector | Vulnerability management | Scans EC2, ECR images, Lambda for vulnerabilities | Not threat behavior detection | Using Inspector to find S3 PII | Vulnerabilities/CVEs: Inspector |
| GuardDuty | Threat detection | Finds suspicious API, DNS, network, malware signals | Detects, does not patch | Using GuardDuty for vulnerability scanning | Suspicious activity: GuardDuty |
| Macie | Sensitive data discovery | Finds PII/sensitive data in S3 | S3-focused, not general vulnerability tool | Using Macie for EC2 malware | Sensitive S3 data: Macie |
| Detective | Security investigation | Analyzes relationships and root cause | Not primary alert aggregator | Choosing Detective to centralize all findings | Investigate findings: Detective |
| Security Hub | Security posture aggregation | Aggregates findings and standards | Does not generate every finding itself | Using Security Hub as a scanner only | Central security findings dashboard: Security Hub |

## CloudWatch vs CloudTrail vs AWS Config vs X-Ray

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| CloudWatch | Metrics, logs, alarms, dashboards | Operational visibility and scaling triggers | Not authoritative API audit by itself | Using CloudWatch to answer "who changed it?" | Metrics/logs/alarms: CloudWatch |
| CloudTrail | API activity audit | Who did what, when, from where | Not performance monitoring | Using CloudTrail for CPU alarm | API audit: CloudTrail |
| AWS Config | Resource configuration and compliance | Tracks config changes and evaluates rules | Not request tracing | Using Config for app latency | Resource compliance/history: Config |
| X-Ray | Distributed tracing | Request path, latency, service maps | Not general log storage | Using X-Ray for IAM audit | Trace microservices: X-Ray |

## KMS vs Secrets Manager vs Parameter Store vs ACM

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| KMS | Encryption key management | Integrated encryption, key policies, rotation | Does not store app secrets as a secret manager | Storing DB password in KMS directly | Need encryption keys: KMS |
| Secrets Manager | Secret storage and rotation | Automatic rotation, DB integrations | Costs more than basic parameter storage | Using Parameter Store when rotation is required | Need secret rotation: Secrets Manager |
| Parameter Store | Config and secure string storage | Hierarchical config, low cost standard tier | Rotation is not its main feature | Using it for advanced secret lifecycle by default | App config or simple secrets: Parameter Store |
| ACM | TLS certificate management | Public/private certs, integrates with ELB/CloudFront/API Gateway | Not data-at-rest encryption | Using ACM to encrypt EBS/S3 data | Need TLS certificate: ACM |

## IAM User vs IAM Role vs IAM Identity Center vs Cognito

| Identity Option | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| IAM User | Long-term AWS identity | Simple for limited legacy/admin use | Long-term credentials risk | Creating IAM users for applications or AWS services | Avoid unless specifically needed |
| IAM Role | Temporary assumed permissions | Best practice for services, federation, cross-account | Requires trust policy and assumption flow | Hard-coding access keys instead of role | AWS service or temporary access: role |
| IAM Identity Center | Workforce SSO | Central access to AWS accounts/apps | Not customer app identity | Using Cognito for employee AWS account access | Employee/workforce SSO: Identity Center |
| Cognito | Application user identity | Sign-up/sign-in, social IdP, mobile/web users | Not AWS workforce governance | Creating IAM users for app customers | Customer-facing app auth: Cognito |

## S3 Storage Classes

| Storage Class | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| S3 Standard | Frequently accessed data | Low latency, high availability | Higher storage cost | Using IA for hot data | Hot data: Standard |
| Intelligent-Tiering | Unknown/changing access | Automatic tiering | Monitoring fee, minimum object size considerations | Using it for tiny short-lived objects | Unknown access: Intelligent-Tiering |
| Standard-IA | Infrequent access, multi-AZ | Lower storage cost | Retrieval charges, minimum duration | Using it for frequent reads | Infrequent but quick access: Standard-IA |
| One Zone-IA | Infrequent, re-creatable data | Lower cost | Single AZ resilience | Using it for critical data needing AZ resilience | Re-creatable infrequent data: One Zone-IA |
| Glacier Instant Retrieval | Archive with milliseconds access | Archive cost with fast retrieval | Retrieval charges | Using Standard for rarely accessed archive | Archive but instant access: Glacier Instant |
| Glacier Flexible Retrieval | Archive with minutes-hours retrieval | Lower archive cost | Not instant | Choosing for urgent access | Minutes to hours retrieval: Flexible |
| Glacier Deep Archive | Lowest-cost long-term archive | Cheapest long retention | Hours retrieval | Choosing for frequent retrieval | Rare long-term compliance archive: Deep Archive |

## EC2 Pricing: On-Demand vs Reserved Instances vs Savings Plans vs Spot

| Pricing Model | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| On-Demand | No commitment compute | Flexible, simple | Highest steady-state cost | Using it for predictable 24/7 workloads | Unknown or short-lived: On-Demand |
| Reserved Instances | Committed instance discount | Good for predictable EC2/RDS | Less flexible than Savings Plans | Choosing RI for broad Lambda/Fargate discount | Specific steady resources: RI |
| Savings Plans | Committed spend discount | Flexible across compute types depending on plan | Commitment required | Using for interruptible batch instead of Spot | Predictable compute spend: Savings Plans |
| Spot | Spare EC2 capacity | Deep discounts | Interruptions possible | Using Spot for non-interruptible databases | Fault-tolerant flexible work: Spot |

## ALB vs NLB vs Gateway Load Balancer

| Load Balancer | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| ALB | Layer 7 HTTP/HTTPS routing | Path/host routing, WAF, Lambda targets | Not for UDP or ultra-low-level TCP needs | Choosing NLB for path routing | HTTP app routing: ALB |
| NLB | Layer 4 TCP/UDP/TLS | Very high performance, static IP, source IP preservation | No path-based routing | Choosing ALB for UDP | TCP/UDP or static IP: NLB |
| GWLB | Appliance insertion | Transparent network appliance scaling | Specialized | Choosing ALB for firewall appliance fleet | Third-party inspection appliances: GWLB |

## RTO/RPO DR Strategies

| Strategy | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Backup and Restore | Restore from backups after disaster | Lowest cost | Highest RTO/RPO | Choosing for near-zero downtime | Cheapest DR with slow recovery |
| Pilot Light | Minimal core in DR region | Lower cost than standby, faster than restore | Requires scale-up during event | Confusing with warm standby | Core services always on, app scaled down/off |
| Warm Standby | Scaled-down full environment | Faster recovery | Ongoing cost | Choosing active-active when RTO allows warm standby | Functional smaller DR environment |
| Multi-Site Active/Active | Full production in multiple regions | Lowest RTO/RPO, global performance | Highest cost and complexity | Choosing for lowest cost | Near-zero recovery and global active traffic |

## Backup vs Snapshot vs Replication

| Pattern | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Backup | Recover data to a point in time | Good for accidental deletion and compliance | Recovery takes time | Treating backups as HA | Need restore point: backup |
| Snapshot | Point-in-time volume/database copy | Efficient incremental copies | Not live failover | Snapshot as zero-RTO solution | EBS/RDS point copy: snapshot |
| Replication | Maintain copy elsewhere | Better DR and availability options | Can replicate bad deletes without versioning | Replication as backup replacement | Need remote current copy: replication |

## Direct Connect vs Site-to-Site VPN vs Client VPN

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Direct Connect | Dedicated private network | Consistent bandwidth, lower latency, private path | Longer setup, port costs, not encrypted by default | Choosing DX for immediate connectivity | Dedicated predictable hybrid link: DX |
| Site-to-Site VPN | Encrypted tunnel between networks | Fast setup, lower cost, encrypted | Internet-dependent performance | Choosing VPN when dedicated bandwidth required | Quick encrypted network-to-network: VPN |
| Client VPN | Remote user VPN | Managed user access to VPC/on-prem | Not site network connectivity | Using Client VPN for data center link | Remote employees: Client VPN |

## DataSync vs Storage Gateway vs Transfer Family vs Snow Family

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| DataSync | Online data migration and sync | Fast transfer, verification, NFS/SMB/S3/EFS/FSx support | Requires network connectivity | Using Transfer Family for bulk migration sync | Online storage transfer: DataSync |
| Storage Gateway | Hybrid cloud storage access | Local cache with cloud-backed storage | Not mainly migration engine | Using DataSync when apps need ongoing local gateway | Hybrid storage bridge: Storage Gateway |
| Transfer Family | Managed SFTP/FTPS/FTP | No server management, S3/EFS backends | Protocol endpoint, not generic sync | Using it to mount a file system | Managed file transfer protocol: Transfer Family |
| Snow Family | Offline edge/data transfer | Petabyte-scale transfer without network bottleneck | Shipping and job logistics | Choosing DX for impossible bandwidth timeline | Huge offline migration: Snowball/Snowmobile |

## Kinesis Data Streams vs Firehose vs SQS

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Kinesis Data Streams | Real-time stream processing | Multiple consumers, replay window, custom processing | Shard/capacity planning unless on-demand | Choosing SQS for ordered replayable analytics stream | Custom real-time stream: Data Streams |
| Kinesis Firehose | Managed delivery stream | Loads to S3/Redshift/OpenSearch/Splunk, simple | Less custom consumer control | Choosing Data Streams when only delivery is needed | Stream delivery with minimal ops: Firehose |
| SQS | Message queue | Worker decoupling and retries | Not analytics stream replay platform | Using Kinesis for simple worker backlog | App work queue: SQS |

## Athena vs Glue vs EMR vs Redshift

| Service | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Athena | Serverless SQL on S3 | No infrastructure, pay per data scanned | Performance depends on data layout | Choosing Athena as OLTP database | Ad-hoc SQL over S3: Athena |
| Glue | ETL and Data Catalog | Serverless ETL, crawlers, catalog | Not BI dashboard or warehouse by itself | Using Glue to serve dashboards directly | ETL/catalog: Glue |
| EMR | Managed big data frameworks | Spark/Hadoop ecosystem, deep control | More operations than serverless | Choosing EMR for simple SQL query on S3 | Heavy Spark/Hadoop: EMR |
| Redshift | Data warehouse | Analytical SQL at scale, BI integration | Not OLTP | Choosing Redshift for transactional app DB | Data warehouse: Redshift |

## ElastiCache Redis vs Memcached vs DAX

| Cache | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| ElastiCache for Redis | Advanced in-memory cache/data structures | Persistence, replication, pub/sub, sorted sets | More feature complexity | Choosing Memcached when persistence/replication needed | Advanced cache: Redis |
| ElastiCache for Memcached | Simple distributed cache | Simple, horizontal scaling | No persistence, fewer advanced features | Choosing Redis for simplest disposable cache if Memcached fits | Simple cache: Memcached |
| DAX | DynamoDB-specific cache | Microsecond DynamoDB reads | Only for DynamoDB | Using DAX for RDS/Aurora | DynamoDB read cache: DAX |

## S3 Lifecycle vs Intelligent-Tiering vs Glacier

| Option | Purpose | Strengths | Weaknesses | Common Exam Traps | Quick Decision Rules |
|---|---|---|---|---|---|
| Lifecycle Rules | Automated transitions/expiration | Precise control by age/prefix/tag | Bad rules can create retrieval or transition cost surprises | Manually moving objects when lifecycle is requested | Known access aging pattern: lifecycle |
| Intelligent-Tiering | Automatic access tier movement | Good for unknown access | Monitoring fee | Using it for known archival compliance pattern | Unknown/changing access: Intelligent-Tiering |
| Glacier Classes | Archival storage | Low storage cost | Retrieval time/cost tradeoffs | Deep Archive for urgent restore | Long-term archive: Glacier class |

## Architecture Diagram: Common Exam Decision Flow

```mermaid
flowchart TD
    Q[Question requirement] --> Data{Primary need?}
    Data -->|Store objects| S3[S3]
    Data -->|Block disk| EBS[EBS]
    Data -->|Shared files| File{Protocol or workload?}
    File -->|Linux NFS| EFS[EFS]
    File -->|Windows SMB or HPC| FSx[FSx]
    Data -->|Relational SQL| SQL{High scale/global?}
    SQL -->|Standard engine| RDS[RDS]
    SQL -->|MySQL/PostgreSQL plus high performance| Aurora[Aurora]
    Data -->|Key-value NoSQL| DDB[DynamoDB]
    Q --> Integration{Integration need?}
    Integration -->|Queue work| SQS[SQS]
    Integration -->|Fanout| SNS[SNS]
    Integration -->|Rules/SaaS/schedule| EB[EventBridge]
    Q --> Network{Network need?}
    Network -->|Public internet| IGW[Internet Gateway]
    Network -->|Private outbound IPv4| NAT[NAT Gateway]
    Network -->|Private AWS API| EP[VPC Endpoint]
    Network -->|Many VPCs| TGW[Transit Gateway]
    Network -->|Two VPCs| Peer[VPC Peering]
```

## Quick Exam Tips

1. "Most cost-effective" never overrides required availability, security, or performance.
2. "Managed" and "serverless" are usually preferred when no low-level control is required.
3. "Multi-AZ" is an availability clue. "Read replica" is a read scaling clue.
4. "Fanout" means SNS. "Queue" means SQS. "Event bus/SaaS/schedule" means EventBridge.
5. "Private subnet needs internet updates" means NAT Gateway. "Private S3/DynamoDB" means gateway endpoint.
6. "Kubernetes" means EKS. "Containers without servers" means Fargate. "Short event code" means Lambda.
7. "SQL injection/XSS" means WAF. "DDoS" means Shield. "Threat behavior" means GuardDuty.
8. "Who made the API call?" means CloudTrail. "Alarm on metric?" means CloudWatch. "Resource compliance?" means AWS Config.

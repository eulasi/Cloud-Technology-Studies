# AWS SAA-C03 Weak Domain Patch Guide

This guide targets four areas that commonly cause near-pass scores to stall: IAM/Security, Networking, S3/Storage, and Cost. Use it after practice tests to patch missed questions by pattern, not by memorizing one-off answers.

## How to Use This Guide

For every missed question, write the miss into one of these categories:

| Miss Type | What It Means | Fix |
|---|---|---|
| Service confusion | You picked a service that solves a nearby problem. | Drill the comparison and decision cue. |
| Requirement miss | You ignored a hard word like "private," "least cost," "highly available," or "ordered." | Underline hard requirements before answering. |
| Distractor bite | You picked something technically possible but not the best AWS-managed answer. | Ask, "Is there a simpler managed service?" |
| Cost trap | You picked the cheapest option but it failed availability/security/performance. | Cost only wins after requirements are met. |
| Security boundary confusion | You mixed identity, network, encryption, or detective controls. | Identify the control plane before choosing. |

## IAM and Security Patch

### Must-Know Security Boundaries

| Boundary | Controls | Does NOT Control | Exam Cue |
|---|---|---|---|
| IAM policy | What an identity can do | Network traffic | User/role permissions |
| Resource policy | Who can access a resource | Organization-wide maximum permissions | S3 bucket, SQS queue, KMS key cross-account access |
| SCP | Maximum permissions for accounts/OUs | Grants permissions | Prevent all accounts from using a service/region |
| Security group | Resource-level network allow rules | Explicit deny or subnet-wide rules | Instance/ALB/RDS traffic |
| NACL | Subnet-level stateless allow/deny | Identity permissions | Explicit subnet deny, ephemeral ports |
| KMS key policy | Who can use/administer a key | Secret rotation | Cross-account encryption key usage |
| WAF | Layer 7 web request filtering | TCP/UDP port control | SQL injection, XSS, HTTP rate limit |
| Shield | DDoS protection | Application auth | DDoS mitigation/support |
| GuardDuty | Threat detection | Vulnerability patching | Suspicious behavior |
| Inspector | Vulnerability scanning | S3 PII discovery | CVEs in EC2/ECR/Lambda |
| Macie | Sensitive data discovery in S3 | Network threat detection | PII in S3 |
| Security Hub | Central findings/posture | Root-cause investigation by itself | Aggregate security findings |
| Detective | Investigation and relationships | Preventive controls | Analyze a GuardDuty finding |

### IAM Decision Cues

| If the question says | Choose | Why |
|---|---|---|
| EC2 or Lambda needs to access S3/DynamoDB | IAM role | Temporary credentials, no hard-coded keys. |
| External account needs access to a bucket | Bucket policy plus IAM where needed | Resource policy can name external principals. |
| Application customers need sign-up/sign-in | Cognito User Pool | App user identity, not AWS account identity. |
| Mobile/web users need temporary AWS credentials | Cognito Identity Pool | Exchanges app identity for AWS role credentials. |
| Employees need SSO into many AWS accounts | IAM Identity Center | Workforce federation and account assignments. |
| All accounts in an OU must be blocked from action | SCP | Preventive account guardrail. |
| Need automatic database password rotation | Secrets Manager | Built-in rotation integrations. |
| Need encryption key control | KMS customer managed key | Key policy, audit, rotation, admin separation. |

### Security Traps to Patch

| Trap | Correct Thinking |
|---|---|
| "Use IAM users for an app's customers." | Use Cognito for application users. |
| "Use an SCP to give access." | SCPs only limit; IAM/resource policies grant. |
| "Use a security group deny rule." | Security groups are allow-only; use NACL/WAF/SCP depending on layer. |
| "Use WAF to protect any TCP app." | WAF protects HTTP/S at supported resources. |
| "Use GuardDuty to scan software vulnerabilities." | Inspector scans vulnerabilities; GuardDuty detects suspicious behavior. |
| "Use Macie for all sensitive data everywhere." | Macie is focused on sensitive data in S3. |
| "Use KMS to store secrets." | KMS manages keys; Secrets Manager stores secrets. |
| "Use CloudWatch to find who changed a resource." | CloudTrail records API activity. |

### IAM/Security Mini Drills

| Scenario | Answer |
|---|---|
| A Lambda function needs to read one DynamoDB table. | Create an execution role with least-privilege DynamoDB permissions. |
| A company must prevent all dev accounts from disabling CloudTrail. | Attach an SCP to the dev OU. |
| An app needs users to sign in with Google and receive JWTs. | Cognito User Pool. |
| A mobile app needs temporary access to upload to S3. | Cognito Identity Pool with scoped IAM role. |
| A security team needs to find PII in S3 buckets. | Macie. |
| A team needs to detect EC2 instances with vulnerable packages. | Inspector. |
| A company is under frequent DDoS attacks and wants DRT support. | Shield Advanced. |
| A public ALB must block SQL injection. | AWS WAF on the ALB. |

## Networking Patch

### VPC Routing Mental Model

```mermaid
flowchart TD
    A[Subnet route table] --> B{Destination route?}
    B -->|Local VPC CIDR| Local[Local route]
    B -->|0.0.0.0/0 public subnet| IGW[Internet Gateway]
    B -->|0.0.0.0/0 private IPv4| NAT[NAT Gateway in public subnet]
    B -->|::/0 private IPv6| EIGW[Egress-only Internet Gateway]
    B -->|S3 or DynamoDB prefix list| GWEP[Gateway Endpoint]
    B -->|Private AWS API| IFEP[Interface Endpoint ENI]
    B -->|Other VPC CIDR| PeerTGW[VPC Peering or Transit Gateway]
```

### Public vs Private Subnet Checklist

| Requirement | Public Subnet | Private Subnet |
|---|---|---|
| Route to Internet Gateway | Yes | Usually no |
| Public IPv4 needed for internet inbound | Yes | No |
| Hosts internet-facing ALB | Yes | No |
| Hosts NAT Gateway | Yes | No |
| Hosts app servers | Sometimes, but less secure | Common best practice |
| Hosts databases | Avoid | Yes |
| Outbound internet for patching | Direct through IGW if public IP exists | NAT Gateway |

### Networking Decision Cues

| If the question says | Choose | Why |
|---|---|---|
| Private EC2 needs internet updates | NAT Gateway | Outbound IPv4 without inbound reachability. |
| Public-facing web entry point | Internet-facing ALB in public subnets | Load balances across private app targets. |
| Private EC2 needs S3 access, lowest cost | Gateway endpoint | Avoids NAT Gateway processing charges. |
| Private EC2 needs Systems Manager access | Interface endpoints | SSM uses interface endpoints, not gateway endpoint. |
| Two VPCs need private communication | VPC peering | Simple point-to-point connection. |
| Many VPCs need central routing | Transit Gateway | Scales hub-and-spoke networks. |
| On-premises needs quick encrypted AWS connection | Site-to-Site VPN | Fast to set up over internet. |
| On-premises needs predictable bandwidth | Direct Connect | Dedicated connection. |
| HTTP path-based routing | ALB | Layer 7 routing. |
| UDP or static IP load balancing | NLB | Layer 4 and static IP support. |
| Global HTTP cache | CloudFront | Edge caching. |
| Global static IP acceleration for TCP/UDP | Global Accelerator | Anycast IPs, no caching. |
| DNS failover/weighted/latency routing | Route 53 | DNS routing policies. |

### Route 53 Routing Policy Patch

| Routing Policy | Use When | Trap |
|---|---|---|
| Simple | One record, basic DNS | No health-aware advanced routing. |
| Weighted | Split traffic by percentage | Weight is not latency-based. |
| Latency-based | Send users to lowest-latency region | Does not mean cheapest region. |
| Failover | Active/passive DR with health checks | DNS TTL affects failover speed. |
| Geolocation | Route by user location | Based on geography, not latency. |
| Geoproximity | Route based on location and optional bias | More advanced location steering. |
| Multivalue answer | Return multiple healthy records | Not a full load balancer replacement. |

### Networking Traps to Patch

| Trap | Correct Thinking |
|---|---|
| "A private subnet can use an Internet Gateway directly." | Private subnet outbound IPv4 should route to NAT Gateway. |
| "NAT Gateway goes in the private subnet." | NAT Gateway goes in a public subnet. |
| "Gateway endpoint works for all AWS services." | Gateway endpoints are S3 and DynamoDB only. |
| "VPC peering supports transitive routing." | It does not. Use Transit Gateway for hub routing. |
| "Direct Connect is encrypted by default." | It is private, not automatically encrypted. Use VPN over DX or MACsec where required. |
| "CloudFront and Global Accelerator are interchangeable." | CloudFront caches HTTP; Global Accelerator improves network path for TCP/UDP. |
| "ALB can handle UDP." | Use NLB for UDP. |

### Networking Mini Drills

| Scenario | Answer |
|---|---|
| Private EC2 needs to call public package repositories. | NAT Gateway. |
| Private EC2 needs to access S3 without internet or NAT cost. | S3 gateway endpoint. |
| Private EC2 needs to call Secrets Manager privately. | Interface endpoint. |
| 200 VPCs need shared routing to on-premises. | Transit Gateway. |
| Two VPCs with non-overlapping CIDRs need private traffic. | VPC peering. |
| Global users need cached images from S3. | CloudFront with S3 origin. |
| Global TCP app needs static anycast IPs. | Global Accelerator. |

## S3 and Storage Patch

### Storage Selection Cues

| Requirement | Choose | Why |
|---|---|---|
| Object storage, static files, backups, logs, data lake | S3 | Durable object storage. |
| EC2 boot volume or database disk | EBS | Block storage attached to EC2. |
| Temporary scratch disk with very high local I/O | Instance store | Local ephemeral storage. |
| Shared Linux file system across AZs | EFS regional | Managed NFS across AZs. |
| Cheaper noncritical shared Linux file system | EFS One Zone | Lower cost, lower resilience. |
| Windows SMB/NTFS/AD file share | FSx for Windows | Windows-native managed file system. |
| HPC/ML/media high-throughput file system | FSx for Lustre | Performance-optimized file system. |
| On-premises local cache backed by AWS | Storage Gateway | Hybrid storage access. |
| Online NFS/SMB/S3/EFS/FSx transfer | DataSync | Managed transfer and sync. |
| Offline huge transfer | Snow Family | Avoids bandwidth bottleneck. |

### S3 Security Patch

| Requirement | Use |
|---|---|
| Block accidental public bucket exposure | S3 Block Public Access |
| Grant cross-account bucket access | Bucket policy |
| Temporary private object access | Presigned URL |
| Serve private S3 origin through CDN | CloudFront Origin Access Control |
| Encrypt objects with AWS-managed simplicity | SSE-S3 |
| Encrypt objects with key control/audit | SSE-KMS |
| Client encrypts before upload | Client-side encryption |
| Prevent object deletion/modification for retention | S3 Object Lock |
| Recover deleted/overwritten objects | Versioning |
| Audit object-level API activity | CloudTrail data events |
| Discover PII in buckets | Macie |

### S3 Storage Class Patch

| Access Pattern | Storage Class |
|---|---|
| Frequent access | S3 Standard |
| Unknown or changing access | S3 Intelligent-Tiering |
| Infrequent, quick access, multi-AZ | S3 Standard-IA |
| Infrequent, quick access, re-creatable data | S3 One Zone-IA |
| Archive, milliseconds retrieval | Glacier Instant Retrieval |
| Archive, minutes to hours retrieval | Glacier Flexible Retrieval |
| Archive, lowest cost, hours retrieval | Glacier Deep Archive |

### S3 and Storage Traps to Patch

| Trap | Correct Thinking |
|---|---|
| "Use S3 for a boot volume." | Use EBS. |
| "Use EBS for shared files across many instances." | Use EFS or FSx. |
| "Use EFS for Windows SMB." | Use FSx for Windows. |
| "Use S3 replication as backup by itself." | Use versioning/backups/Object Lock depending on requirement. |
| "Use Deep Archive for immediate access." | Use Standard-IA or Glacier Instant Retrieval. |
| "Make S3 public for CloudFront website." | Use CloudFront OAC and keep bucket private. |
| "Use DataSync for local cached hybrid storage." | Use Storage Gateway. |
| "Use Direct Connect for one-time huge data transfer when timeline is impossible." | Use Snow Family. |

### Storage Mini Drills

| Scenario | Answer |
|---|---|
| Static site assets need low-latency global delivery. | S3 plus CloudFront. |
| Linux EC2 fleet needs shared uploaded files. | EFS. |
| Windows application needs SMB and Active Directory. | FSx for Windows. |
| ML training job needs high-throughput file system linked to S3. | FSx for Lustre. |
| Objects must not be deleted for 7 years. | S3 Object Lock. |
| Data is rarely accessed but must restore immediately. | S3 Glacier Instant Retrieval or Standard-IA depending archive requirement. |
| On-premises app needs local file cache with cloud storage backend. | Storage Gateway. |
| 500 TB must move to AWS and network is too slow. | Snowball. |

## Cost Patch

### Cost Rule That Wins Exams

The correct answer is not always the cheapest answer. It is the least expensive answer that still satisfies the required availability, security, performance, durability, and operational constraints.

### Compute Cost Decisions

| Workload | Choose | Avoid |
|---|---|---|
| Unpredictable or short-lived | On-Demand, Auto Scaling, Lambda, Fargate | Long commitments too early |
| Predictable steady compute across EC2/Lambda/Fargate | Savings Plans | On-Demand forever |
| Predictable specific EC2/RDS usage | Reserved Instances | Spot for non-interruptible workloads |
| Fault-tolerant interruptible workloads | Spot Instances | Spot for critical stateful primary nodes |
| Spiky event-driven work | Lambda | Always-on EC2 when not needed |
| Containers with no host management | Fargate | Overprovisioned EC2 cluster |
| Batch/HPC that can restart | Spot with AWS Batch | On-Demand-only fleet |

### Storage Cost Decisions

| Requirement | Cost Move |
|---|---|
| Objects age from hot to cold | S3 lifecycle transitions |
| Unknown object access pattern | S3 Intelligent-Tiering |
| Re-creatable infrequent data | S3 One Zone-IA |
| Long-term archive | Glacier classes |
| Unused EBS volumes | Delete unattached volumes after snapshot if needed |
| Old EBS snapshots | Use lifecycle management |
| Shared file system with infrequent files | EFS lifecycle to IA |
| Static content from S3 to global users | CloudFront caching |

### Network Cost Decisions

| Requirement | Cost Move |
|---|---|
| Private subnets access S3/DynamoDB | Gateway endpoints instead of NAT |
| Private subnets access other AWS APIs | Interface endpoints may reduce NAT exposure, but evaluate hourly cost |
| Production private outbound HA | NAT Gateway per AZ despite higher cost |
| Dev/private outbound where HA is not critical | Single NAT Gateway can reduce cost |
| Global downloads from S3/ALB | CloudFront can reduce origin load and improve latency |
| Heavy hybrid data transfer | Direct Connect may reduce transfer cost and improve consistency |
| Cross-AZ traffic through NAT or load paths | Keep traffic same-AZ where practical |

### Database Cost Decisions

| Requirement | Cost Move |
|---|---|
| Predictable RDS usage | Reserved DB instances |
| Intermittent relational workload | Aurora Serverless |
| Read-heavy workload | Read replicas or cache instead of oversizing primary |
| Repeated common reads | ElastiCache or DAX |
| Key-value at massive scale | DynamoDB with correct capacity mode |
| Unpredictable DynamoDB traffic | On-demand capacity |
| Predictable DynamoDB traffic | Provisioned capacity with auto scaling |

### Cost Tool Patch

| Need | Tool |
|---|---|
| Analyze historical spend | Cost Explorer |
| Alert on actual or forecast spend | AWS Budgets |
| Most detailed billing records | Cost and Usage Report |
| Best-practice recommendations | Trusted Advisor |
| Rightsizing recommendations | Compute Optimizer |
| Allocate costs by team/app | Cost allocation tags |
| Multi-account billing | AWS Organizations consolidated billing |

### Cost Traps to Patch

| Trap | Correct Thinking |
|---|---|
| "Spot is cheapest, so always pick Spot." | Spot only fits interruptible workloads. |
| "One NAT Gateway is always best because cheaper." | Production HA often requires one NAT per AZ. |
| "Deep Archive is always best because lowest storage cost." | Retrieval time and fees matter. |
| "Reserved Instances are always better than Savings Plans." | Savings Plans can be more flexible for compute. |
| "Delete all backups to save cost." | Retention and recovery requirements still matter. |
| "Use On-Demand for a known 24/7 workload." | Commitments can reduce steady-state cost. |
| "Use interface endpoints for everything to save money." | Interface endpoints have hourly/data processing charges. |

### Cost Mini Drills

| Scenario | Answer |
|---|---|
| Batch jobs can be interrupted and restarted. | Spot Instances, often with AWS Batch. |
| EC2 usage is steady for one year but instance family may change. | Savings Plan. |
| RDS database runs 24/7 with predictable load. | Reserved DB instance. |
| S3 access pattern is unknown. | Intelligent-Tiering. |
| Private EC2 sends lots of S3 traffic through NAT. | Gateway endpoint. |
| Development VPC needs private outbound but HA is not critical. | Single NAT Gateway may be acceptable. |
| Production VPC needs private outbound and AZ resilience. | NAT Gateway per AZ. |
| Need alerts before monthly spend exceeds budget. | AWS Budgets. |

## Four-Domain Final Review

| If You See | Think First |
|---|---|
| "Least privilege" | IAM role/policy scope |
| "All accounts/OUs must be prevented" | SCP |
| "App users sign in" | Cognito |
| "Encrypt with customer control" | KMS customer managed key |
| "Rotate DB credentials" | Secrets Manager |
| "SQL injection/XSS" | WAF |
| "DDoS" | Shield |
| "Who changed it?" | CloudTrail |
| "Private subnet outbound IPv4" | NAT Gateway |
| "Private S3/DynamoDB" | Gateway endpoint |
| "Private other AWS APIs" | Interface endpoint |
| "Many VPCs" | Transit Gateway |
| "Two VPCs" | VPC peering |
| "Object storage" | S3 |
| "Shared Linux files" | EFS |
| "Windows SMB" | FSx for Windows |
| "HPC file system" | FSx for Lustre |
| "Cheapest interruptible compute" | Spot |
| "Steady compute discount" | Savings Plans or Reserved Instances |
| "Unknown S3 access" | Intelligent-Tiering |

## Second-Attempt Practice Routine

1. Do 20 practice questions.
2. For each miss, tag it as `IAM/Security`, `Networking`, `S3/Storage`, `Cost`, or `Other`.
3. Rewrite the missed question as a one-line clue.
4. Add why the correct answer beats your chosen answer.
5. Redo only the missed-topic section in this guide.

Example miss log:

| Missed Clue | Weak Domain | Correct Answer | Why I Missed It |
|---|---|---|---|
| Private EC2 needs S3 access at lowest cost | Networking/Cost | Gateway endpoint | I picked NAT Gateway and missed the S3/DynamoDB endpoint rule. |
| Detect PII in S3 | IAM/Security | Macie | I confused threat detection with sensitive data discovery. |
| Shared Windows file system | S3/Storage | FSx for Windows | I picked EFS but missed SMB/AD clue. |


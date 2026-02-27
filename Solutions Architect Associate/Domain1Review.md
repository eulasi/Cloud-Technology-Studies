# AWS SAA-C03 Domain 1: Design Secure Architectures - Terms & Definitions

## Core Security Concepts

**Design Secure Architectures**
- Domain 1 of SAA-C03 exam covering 30% of content focused on securing AWS resources, workloads, and data. Used as foundation for all other architectural decisions since security must be considered at every layer.

**Security at Every Layer**
- AWS best practice of implementing security controls throughout all tiers of architecture rather than just perimeter. Used to create defense-in-depth strategy protecting against multiple attack vectors.

**Principle of Least Privilege**
- Security practice granting minimum permissions necessary for users/services to perform required tasks. Used to reduce blast radius of compromised credentials and limit potential damage from security incidents.

**Blast Radius**
- Scope of damage that can occur if security credentials are compromised. Used to measure impact of security incidents and design containment strategies.

## Cloud Environment Types

**Public Cloud**
- Cloud services delivered over public internet and shared across multiple organizations. Used when cost efficiency and scalability are priorities over complete control.

**Private Cloud**
- Cloud infrastructure dedicated to single organization, either on-premises or hosted. Used when regulatory requirements or security policies require dedicated resources.

**Hybrid Cloud**
- Combination of public and private clouds with orchestration between platforms. Used to keep sensitive data on-premises while leveraging public cloud for scalability.

**Multi-Cloud**
- Use of multiple cloud service providers to avoid vendor lock-in and optimize services. Used to leverage best-of-breed services and improve disaster recovery capabilities.

## AWS Account Fundamentals

**AWS Account**
- Container for AWS resources providing billing and access control boundaries. Used to isolate environments, manage costs, and implement security controls across organizations.

**Account Root User**
- Initial user created with AWS account having unrestricted access to all services and billing. Used only for initial setup and account management tasks due to security risks.

**Root User Security Risks**
- Root user permissions cannot be restricted, creating security vulnerability if compromised. Used to understand why root user should be secured with MFA and avoided for daily operations.

**Multi-Factor Authentication (MFA)**
- Security method requiring additional verification beyond username/password. Used to add extra security layer for root user and privileged accounts.

## IAM (Identity and Access Management)

**AWS IAM Service Level**
- IAM is a global AWS service with data replicated across all regions for high availability. Used to provide consistent identity management regardless of resource location.

**IAM Users**
- Individual identities within AWS account representing people or applications. Used when you need permanent, long-term credentials for specific individuals or services.

**IAM Groups**
- Collections of IAM users that share common permission requirements. Used to simplify permission management by applying policies to groups rather than individual users.

**IAM Roles**
- Temporary identities that can be assumed by users, applications, or AWS services. Used for cross-account access, service-to-service communication, and federated access scenarios.

**When to Use IAM Roles vs Users**
- Use roles for temporary access, cross-account scenarios, and AWS services; use users for permanent human access. Roles provide better security through temporary credentials and automatic rotation.

**IAM Decision Logic**
- Process IAM uses to evaluate multiple policies attached to identity, following explicit deny, explicit allow, implicit deny order. Used to understand how conflicting policies are resolved.

**Never Hard-Code Credentials**
- Security best practice avoiding embedded access keys in application code. Use IAM roles, instance profiles, or credential providers instead for secure API access.

## IAM Policies

**IAM Policy**
- JSON document defining permissions for AWS identities or resources. Used to grant or deny access to specific AWS services and resources with fine-grained control.

**Identity-Based Policies**
- Policies attached to IAM users, groups, or roles defining what actions they can perform. Used to control what resources the identity can access and what operations they can perform.

**Resource-Based Policies**
- Policies attached directly to AWS resources defining who can access them. Used to control cross-account access and specify which principals can perform actions on the resource.

**Policy Statement Components**
- Policy elements including Effect (Allow/Deny), Action, Resource, and optionally Principal and Condition. Used to create precise permission definitions for security requirements.

**Principal Element**
- Component in resource-based policies specifying which AWS accounts, users, or roles the policy applies to. Used to grant cross-account access or specify external identities.

## Advanced IAM Concepts

**AWS Security Token Service (STS)**
- Service providing temporary security credentials for federated users and cross-account access. Used to enable secure access without sharing long-term credentials.

**Role Assumption**
- Process of temporarily taking on permissions of an IAM role using STS. Used for cross-account access, privilege escalation, and service-to-service authentication.

**Federation**
- Process of linking external identity systems (like Active Directory) with AWS IAM. Used to enable single sign-on and leverage existing corporate identity infrastructure.

**Active Directory Federation**
- Integration between on-premises Active Directory and AWS IAM using SAML or OIDC. Used to provide seamless access for corporate users without creating duplicate identities.

## Multi-Account Security

**AWS Organizations**
- Service for centrally managing multiple AWS accounts with consolidated billing and governance. Used to implement account-based isolation and apply organization-wide policies. <

**Service Control Policies (SCPs)**
- IAM policies applied at organization level to set maximum permissions for accounts. Used to enforce security guardrails and prevent privilege escalation across organization.

**AWS Control Tower**
- Service for setting up and governing secure, compliant multi-account AWS environments. Used to establish landing zones with pre-configured security and compliance controls.

**Cross-Account Access**
- Ability for identities in one AWS account to access resources in another account. Used for centralized services, shared resources, and organizational collaboration.

## Monitoring and Traceability

**AWS CloudTrail**
- Service logging all API calls made within AWS account for auditing and compliance. Used to track who did what, when, and from where for security investigations.

**Traceability**
- Ability to track and audit all access and changes to AWS resources in real-time. Used for compliance, security monitoring, and incident investigation.

**Real-Time Monitoring**
- Continuous observation of AWS environment for security events and anomalies. Used to detect and respond to threats quickly before they cause damage.

## VPC Security Fundamentals

**Amazon VPC (Virtual Private Cloud)**
- Logically isolated network section within AWS where you can launch resources. VPC is a regional service spanning multiple Availability Zones for high availability.

**Default vs Custom VPC**
- Default VPC comes pre-configured with internet access; custom VPC requires manual configuration for security. Custom VPCs provide better security control and network isolation.

**VPC Security Components**
- Network security controls including security groups, NACLs, route tables, and NAT gateways. Used together to create layered network security and traffic control.

**Security Groups**
- Virtual firewalls controlling inbound and outbound traffic at instance level. Stateful - return traffic automatically allowed; default deny all inbound, allow all outbound.

**Network Access Control Lists (NACLs)**
- Subnet-level firewalls providing additional layer of security with stateless rules. Used for subnet-wide traffic filtering with explicit allow/deny rules processed in order.

**Route Tables**
- Define how network traffic is directed within VPC and to external networks. Used to control traffic flow between subnets and to internet/VPN gateways.

**NAT Gateways**
- Managed service enabling outbound internet access for resources in private subnets. Used to allow software updates and external API calls while maintaining inbound security.

## Network Segmentation

**Public Subnets**
- Subnets with route to internet gateway allowing direct internet access. Used for resources that need to be accessible from internet like web servers and load balancers.

**Private Subnets**
- Subnets without direct internet access, requiring NAT gateway for outbound connections. Used for application servers, databases, and other backend resources requiring protection.

**Subnet Fundamentals**
- Subnets are Availability Zone-specific network segments within VPC providing structure and security boundaries. Used to organize resources and implement network security controls.

**Network Segmentation Strategies**
- Practice of dividing network into smaller segments to limit attack surface and improve security. Used to isolate different application tiers and implement defense-in-depth.

## VPC Connectivity

**VPC Endpoints**
- Gateway objects enabling private connections to AWS services without internet gateway or NAT. Used to keep traffic within AWS network for better security and performance.

**AWS PrivateLink**
- Service for securely accessing services across VPCs without exposing traffic to internet. Used to connect to services in other accounts or third-party services privately.

**VPC Peering**
- Direct network connection between two VPCs enabling private communication. Used for connecting VPCs within same or different accounts, but creates management overhead at scale.

**AWS Transit Gateway**
- Managed service connecting multiple VPCs and on-premises networks through central hub. Used to simplify network architecture and reduce peering connections.

**AWS Site-to-Site VPN**
- Secure connection between on-premises network and AWS VPC over internet. Used for hybrid connectivity when dedicated connection isn't required.

**AWS Client VPN**
- Managed VPN service for secure remote access to AWS resources. Used for remote workforce access to VPC resources and on-premises networks.

**AWS Direct Connect**
- Dedicated network connection from on-premises to AWS bypassing internet. Used for consistent performance, reduced bandwidth costs, and enhanced security.

## Application Security Services

**Amazon Cognito**
- Service providing user authentication, authorization, and user management for applications. Includes user pools for authentication and identity pools for AWS resource access.

**Cognito User Pools**
- User directories providing sign-up, sign-in, and user management for applications. Used for managing application users with features like MFA and social identity providers.

**Cognito Identity Pools**
- Service providing temporary AWS credentials to authenticated and unauthenticated users. Used to grant mobile and web applications access to AWS resources securely.

**Amazon GuardDuty**
- Threat detection service using machine learning to identify malicious activity. Used for continuous security monitoring and automated threat response.

**Amazon Macie**
- Service using machine learning to discover, classify, and protect sensitive data in S3. Used for PII detection, data classification, and compliance monitoring.

**Personally Identifiable Information (PII)**
- Data that can identify specific individuals including names, addresses, SSN, etc. Used to understand what data needs special protection and compliance measures.

## Web Application Security

**AWS Shield**
- DDoS protection service with Standard (free) and Advanced (paid) tiers. Standard protects against common attacks; Advanced provides enhanced protection and 24/7 support.

**AWS WAF (Web Application Firewall)**
- Service protecting web applications from common exploits like SQL injection and XSS. Can only be deployed on ALB, API Gateway, and CloudFront for application-layer protection.

**DDoS (Distributed Denial of Service)**
- Attack overwhelming services with traffic from multiple sources. AWS Shield and WAF provide protection against various types of DDoS attacks.

**SQL Injection**
- Attack inserting malicious SQL code into application queries. AWS WAF can detect and block SQL injection attempts using predefined or custom rules.

## Secrets Management

**AWS Secrets Manager**
- Service for storing, retrieving, and rotating sensitive information like passwords and API keys. Used for high-volume access with automatic credential rotation capabilities.

**AWS Systems Manager Parameter Store**
- Service for storing configuration data and secrets with hierarchical organization. Used for application configuration and simple secrets without automatic rotation.

**Secrets Manager vs Parameter Store**
- Use Secrets Manager for secrets requiring automatic rotation and high-volume access; use Parameter Store for configuration data and simple secrets.

**Automatic Credential Rotation**
- Feature of Secrets Manager automatically changing credentials at specified intervals. Used to improve security by regularly updating passwords and API keys.

## Data Encryption Fundamentals

**Encryption at Rest**
- Protection of stored data using encryption algorithms to prevent unauthorized access. Used when data is stored on disks, databases, or other persistent storage.

**Encryption in Transit**
- Protection of data being transferred between systems using protocols like TLS. Used when data moves between client and server or between services.

**Plaintext**
- Unencrypted data in its original, readable form (not necessarily text). Used as input to encryption algorithms along with encryption keys.

**Encryption Algorithm**
- Mathematical function that transforms plaintext into ciphertext using encryption keys. Used to provide confidentiality and integrity for sensitive data.

**Encryption Key**
- Secret value used with algorithms to encrypt and decrypt data. Used to control access to encrypted data - only those with keys can decrypt.

**Ciphertext**
- Encrypted data that appears as random characters without the decryption key. Used to protect data confidentiality during storage and transmission.

**Symmetric Encryption**
- Encryption using same key for both encryption and decryption operations. Used for bulk data encryption due to performance advantages.

**Asymmetric Encryption**
- Encryption using different keys for encryption and decryption (public/private key pairs). Used for key exchange, digital signatures, and small data encryption.

## AWS Encryption Services

**AWS Key Management Service (KMS)**
- Managed service for creating and controlling encryption keys used across AWS services. Used for centralized key management with audit trails and access controls.

**AWS CloudHSM**
- Hardware security module providing dedicated cryptographic processing. Used when regulatory requirements mandate hardware-based key storage and processing.

**KMS vs CloudHSM**
- Use KMS for most encryption needs with shared infrastructure; use CloudHSM for dedicated hardware and regulatory compliance requirements.

**AWS Certificate Manager (ACM)**
- Service for provisioning, managing, and deploying SSL/TLS certificates. Used to secure websites and applications with HTTPS encryption and automatic renewal.

**Certificate Renewal**
- Automatic process of replacing expiring SSL/TLS certificates. ACM handles renewal automatically for certificates used with AWS services.

## S3 Encryption

**S3 Client-Side Encryption**
- Data encrypted by client before uploading to S3, with client managing encryption keys. Used when you need complete control over encryption process and keys.

**S3 Server-Side Encryption**
- Data encrypted by S3 after upload using various key management options. Used for simpler encryption implementation with AWS managing the encryption process.

**SSE-C (Server-Side Encryption with Customer-Provided Keys)**
- S3 encrypts data using keys provided by customer with each request. Used when you want to manage keys but have S3 handle encryption operations.

**SSE-S3 (Server-Side Encryption with S3-Managed Keys)**
- S3 manages both encryption and keys automatically with AES-256. Used for simple encryption without key management overhead.

**SSE-KMS (Server-Side Encryption with KMS Keys)**
- S3 uses AWS KMS keys for encryption providing audit trails and access controls. Used when you need key usage logging and fine-grained access control.

## Compliance and Governance

**AWS Artifact**
- Self-service portal providing access to AWS compliance reports and agreements. Used for downloading SOC, PCI, and other compliance documentation for audits.

**Shared Responsibility Model**
- Framework defining security responsibilities between AWS and customers. AWS secures infrastructure; customers secure their data and applications.

**Compliance Requirements**
- Regulatory and industry standards that must be met for data protection and privacy. Used to determine appropriate AWS services and configurations for compliance.

**Data Classification**
- Process of categorizing data based on sensitivity and regulatory requirements. Used to apply appropriate security controls and access restrictions.

## Data Protection Strategies

**Defense in Depth**
- Security strategy using multiple layers of controls to protect against various threats. Used to ensure that if one control fails, others provide continued protection.

**Preventative Controls**
- Security measures designed to prevent security incidents from occurring. Examples include IAM policies, security groups, and encryption.

**Detective Controls**
- Security measures designed to identify and alert on security incidents. Examples include CloudTrail, GuardDuty, and CloudWatch alarms.

**Data Lifecycle Management**
- Automated policies for managing data from creation to deletion based on business rules. Used to optimize costs and meet compliance requirements.

**S3 Lifecycle Configurations**
- Rules for automatically transitioning objects between storage classes or deleting them. Used for cost optimization and compliance with data retention policies.

**S3 Intelligent Tiering**
- Storage class that automatically moves objects between access tiers based on usage patterns. Used when access patterns are unknown or changing.

## Storage Security Considerations

**EBS Encryption**
- Block-level encryption for EBS volumes with minimal performance impact. Used to protect data on EC2 instances with transparent encryption.

**S3 vs EBS Security**
- S3 provides object-level encryption and access controls; EBS provides block-level encryption for instances. Choose based on data access patterns and durability requirements.

**Encryption Performance Impact**
- Most AWS services have minimal performance impact from encryption. Some services like RDS with KMS may have slight latency increase.

**Root Keys vs Data Keys**
- Root keys encrypt data keys in envelope encryption; data keys encrypt actual data. Used to provide scalable encryption with centralized key management.

## Disaster Recovery and Backup

**Cloud Storage Benefits**
- No hardware purchase, no provisioning, faster deployment, and automated lifecycle management. Used to reduce capital expenses and operational overhead.

**Storage Types**
- Object storage (S3), block storage (EBS), and file storage (EFS) each with different characteristics. Used based on application requirements and access patterns.

**Disaster Recovery Strategies**
- Backup/restore, pilot light, warm standby, and multi-site active-active approaches. Choose based on RTO/RPO requirements and cost considerations.

**Active-Passive DR**
- Strategy using active site for normal operations and passive site for recovery. Used to balance cost and recovery time objectives.

**Backup Services**
- EBS snapshots, RDS snapshots, DynamoDB backup, and AWS Backup for centralized management. Used to protect against data loss and enable point-in-time recovery.

**AWS Backup**
- Centralized service for configuring, scheduling, and monitoring backups across AWS services. Used to simplify backup management and ensure consistent policies.

**Cross-Region Replication**
- Automatic copying of data to different AWS region for disaster recovery. Used with S3 and other services to protect against regional failures.

**AWS Storage Gateway**
- Hybrid cloud storage service connecting on-premises environments to AWS. Used for backup, archiving, and disaster recovery in hybrid environments.

## Multi-Account Security Best Practices

**Multi-Account Strategy**
- Using separate AWS accounts for different environments, teams, or applications. Used to provide isolation, simplify billing, and implement governance controls.

**AWS Control Tower vs AWS Organizations**
- Control Tower provides pre-configured governance and security; Organizations provides basic account management. Use Control Tower for comprehensive governance needs.

**Service Control Policies Implementation**
- Organization-level policies that set maximum permissions for member accounts. Used to enforce security boundaries and prevent privilege escalation.

**Federated Access Patterns**
- Methods for connecting external identity systems to AWS including SAML, OIDC, and directory services. Used to leverage existing identity infrastructure.

**AWS IAM Identity Center (formerly SSO)**
- Centralized service for managing single sign-on access across multiple AWS accounts and applications. Used in enterprise environments for unified access management.
# Cloud Security Assessment Checklist

A comprehensive cloud security review checklist for AWS, Azure, and GCP covering IAM, networking, encryption, logging, and compliance controls. Use this guide to assess and harden your cloud infrastructure across all major providers.

## Table of Contents

- [Why Cloud Security Assessments Matter](#why-cloud-security-assessments-matter)
- [Assessment Methodology](#assessment-methodology)
- [Identity and Access Management (IAM)](#identity-and-access-management-iam)
- [Network Security](#network-security)
- [Data Encryption](#data-encryption)
- [Logging and Monitoring](#logging-and-monitoring)
- [Compute Security](#compute-security)
- [Storage Security](#storage-security)
- [Database Security](#database-security)
- [Container and Kubernetes Security](#container-and-kubernetes-security)
- [Compliance Controls](#compliance-controls)
- [Cost and Resource Governance](#cost-and-resource-governance)
- [Multi-Cloud Comparison Matrix](#multi-cloud-comparison-matrix)
- [Assessment Report Template](#assessment-report-template)
- [About Petronella Technology Group](#about-petronella-technology-group)

## Why Cloud Security Assessments Matter

Cloud misconfigurations are the leading cause of cloud data breaches. Research consistently shows that over 60% of cloud security incidents result from misconfigurations rather than sophisticated attacks. Publicly exposed storage buckets, overly permissive IAM roles, and unencrypted databases are found in a majority of cloud environments during security assessments.

Regular cloud security assessments identify these issues before attackers do. This checklist provides a structured approach to evaluating your cloud security posture across the three major providers.

## Assessment Methodology

### Assessment Phases

| Phase | Duration | Activities |
|-------|----------|------------|
| 1. Scoping | 1-2 days | Define cloud accounts, regions, services in scope |
| 2. Discovery | 2-3 days | Inventory all resources, identify owners |
| 3. Assessment | 3-5 days | Evaluate controls against checklist |
| 4. Analysis | 2-3 days | Prioritize findings by risk |
| 5. Reporting | 1-2 days | Document findings with remediation steps |

### Recommended Tools

| Tool | Type | Covers |
|------|------|--------|
| [Prowler](https://github.com/prowler-cloud/prowler) | Open-source | AWS, Azure, GCP |
| [ScoutSuite](https://github.com/nccgroup/ScoutSuite) | Open-source | AWS, Azure, GCP |
| [Steampipe](https://steampipe.io/) | Open-source | AWS, Azure, GCP, multi-cloud |
| AWS Security Hub | Native | AWS |
| Microsoft Defender for Cloud | Native | Azure |
| Google Security Command Center | Native | GCP |
| [Checkov](https://www.checkov.io/) | Open-source | IaC scanning (Terraform, CloudFormation) |
| [tfsec](https://aquasecurity.github.io/tfsec/) | Open-source | Terraform security scanning |

## Identity and Access Management (IAM)

### Cross-Cloud IAM Controls

- [ ] **Enforce MFA for all users** -- Especially privileged accounts
- [ ] **Eliminate root/owner account usage** -- Use for initial setup only, then lock down
- [ ] **Implement least privilege** -- No wildcard permissions (*) in production
- [ ] **Review IAM policies quarterly** -- Remove unused roles and permissions
- [ ] **Enable just-in-time access** -- Temporary privilege escalation with approval
- [ ] **Rotate access keys and service account keys** -- Maximum 90-day rotation
- [ ] **Delete unused credentials** -- Identify and remove keys not used in 90+ days
- [ ] **Use temporary credentials** -- Prefer roles/assumed identities over long-lived keys

### AWS IAM Checklist

- [ ] Enable AWS IAM Identity Center (SSO) for centralized access
- [ ] Enable MFA on the root account with a hardware token
- [ ] Use IAM Access Analyzer to identify external access
- [ ] Enable AWS Organizations with Service Control Policies (SCPs)
- [ ] Review and minimize IAM policies with `*` actions or resources
- [ ] Use IAM roles for EC2 instances (not access keys)
- [ ] Enable credential reports and review monthly

```bash
# AWS: Check for users without MFA
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d | \
  awk -F, '$4 == "true" && $8 == "false" {print $1, "- MFA not enabled"}'
```

### Azure IAM Checklist

- [ ] Enable Azure AD Conditional Access with MFA
- [ ] Implement Privileged Identity Management (PIM) for just-in-time access
- [ ] Disable guest user access to the directory by default
- [ ] Review Azure AD sign-in and audit logs weekly
- [ ] Use Managed Identities for Azure resources (eliminate stored credentials)
- [ ] Configure Access Reviews for all privileged roles

### GCP IAM Checklist

- [ ] Enforce Organization Policy constraints for IAM
- [ ] Use Workload Identity Federation instead of service account keys
- [ ] Enable IAM Recommender to identify over-provisioned roles
- [ ] Implement VPC Service Controls for data exfiltration prevention
- [ ] Review service account key usage and delete unused keys
- [ ] Enable Cloud Identity audit logging

## Network Security

### Cross-Cloud Network Controls

- [ ] **Default deny** -- All security groups/NSGs/firewall rules deny by default
- [ ] **No 0.0.0.0/0 ingress on management ports** -- SSH (22), RDP (3389) never open to the internet
- [ ] **Enable flow logs** -- Capture all VPC/VNet traffic for analysis
- [ ] **Implement network segmentation** -- Separate production, staging, and development
- [ ] **Use private endpoints** -- Access cloud services without traversing the public internet
- [ ] **Enable DDoS protection** -- Native DDoS services on public-facing resources
- [ ] **Implement WAF** -- Web Application Firewall on all public HTTP endpoints

### AWS Network Checklist

- [ ] Review all Security Groups for overly permissive rules (0.0.0.0/0)
- [ ] Enable VPC Flow Logs on all VPCs
- [ ] Use AWS PrivateLink for service-to-service communication
- [ ] Enable AWS Shield (Standard is free; Advanced for critical workloads)
- [ ] Deploy AWS WAF on ALBs, CloudFront, and API Gateway
- [ ] Implement Transit Gateway for multi-VPC networking
- [ ] Review and clean up unused Elastic IPs and ENIs
- [ ] Enable GuardDuty for network threat detection

```bash
# AWS: Find security groups with 0.0.0.0/0 ingress
aws ec2 describe-security-groups --query \
  'SecurityGroups[?IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]].[GroupId,GroupName]' \
  --output table
```

### Azure Network Checklist

- [ ] Review all Network Security Groups (NSGs) for permissive rules
- [ ] Enable NSG Flow Logs with Traffic Analytics
- [ ] Use Azure Private Link for PaaS services
- [ ] Enable Azure DDoS Protection Standard on public IPs
- [ ] Deploy Azure Front Door or Application Gateway with WAF
- [ ] Implement Azure Firewall or third-party NVA for east-west traffic
- [ ] Use Service Endpoints or Private Endpoints for storage and databases

### GCP Network Checklist

- [ ] Review all Firewall Rules for 0.0.0.0/0 source ranges
- [ ] Enable VPC Flow Logs on all subnets
- [ ] Use Private Google Access for GCP service connectivity
- [ ] Enable Cloud Armor for DDoS and WAF protection
- [ ] Implement VPC Service Controls perimeters
- [ ] Use Shared VPC for multi-project networking
- [ ] Enable Packet Mirroring for network forensics

## Data Encryption

### Cross-Cloud Encryption Controls

- [ ] **Encrypt all data at rest** -- Enable default encryption on all storage services
- [ ] **Encrypt all data in transit** -- TLS 1.2 minimum on all connections
- [ ] **Manage encryption keys properly** -- Use cloud KMS, rotate annually
- [ ] **Use customer-managed keys (CMK) for sensitive data** -- Not just provider-managed
- [ ] **Encrypt backups** -- Backup data must be encrypted with separate keys
- [ ] **Enable TLS on all endpoints** -- Internal and external

### AWS Encryption Checklist

- [ ] Enable default encryption on all S3 buckets (SSE-S3 or SSE-KMS)
- [ ] Enable EBS encryption by default in all regions
- [ ] Enable RDS encryption for all database instances
- [ ] Use AWS KMS with customer-managed keys for sensitive workloads
- [ ] Enable key rotation on all KMS keys
- [ ] Enforce HTTPS-only on S3 bucket policies and CloudFront
- [ ] Enable encryption on SQS, SNS, Kinesis, and DynamoDB

### Azure Encryption Checklist

- [ ] Enable Azure Storage Service Encryption (on by default)
- [ ] Enable Azure Disk Encryption or Server-Side Encryption with CMK
- [ ] Enable Transparent Data Encryption (TDE) on all SQL databases
- [ ] Use Azure Key Vault for key management with HSM backing
- [ ] Enable key rotation policies in Key Vault
- [ ] Enforce HTTPS on all Storage Accounts (disable HTTP)
- [ ] Enable encryption for Cosmos DB, Service Bus, and Event Hubs

### GCP Encryption Checklist

- [ ] Verify default encryption is active on Cloud Storage (on by default)
- [ ] Use Customer-Managed Encryption Keys (CMEK) for sensitive data
- [ ] Enable encryption on Cloud SQL instances
- [ ] Use Cloud KMS for key management with rotation
- [ ] Enable Confidential Computing for workloads processing sensitive data
- [ ] Enforce HTTPS on all Cloud Run, App Engine, and Load Balancer endpoints

## Logging and Monitoring

### Cross-Cloud Logging Controls

- [ ] **Enable centralized logging** -- All cloud services sending logs to a central location
- [ ] **Enable audit logging** -- Track all administrative and data access activities
- [ ] **Set log retention to 1 year minimum** -- Compliance often requires 1-7 years
- [ ] **Protect log integrity** -- Immutable storage, separate account/project
- [ ] **Alert on critical events** -- Root account usage, IAM changes, security group changes
- [ ] **Enable threat detection** -- Native or third-party threat intelligence

### AWS Logging Checklist

- [ ] Enable CloudTrail in all regions with log file validation
- [ ] Store CloudTrail logs in a dedicated, separate account S3 bucket
- [ ] Enable S3 access logging on sensitive buckets
- [ ] Enable VPC Flow Logs centrally
- [ ] Enable GuardDuty in all regions
- [ ] Enable AWS Config with conformance packs
- [ ] Configure CloudWatch alarms for unauthorized API calls, root login, IAM changes
- [ ] Enable AWS Security Hub for centralized findings

### Azure Logging Checklist

- [ ] Enable Azure Activity Log export to Log Analytics
- [ ] Enable diagnostic logging on all resources
- [ ] Enable Microsoft Defender for Cloud on all subscriptions
- [ ] Configure Azure Sentinel (SIEM) for threat detection
- [ ] Enable Azure AD audit and sign-in logs
- [ ] Set up Action Groups for critical alerts
- [ ] Enable Azure Policy for compliance monitoring

### GCP Logging Checklist

- [ ] Enable Cloud Audit Logs (Admin Activity and Data Access)
- [ ] Export logs to BigQuery or Cloud Storage for long-term retention
- [ ] Enable Security Command Center (Standard or Premium)
- [ ] Configure log-based alerting for critical events
- [ ] Enable VPC Flow Logs and Firewall Rules Logging
- [ ] Use Chronicle SIEM for advanced threat detection

## Compute Security

- [ ] **Keep instances patched** -- Automated patching within 30 days of critical CVE
- [ ] **Use hardened images** -- CIS benchmarks, minimal installations
- [ ] **Disable public IPs on instances** -- Use bastion hosts or SSM/IAP for access
- [ ] **Enable endpoint protection** -- EDR agent on all instances
- [ ] **Use instance metadata protection** -- IMDSv2 (AWS), metadata concealment (GCP)
- [ ] **Enable integrity monitoring** -- Detect unauthorized changes to OS and applications
- [ ] **Implement auto-scaling security** -- New instances use approved AMIs/images

## Storage Security

- [ ] **No public storage buckets/blobs** -- Block public access at the account level
- [ ] **Enable versioning** -- Protect against accidental or malicious deletion
- [ ] **Enable access logging** -- Track who accesses what data
- [ ] **Implement lifecycle policies** -- Auto-delete or archive old data
- [ ] **Use bucket policies/IAM** -- Grant access to specific principals, not everyone
- [ ] **Enable object lock for compliance data** -- WORM (Write Once Read Many) protection

```bash
# AWS: Find public S3 buckets
aws s3api list-buckets --query 'Buckets[].Name' --output text | tr '\t' '\n' | \
while read bucket; do
  acl=$(aws s3api get-bucket-acl --bucket "$bucket" 2>/dev/null)
  if echo "$acl" | grep -q 'AllUsers\|AuthenticatedUsers'; then
    echo "PUBLIC: $bucket"
  fi
done
```

## Database Security

- [ ] **No public database endpoints** -- Databases in private subnets only
- [ ] **Enable encryption at rest and in transit** -- TLS for connections, KMS for storage
- [ ] **Use IAM authentication** -- Where supported, eliminate database passwords
- [ ] **Enable audit logging** -- Track all queries and administrative actions
- [ ] **Implement automated backups** -- With tested restoration procedures
- [ ] **Restrict security group/firewall access** -- Only application servers can connect
- [ ] **Enable deletion protection** -- Prevent accidental database deletion

## Container and Kubernetes Security

- [ ] **Scan container images** -- Vulnerability scanning in CI/CD and registry
- [ ] **Use minimal base images** -- Distroless or Alpine to reduce attack surface
- [ ] **Do not run containers as root** -- Use non-root users in Dockerfiles
- [ ] **Enable network policies** -- Restrict pod-to-pod communication
- [ ] **Use pod security standards** -- Enforce restricted or baseline profiles
- [ ] **Rotate secrets** -- Use external secret managers, not Kubernetes Secrets alone
- [ ] **Enable audit logging** -- Kubernetes API server audit logs
- [ ] **Implement RBAC** -- Least privilege for all service accounts
- [ ] **Keep clusters updated** -- Apply security patches within 30 days

## Compliance Controls

### Framework Mapping

| Control Area | CIS Benchmark | SOC 2 | NIST 800-53 | HIPAA |
|-------------|---------------|-------|-------------|-------|
| IAM | 1.x | CC6 | AC, IA | 164.312(d) |
| Network | 2.x, 3.x | CC6 | SC | 164.312(e) |
| Encryption | 2.x | CC6 | SC-28, SC-13 | 164.312(a)(2)(iv) |
| Logging | 2.x, 3.x | CC7 | AU | 164.312(b) |
| Compute | 4.x | CC6 | CM, SI | 164.312(a)(1) |

### Compliance Automation

| Provider | Service | Purpose |
|----------|---------|---------|
| AWS | Security Hub + Config | Automated compliance checks |
| Azure | Defender for Cloud + Policy | Regulatory compliance dashboard |
| GCP | Security Command Center | Compliance monitoring |
| Multi-cloud | Prowler, Steampipe | Cross-cloud compliance scanning |

## Cost and Resource Governance

- [ ] **Enable billing alerts** -- Alert at 50%, 80%, and 100% of budget
- [ ] **Tag all resources** -- Owner, environment, project, cost center
- [ ] **Review unused resources monthly** -- Unattached volumes, idle instances, old snapshots
- [ ] **Use reserved capacity for steady-state workloads** -- 30-60% savings
- [ ] **Implement resource quotas** -- Prevent accidental resource sprawl
- [ ] **Enable cost anomaly detection** -- Alert on spending spikes (may indicate compromise)

## Multi-Cloud Comparison Matrix

| Control | AWS | Azure | GCP |
|---------|-----|-------|-----|
| MFA enforcement | IAM, Identity Center | Conditional Access | Cloud Identity |
| Threat detection | GuardDuty | Defender for Cloud | SCC |
| SIEM | Security Lake | Sentinel | Chronicle |
| Key management | KMS | Key Vault | Cloud KMS |
| WAF | AWS WAF | Azure WAF | Cloud Armor |
| DDoS protection | Shield | DDoS Protection | Cloud Armor |
| Compliance scanning | Config + Security Hub | Policy + Defender | SCC |
| Network monitoring | VPC Flow Logs | NSG Flow Logs | VPC Flow Logs |
| Secret management | Secrets Manager | Key Vault | Secret Manager |
| Infrastructure as Code | CloudFormation | ARM/Bicep | Deployment Manager |

## Assessment Report Template

### Executive Summary
- Total findings: [count]
- Critical: [count] | High: [count] | Medium: [count] | Low: [count]
- Overall risk rating: [Critical/High/Medium/Low]

### Finding Format

```
Finding ID: CLOUD-001
Title: S3 Buckets with Public Access Enabled
Severity: Critical
Provider: AWS
Service: S3
Affected Resources: [bucket names]
Description: [what was found]
Risk: [business impact]
Remediation: [step-by-step fix]
Evidence: [screenshot/CLI output]
CIS Benchmark: 2.1.1
```

## Additional Resources

- [CIS Benchmarks for AWS, Azure, and GCP](https://www.cisecurity.org/benchmark)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/)
- [Azure Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/)
- [Google Cloud Security Best Practices](https://cloud.google.com/security/best-practices)
- [NIST SP 800-144: Cloud Computing Guidelines](https://csrc.nist.gov/publications/detail/sp/800-144/final)

## Contributing

Contributions are welcome. Please open an issue or submit a pull request with additional controls, provider-specific checks, or corrections.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Professional IT Security Services

Need expert help securing your cloud infrastructure? **Petronella Technology Group** provides:

- [Managed IT Services](https://petronellatech.com/managed-it-services/) - 24/7 monitoring and management
- [Cybersecurity Assessments](https://petronellatech.com/cybersecurity-assessment/) - Comprehensive security audits
- [Network Security](https://petronellatech.com/cybersecurity/network-security/) - Firewall, IDS/IPS, segmentation
- [AI-Powered Security](https://petronellatech.com/ai/ai-services/) - Next-gen threat detection

**Petronella Technology Group** is a CMMC-RP certified cybersecurity firm in Raleigh, NC. [Contact us](https://petronellatech.com/contact-us/) or call (919) 348-4912.

## About Petronella Technology Group

This checklist is maintained by [Petronella Technology Group, Inc.](https://www.petronellatech.com/) -- a cybersecurity and IT services firm specializing in cloud security assessments, compliance (CMMC, HIPAA, SOC 2, NIST), and managed IT for businesses across the United States.

- Website: [https://www.petronellatech.com](https://www.petronellatech.com/)
- Book a consultation: [https://book.petronella.ai](https://book.petronella.ai/)
- Phone: [(919) 348-4912](tel:9193484912)
- LinkedIn: [Petronella Technology Group](https://www.linkedin.com/company/petronella-computer-consultants-inc-)

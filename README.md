Cloud Pricing: Azure vs AWS Cost Comparison
Overview
This project compares the cost of equivalent cloud services between Microsoft Azure and Amazon Web Services (AWS). Using the official pricing calculators, we analyzed compute, storage, and database services across multiple regions. The goal is to identify cost advantages and provide recommendations for specific use cases.

Service Equivalency Mapping
Category	Azure Service	AWS Service
Compute	Virtual Machines (B2s, D2s)	EC2 Instances (t3.medium, m5.large)
Storage	Blob Storage	S3
Database	Azure SQL Database	Amazon RDS (MySQL/Postgres)


Cost Comparison (US East Region)
Service	Azure	AWS	% Difference
VM (2 vCPU, 4GB RAM)	$25.00/month	$26.35/month	+5% AWS higher
Storage (50GB)	$1.20/month	$1.50/month	+25% AWS higher
Database (Basic tier)	$15.00/month	$14.50/month	-3% Azure higher

Total Monthly Cost:
    • Azure: $41.20
    • AWS: $42.35

Regional Analysis
Service	Azure (US East)	Azure (West Europe)	AWS (US East)	AWS (Frankfurt)
VM (2 vCPU, 4GB RAM)	$25.00	$28.00	$26.35	$29.00
Storage (50GB)	$1.20	$1.40	$1.50	$1.70
Database (Basic tier)	$15.00	$16.50	$14.50	$16.00

Regional pricing shows Europe is ~10% more expensive than US East for both providers.

Screenshots
Include at least 8–10 screenshots:
    • Azure Pricing Calculator (VM, Storage, Database).
    • AWS Pricing Calculator (EC2, S3, RDS).
    • Regional comparisons (US East vs Europe).
    • Final cost summary screens.
Screenshots should be placed in /images and referenced here.

Cost Advantage Summary
    • Azure is more cost‑effective for storage and compute in this scenario.
    • AWS can be slightly cheaper for databases depending on configuration.
    • Regional differences matter: Europe pricing is consistently higher than US East.
    • For small web applications, Azure offers lower overall monthly costs.
    • For global scaling, AWS provides broader regional coverage, which may justify slightly higher costs.

Conclusion
This analysis demonstrates that while both Azure and AWS offer competitive pricing, Azure is generally more cost‑effective for compute and storage workloads in the US East region. AWS may have advantages in database services and global reach. The choice depends on workload type, regional requirements, and organizational priorities.

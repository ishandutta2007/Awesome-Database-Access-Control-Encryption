# Awesome-Database-Access-Control-Encryption

## Top Database Access Control & Encryption Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Zero-Trust Database Access Proxies, Dynamic Ephemeral Credentials, Transparent Data Encryption (TDE), Column-Level Encryption, Database Activity Monitoring (DAM) & Policy-Based Row/Column Security*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Access Control & Encryption**. These tools eliminate static database passwords via identity-aware Zero Trust proxies and short-lived dynamic credentials, enforce granular row- and column-level authorization policies, encrypt sensitive fields at rest and in transit (TDE and application-layer envelope encryption), and record tamper-evident SQL query audit trails across relational, NoSQL, and cloud warehouse infrastructure.



**Examples** include Oracle Database Vault & TDE, StrongDM, Cyral (Varonis), Imperva Data Security Fabric, HCP Vault (HashiCorp Vault), Thales CipherTrust, Satori, Teleport Enterprise, Akeyless, and IBM Guardium (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for identity-aware zero-trust database proxies (`Teleport`, `Boundary`, `Hoop.dev`), dynamic database secrets & encryption-as-a-service (`OpenBao`, `HashiCorp Vault`, `Infisical`), database-native encryption & row/column security (`pgcrypto`, `pg_tde`, `PostgreSQL RLS & pgAudit`, `SQLCipher`, `Apache Ranger`), and policy-as-code query governance (`Open Policy Agent (OPA)`, `Cerbos`, `Casbin`) — ideal for DBAs, security architects, and platform engineers building sovereign database security stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM Security Guardium](https://ibm.com)** | Enterprise data protection and compliance platform offering real-time database activity monitoring, vulnerability assessments, and encryption across hybrid data estates. | ~$3,600/year per Resource Unit (Cryptography Manager module; full suite via enterprise quote) | 30-day free trial (AWS Marketplace) or 90-day evaluation license (Db2 environments) | ~$69.8B TTM revenue (~$253B market cap, IBM) |
| **[Oracle Database Vault & Transparent Data Encryption (TDE)](https://oracle.com)** | Enterprise database security suite enforcing separation-of-duties realms alongside hardware-accelerated TDE. | $11,500/processor or $230/user (Database Vault); $15,000/processor or $300/user (Advanced Security/TDE), plus 22% annual support | Always Free OCI tier (small Autonomous DB & Compute VMs) + 30-day OCI trial ($300 credits); non-prod Developer/Evaluation license | ~$57B+ annual revenue (Oracle) |
| **[Thales CipherTrust Data Security Platform](https://thalesgroup.com)** | Enterprise Transparent Data Encryption (TDE), centralized KMIP key management, and format-preserving tokenization suite for hybrid cloud and on-premises databases. | Custom enterprise quote (modular appliance/cloud licensing) | Free-forever Community Edition (CipherTrust Manager CE, Data Protection Gateway, K8s TDE); 30- to 90-day free trials for cloud/enterprise modules | ~$24B–$25B annual revenue (~$60B market cap, Thales Group) |
| **[HCP Vault (HashiCorp Cloud Platform Vault)](https://hashicorp.com)** | Managed secrets management and encryption-as-a-service platform generating short-lived, auto-revoking database credentials and Transit envelope encryption keys. | ~$1.58/hr (~$1,150/month) per production cluster + ~$73/month per active Vault client | $500 HCP trial credit for new sign-ups; self-hosted Vault Community Edition is free forever (BSL 1.1 license, self-managed) | ~$650M annual revenue; acquired by IBM for $6.4B |
| **[Cyral (Acquired by Varonis)](https://cyral.com)** | Cloud-native database activity monitoring (DAM) and stateless data proxy enforcing SSO authentication, dynamic row/column masking, and real-time query governance. | Custom enterprise quote (per-user / data asset & module licensing) | Guided Proof of Concept (PoC) / Risk Assessment trial via Varonis sales | ~$716M TTM revenue (~$5.6B market cap, Varonis) |
| **[Imperva Data Security Fabric](https://imperva.com)** | Enterprise database security and compliance suite providing real-time Database Activity Monitoring (DAM), anomaly detection, virtual patching, and automated audit reporting. | Custom enterprise quote (per data store, traffic volume, and modules) | Guided Proof of Concept (PoC) / risk assessment (30-day trials available on select Imperva cloud products) | ~$500M annual revenue; acquired by Thales for $3.6B |
| **[Teleport Enterprise](https://goteleport.com)** | Identity-first infrastructure access platform issuing short-lived X.509 certificates for PostgreSQL, MySQL, MongoDB, SQL Server, and Redis with per-query audit logging. | ~$50,000–$100,000/year starting enterprise package (scales by MAUs & protected resources) | 14- to 30-day free trial for Teleport Cloud/Enterprise; free-forever Community Edition (self-hosted, basic features) | $1.1B valuation (Series C) |
| **[Akeyless](https://akeyless.io)** | SaaS-based Distributed Fragments Cryptography (DFC) secrets management platform delivering zero-knowledge key management, dynamic DB credentials, and KMS encryption. | $0/month (Free Tier); custom quote for Enterprise | Free-forever tier: up to 5 clients, 500–2,000 static secrets, ~5 dynamic/rotated secrets, 1 gateway cluster, 3-day audit log retention | ~$260M est. valuation (~$80M raised) |
| **[StrongDM](https://strongdm.com)** | Zero-trust Privileged Access Management (PAM) and infrastructure access proxy centralizing SSO/MFA authentication, just-in-time permissions, and full SQL session recording across databases and clusters. | ~$50/user/month (typically billed annually, often 20-user minimum) | 14-day free trial / guided PoC via StrongDM or AWS Marketplace | ~$38.6M est. annual revenue (~$76.1M raised; acquired by Delinea) |
| **[Satori](https://satoricyber.com)** | Data Security Platform operating as a transparent proxy over cloud warehouses and databases to enforce universal access controls, dynamic PII masking, and query auditing. | ~$95,000/year average starting contract (custom enterprise quote) | Guided Proof of Concept (PoC) / free trial via Satori sales | ~$1M–$10M est. revenue; acquired by Commvault for $28.25M |



## Open-Source GitHub Projects



- **[OpenBao](https://github.com)**  

  Linux Foundation open-source fork of HashiCorp Vault providing dynamic, short-lived database credentials (PostgreSQL, MySQL, MongoDB, Oracle, MSSQL) and Transit encryption-as-a-service.



- **[Teleport (Community Edition)](https://github.com)**  

  Leading open-source identity-aware access proxy replacing static database passwords with short-lived certificates, MFA, RBAC, and complete SQL query session recordings.



- **[HashiCorp Boundary](https://github.com)**  

  Open-source identity-based access management proxy providing secure, dynamic credential injection and session brokering for databases and private hosts without exposing networks or secrets.



- **[pg_tde (Percona)](https://github.com)**  

  Open-source Transparent Data Encryption (TDE) access method extension for PostgreSQL encrypting table data, indexes, and WAL files at rest with KMIP/Vault key rotation.



- **[PostgreSQL Row-Level Security (RLS), pgcrypto & pgAudit](https://github.com)**  

  Native PostgreSQL security stack combining fine-grained SQL row policies (`RLS`), column-level symmetric/asymmetric encryption (`pgcrypto`), and detailed session/object audit logging (`pgAudit`).



- **[Apache Ranger](https://github.com)**  

  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, dynamic column masking, and centralized audit logs across lakehouses and Trino.



- **[SQLCipher (Zetetic)](https://github.com)**  

  Widely adopted open-source SQLite extension providing transparent, full-database 256-bit AES encryption for embedded, mobile, and edge data stores.



- **[Open Policy Agent (OPA)](https://github.com)**  

  CNCF-graduated policy-as-code engine (`Rego`) integrated with Trino, API gateways, and database proxies to evaluate fine-grained attribute-based query authorization in real time.



- **[Infisical](https://github.com)**  

  Modern open-source secret management platform featuring dynamic database credential leasing, automatic secret rotation, and end-to-end encryption for engineering teams.



- **[Hoop.dev](https://github.com)**  

  Open-source identity-aware access gateway for databases and infrastructure offering zero-trust session auditing, AI-assisted PII data masking on query outputs, and Slack approval workflows.



- **[Google Tink](https://github.com)**  

  Multi-language, misuse-resistant cryptographic library created by Google security engineers for implementing envelope encryption, AEAD field-level database encryption, and key rotation.



- **[Cryptomator / gocryptfs / LUKS (dm-crypt)](https://github.com)**  

  Battle-tested open-source filesystem and block-level encryption engines protecting underlying database storage volumes and backup snapshots at rest.



- **[PgBouncer](https://github.com)** & **[ProxySQL](https://github.com)**  

  High-performance open-source connection poolers and protocol-aware database proxies supporting TLS termination, SCRAM-SHA-256 auth, query firewall rules, and traffic routing.



- **[Cerbos](https://github.com)** & **[OpenFGA](https://github.com)**  

  Cloud-native open-source authorization engines enabling applications to enforce fine-grained Attribute-Based (ABAC) and Relationship-Based (ReBAC) access checks before querying databases.



- **[Keycloak](https://github.com)** & **[Authentik](https://github.com)**  

  Open-source Identity Providers (IdPs) enabling centralized OIDC/SAML SSO, hardware MFA, and short-lived JWT/certificate issuance for database access proxies.



- **[Mozilla SOPS](https://github.com)**  

  Open-source encrypted file editor supporting AWS KMS, GCP KMS, Azure Key Vault, and age/PGP for safely storing database connection configurations in GitOps repositories.



- **[Wazuh](https://github.com)**  

  Unified open-source XDR and SIEM platform ingesting database audit logs (`pgAudit`, MySQL Enterprise/MariaDB Audit, MongoDB) for real-time intrusion alerting and compliance reporting.



### Additional Strong Open-Source Options



- **[MariaDB Data-at-Rest Encryption](https://github.com)** for native InnoDB tablespace, temporary table, and binary log encryption using file or KMS key plugins.

- **[MongoDB Community Edition](https://github.com)** paired with Client-Side Field Level Encryption (CSFLE) drivers for encrypting sensitive document fields before they leave the application.

- **[Trino](https://github.com)** with OPA or Apache Ranger plugins for centralized SQL query authorization, row filtering, and column masking across heterogeneous databases.

- **[Gitleaks](https://github.com)** and **[TruffleHog](https://github.com)** for continuously scanning repositories and logs to detect leaked static database URIs and passwords.

- Many community **cert-manager + mTLS** Kubernetes operators automating mutual TLS certificate rotation between application pods and database clusters.

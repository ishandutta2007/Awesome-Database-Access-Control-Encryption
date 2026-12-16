# Awesome-Database-Access-Control-Encryption

# Top Database Access Control & Encryption Ecosystem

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

- **[StrongDM](https://strongdm.com)**  
  Zero-trust Privileged Access Management (PAM) and infrastructure access proxy centralizing SSO/MFA authentication, just-in-time permissions, and full SQL session recording across databases and clusters.

- **[Oracle Database Vault & Transparent Data Encryption (TDE)](https://oracle.com)**  
  Enterprise database security suite enforcing separation-of-duties realms (preventing even privileged DBAs from viewing sensitive application data) alongside hardware-accelerated TDE.

- **[HCP Vault (HashiCorp Cloud Platform Vault)](https://hashicorp.com)**  
  Managed secrets management and encryption-as-a-service platform generating short-lived, auto-revoking database credentials and Transit envelope encryption keys.

- **[Teleport Enterprise](https://goteleport.com)**  
  Identity-first infrastructure access platform issuing short-lived X.509 certificates for PostgreSQL, MySQL, MongoDB, SQL Server, and Redis with per-query audit logging.

- **[Cyral (Acquired by Varonis)](https://cyral.com)**  
  Cloud-native database activity monitoring (DAM) and stateless data proxy enforcing SSO authentication, dynamic row/column masking, and real-time query governance.

- **[Imperva Data Security Fabric](https://imperva.com)**  
  Enterprise database security and compliance suite providing real-time Database Activity Monitoring (DAM), anomaly detection, virtual patching, and automated audit reporting.

- **[Thales CipherTrust Data Security Platform](https://thalesgroup.com)**  
  Enterprise Transparent Data Encryption (TDE), centralized KMIP key management, and format-preserving tokenization suite for hybrid cloud and on-premises databases.

- **[Satori](https://satoricyber.com)**  
  Data Security Platform operating as a transparent proxy over cloud warehouses and databases to enforce universal access controls, dynamic PII masking, and query auditing.

- **[Akeyless](https://akeyless.io)**  
  SaaS-based Distributed Fragments Cryptography (DFC) secrets management platform delivering zero-knowledge key management, dynamic DB credentials, and KMS encryption.

- **[IBM Security Guardium](https://ibm.com)**  
  Enterprise data protection and compliance platform offering real-time database activity monitoring, vulnerability assessments, and encryption across hybrid data estates.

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

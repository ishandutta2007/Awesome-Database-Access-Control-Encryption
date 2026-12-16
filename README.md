<div align="center">

![Awesome Database Access Control & Encryption](./assets/banner.svg)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

</div>

# 🔐 Awesome Database Access Control & Encryption

> **Curated List of SaaS Platforms & Open-Source GitHub Projects**  
> *Zero-Trust Database Access Proxies · Dynamic Ephemeral Credentials · Transparent Data Encryption (TDE) · Column & Row-Level Security · Database Activity Monitoring (DAM)*

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database Access Control & Encryption**. These tools eliminate static database passwords via identity-aware Zero Trust proxies and short-lived dynamic credentials, enforce granular row- and column-level authorization policies, encrypt sensitive fields at rest and in transit (TDE and application-layer envelope encryption), and record tamper-evident SQL query audit trails across relational, NoSQL, and cloud warehouse infrastructure.

**Keywords:** *database access control, database encryption, zero-trust database proxy, dynamic database credentials, transparent data encryption (TDE), database activity monitoring (DAM), row-level security (RLS), column-level encryption, secrets management.*

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Database Security** market is estimated at **$9.6 billion–$10.0 billion in 2026** (growing at ~11%–12.7% CAGR), while the **Database Encryption** sub-segment is valued at **$3.1 billion–$3.5 billion in 2026** (growing at ~13.5%+ CAGR).  

The sector is **moderately fragmented and actively consolidating**: legacy database and infrastructure giants (IBM, Oracle, Thales) hold large enterprise footprints, while cloud-native Zero-Trust and DataSecOps specialists are being rapidly acquired into broader platforms (e.g., IBM acquiring HashiCorp, Thales acquiring Imperva, Varonis acquiring Cyral, Delinea acquiring StrongDM, and Commvault acquiring Satori).

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Open-source Identity and Access Management (IAM) solution enabling centralized OIDC/SAML SSO, hardware MFA, and short-lived JWT/certificate issuance for database access proxies.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-standard secrets management and encryption-as-a-service platform generating dynamic, short-lived database credentials and Transit envelope encryption.

- **[Infisical](https://github.com/Infisical/infisical)** [![GitHub_Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&color=white)](https://github.com/Infisical/infisical/stargazers)  
  Modern open-source secret management platform featuring dynamic database credential leasing, automatic secret rotation, and end-to-end encryption for engineering teams.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight SAST tool for detecting hardcoded database URIs, passwords, and API keys in git repositories and CI/CD pipelines.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Deep-scanning secrets detection engine that finds, classifies, and verifies leaked database credentials across codebases, logs, and object storage.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source Identity Provider (IdP) supporting OIDC, SAML, and LDAP for authenticating engineers into database proxies and internal data tools.

- **[Mozilla SOPS](https://github.com/getsops/sops)** [![GitHub_Stars](https://img.shields.io/github/stars/getsops/sops?style=social&color=white)](https://github.com/getsops/sops/stargazers)  
  Open-source encrypted file editor supporting AWS KMS, GCP KMS, Azure Key Vault, and age/PGP for safely storing database connection configurations in GitOps repositories.

- **[Teleport (Community Edition)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Leading open-source identity-aware access proxy replacing static database passwords with short-lived certificates, MFA, RBAC, and complete SQL query session recordings.

- **[Casbin](https://github.com/casbin/casbin)** [![GitHub_Stars](https://img.shields.io/github/stars/casbin/casbin?style=social&color=white)](https://github.com/casbin/casbin/stargazers)  
  Powerful open-source authorization library supporting ACL, RBAC, and ABAC access control models across Go, Python, Node.js, Java, and Rust services.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform ingesting database audit logs (`pgAudit`, MySQL/MariaDB Audit, MongoDB) for real-time intrusion alerting and compliance reporting.

- **[Cryptomator](https://github.com/cryptomator/cryptomator)** [![GitHub_Stars](https://img.shields.io/github/stars/cryptomator/cryptomator?style=social&color=white)](https://github.com/cryptomator/cryptomator/stargazers)  
  Open-source client-side encryption tool protecting cloud-synced files, database dumps, and backup snapshots at rest.

- **[cert-manager](https://github.com/cert-manager/cert-manager)** [![GitHub_Stars](https://img.shields.io/github/stars/cert-manager/cert-manager?style=social&color=white)](https://github.com/cert-manager/cert-manager/stargazers)  
  Cloud-native Kubernetes X.509 certificate controller automating mutual TLS (mTLS) certificate issuance and rotation between application pods and database clusters.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine supporting OPA and Apache Ranger plugins for centralized query authorization, row filtering, and column masking across heterogeneous databases.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated policy-as-code engine (`Rego`) integrated with Trino, API gateways, and database proxies to evaluate fine-grained attribute-based query authorization in real time.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub_Stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation open-source fork of HashiCorp Vault providing dynamic, short-lived database credentials (PostgreSQL, MySQL, MongoDB, Oracle, MSSQL) and Transit encryption-as-a-service.

- **[SQLCipher (Zetetic)](https://github.com/sqlcipher/sqlcipher)** [![GitHub_Stars](https://img.shields.io/github/stars/sqlcipher/sqlcipher?style=social&color=white)](https://github.com/sqlcipher/sqlcipher/stargazers)  
  Widely adopted open-source SQLite extension providing transparent, full-database 256-bit AES encryption for embedded, mobile, and edge data stores.

- **[ProxySQL](https://github.com/sysown/proxysql)** [![GitHub_Stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance open-source MySQL/MariaDB proxy supporting TLS termination, query firewall rules, SQL injection blocking, and traffic routing.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  CNCF-incubating Relationship-Based Access Control (ReBAC) engine inspired by Google Zanzibar for fine-grained authorization checks before querying databases.

- **[Cerbos](https://github.com/cerbos/cerbos)** [![GitHub_Stars](https://img.shields.io/github/stars/cerbos/cerbos?style=social&color=white)](https://github.com/cerbos/cerbos/stargazers)  
  Cloud-native open-source authorization engine enabling applications to enforce fine-grained Attribute-Based Access Control (ABAC) policies before executing database queries.

- **[PgBouncer](https://github.com/pgbouncer/pgbouncer)** [![GitHub_Stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white)](https://github.com/pgbouncer/pgbouncer/stargazers)  
  Lightweight PostgreSQL connection pooler supporting TLS termination, SCRAM-SHA-256 authentication, and centralized connection governance.

- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access management proxy providing secure, dynamic credential injection and session brokering for databases and private hosts without exposing networks or secrets.

- **[pgAudit](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  PostgreSQL Audit Extension providing detailed session and object-level audit logging required for PCI-DSS, HIPAA, and SOC 2 compliance.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, dynamic column masking, and centralized audit logs across lakehouses and Trino.

- **[Hoop.dev](https://github.com/hoophq/hoop)** [![GitHub_Stars](https://img.shields.io/github/stars/hoophq/hoop?style=social&color=white)](https://github.com/hoophq/hoop/stargazers)  
  Open-source identity-aware access gateway for databases and infrastructure offering zero-trust session auditing, AI-assisted PII data masking on query outputs, and Slack approval workflows.

- **[Google Tink (Go)](https://github.com/tink-crypto/tink-go)** [![GitHub_Stars](https://img.shields.io/github/stars/tink-crypto/tink-go?style=social&color=white)](https://github.com/tink-crypto/tink-go/stargazers)  
  Multi-language, misuse-resistant cryptographic library created by Google security engineers for implementing envelope encryption, AEAD field-level database encryption, and key rotation.

- **[pg_tde (Percona)](https://github.com/percona/pg_tde)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/pg_tde?style=social&color=white)](https://github.com/percona/pg_tde/stargazers)  
  Open-source Transparent Data Encryption (TDE) access method extension for PostgreSQL encrypting table data, indexes, and WAL files at rest with KMIP/Vault key rotation.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Access-Control-Encryption&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Access-Control-Encryption&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Database Access Control & Encryption**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new tools or updates via Pull Request
- 📢 **Share** it with your security, platform, and DBA teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

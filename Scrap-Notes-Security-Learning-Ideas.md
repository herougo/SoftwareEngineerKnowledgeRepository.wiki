# Prompt

I have a .Net 9 C# REST backend solution for a faxing platform. Please give a checklist for security features that should be implemented.

# Answer

Below is a **practical, production-oriented security checklist** tailored to a **.NET 9 C# REST backend for a faxing platform**. Fax systems are **high-risk** because they handle **PII, PHI (HIPAA), financial documents**, and often integrate with telecom providers—so this checklist assumes a **high-assurance environment**.

I’ve grouped items by layer and marked **⚠️ Fax-specific / high-risk** items where especially important.

---

## 1. Identity & Authentication

### Core

* ☐ OAuth 2.1 / OpenID Connect (OIDC)
* ☐ Short-lived **JWT access tokens**
* ☐ Refresh tokens stored securely (rotated + revoked)
* ☐ Strong password policy (NIST SP 800-63)
* ☐ Account lockout / throttling on failed logins
* ☐ MFA (TOTP, WebAuthn preferred)

### Advanced

* ☐ Token audience + issuer validation
* ☐ Token signing key rotation
* ☐ Device/session tracking
* ☐ “Step-up auth” for sensitive actions (fax sending, downloads)

⚠️ **Fax-specific**

* ☐ Separate auth scopes for:

  * Send fax
  * Receive fax
  * View fax content
  * Admin operations

---

## 2. Authorization & Access Control

* ☐ Claims-based authorization
* ☐ Policy-based authorization (not role checks in controllers)
* ☐ Least-privilege roles
* ☐ Explicit deny-by-default policies
* ☐ Tenant isolation (if multi-tenant)
* ☐ Object-level authorization checks (fax ownership)

⚠️ **Critical**

* ☐ Verify fax ownership **on every read/download**
* ☐ Prevent IDOR (Insecure Direct Object Reference)

---

## 3. Transport Security

* ☐ HTTPS everywhere (TLS 1.2+)
* ☐ HSTS headers
* ☐ Secure cipher suites
* ☐ Mutual TLS (mTLS) for:

  * Internal services
  * Telecom/fax provider APIs

⚠️ **Fax-specific**

* ☐ Encrypted SIP / fax gateways (if applicable)

---

## 4. Data Protection & Encryption

### At Rest

* ☐ Database encryption (TDE or disk-level)
* ☐ Encryption for blob/file storage
* ☐ Per-environment encryption keys
* ☐ Key rotation strategy

### In Code

* ☐ ASP.NET Core Data Protection API
* ☐ Secrets **never** in source control
* ☐ Azure Key Vault / AWS Secrets Manager / HSM

⚠️ **Fax-specific**

* ☐ Encrypt fax PDFs/TIFFs individually
* ☐ Encrypted temporary storage during processing
* ☐ Secure deletion (overwrite or lifecycle policies)

---

## 5. Fax Content Handling (High Risk Area)

* ☐ Virus/malware scanning on uploads
* ☐ File type validation (magic bytes, not extensions)
* ☐ Size limits for fax files
* ☐ OCR sandboxing (if OCR is used)
* ☐ No inline PDF rendering from untrusted sources

⚠️ **Critical**

* ☐ Prevent path traversal in fax storage
* ☐ Signed URLs with expiration for downloads
* ☐ Disable direct public access to fax files

---

## 6. Input Validation & API Hardening

* ☐ Model validation on all endpoints

* ☐ Explicit DTOs (no entity binding)

* ☐ JSON schema validation (optional)

* ☐ Reject over-posting

* ☐ Enforce request size limits

* ☐ Strict content-type checks

* ☐ Rate limiting (ASP.NET Rate Limiting middleware)

* ☐ CAPTCHA for public endpoints

* ☐ API key throttling (if applicable)

---

## 7. Logging, Auditing & Monitoring

### Logging

* ☐ Structured logs (Serilog, OpenTelemetry)
* ☐ Correlation IDs
* ☐ Log authentication events
* ☐ Log authorization failures

### Auditing (⚠️ required for compliance)

* ☐ Fax sent/received events
* ☐ Fax viewed/downloaded events
* ☐ Admin actions
* ☐ User permission changes

⚠️ **Important**

* ☐ Logs must NOT contain fax content
* ☐ Mask PII in logs

---

## 8. Error Handling & Information Disclosure

* ☐ Centralized exception handling
* ☐ No stack traces in production
* ☐ Generic error messages to clients
* ☐ Detailed internal error logs only
* ☐ Consistent error response format

---

## 9. Secure Configuration & Hosting

* ☐ Environment-based configuration

* ☐ Disable debug features in production

* ☐ Minimal container images (if Docker)

* ☐ Read-only file systems where possible

* ☐ Least-privilege OS/service accounts

* ☐ Dependency scanning (Dependabot, Snyk)

* ☐ Regular framework updates (.NET 9 patches)

---

## 10. Third-Party & Telecom Integration

* ☐ Signed webhook verification
* ☐ IP allowlisting for providers
* ☐ Replay attack protection
* ☐ Request timestamp validation
* ☐ Separate credentials per provider

⚠️ **Fax-specific**

* ☐ Validate inbound fax metadata
* ☐ Never trust caller ID / fax headers blindly

---

## 11. Multi-Tenancy (If Applicable)

* ☐ Tenant ID enforced at DB query level
* ☐ No cross-tenant joins
* ☐ Tenant-scoped encryption keys (ideal)
* ☐ Admin isolation per tenant

---

## 12. Compliance & Legal (Fax Platforms Are Often Regulated)

* ☐ HIPAA safeguards (if healthcare)
* ☐ SOC 2 controls
* ☐ GDPR data minimization & deletion
* ☐ Data retention policies
* ☐ Right-to-be-forgotten workflows
* ☐ Access logs retained per regulation

---

## 13. Secure Development Practices

* ☐ Threat modeling (STRIDE)
* ☐ Security code reviews
* ☐ Static analysis (Roslyn analyzers, SonarQube)
* ☐ Penetration testing
* ☐ Bug bounty readiness (optional)

---

## 14. Backup, Recovery & Resilience

* ☐ Encrypted backups
* ☐ Backup access controls
* ☐ Restore testing
* ☐ Disaster recovery plan
* ☐ Immutable backups (ransomware defense)

---

## 15. ASP.NET Core / .NET 9 Specific Best Practices

* ☐ `UseAuthorization()` and `UseAuthentication()` order correct
* ☐ Disable automatic model state suppression
* ☐ `ApiController` attribute usage
* ☐ CORS locked down (no `AllowAnyOrigin`)
* ☐ Anti-forgery tokens (if cookies used)
* ☐ Minimal API endpoint authorization explicitly set

---

## Recommended Priority Order (If You’re Phasing This In)

1. **AuthN/AuthZ + HTTPS**
2. **Fax file encryption & access control**
3. **Audit logging**
4. **Rate limiting & API hardening**
5. **Secrets management**
6. **Compliance controls**
7. **Advanced monitoring & alerts**

---

## Final Note

A faxing backend is **not a normal CRUD API**. Treat it like:

* A **document vault**
* A **regulated communications system**
* A **high-value breach target**

If you want, I can:

* Map this checklist to **HIPAA / SOC 2**
* Provide a **sample secure ASP.NET 9 API template**
* Do a **threat model specifically for fax workflows**
* Create a **security backlog / Jira epics**

Just tell me your deployment environment (Azure / AWS / on-prem).

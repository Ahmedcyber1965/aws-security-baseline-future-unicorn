# AWS Cloud Security Baseline — "Future Unicorn" Project

## Executive Summary
Hands-on AWS cloud security baseline built inside an isolated AWS Project account ("Future Unicorn"). Every control maps directly to CompTIA Security+ (SY0-701) domains. The project includes hardening an S3 bucket, enforcing HTTPS in transit with a JSON bucket policy, verifying audit trails with CloudTrail, configuring a least-privilege VPC Security Group, and authoring a custom least-privilege IAM policy.

**Core Approach:** Zero standing IAM users, temporary AssumedRole credentials, default-deny network posture, encryption at rest and in transit, centralized audit logging, and custom JSON policy authoring.

---

## Architecture Diagram
![Architecture Diagram](architecture-diagram.png)

---

## Environment
- **Environment:** Isolated AWS Project (`Future Unicorn`)
- **Region:** `us-east-2` (US East — Ohio)
- **Network:** Default VPC (`vpc-0423eb72eb7bf60b5`)
- **Identity Model:** Project Team-level access (Federated / AssumedRole)
- **Plan:** AWS Free Plan + Project Credits

---

## Security Controls Implemented

### 1. Identity & Access Management (IAM)
- Audited 11 pre-configured IAM roles; distinguished administrative (`AccountFullAccessRole`) from service-linked roles.
- Confirmed **0 standing IAM users** — human access via Project Team layer; IAM users reserved for programmatic use only.
- Verified **Just-in-Time (JIT) Root Access** — no standing root password; curated temporary privileged sessions.
- Confirmed CloudTrail events show temporary **`AssumedRole`** credentials with `ASIA` keys (no long-term `AKIA` keys).

### 2. Storage Security (Amazon S3)
Hardened bucket: `future-unicorn-security-ahmed-2026`
- **Block Public Access:** On
- **Object Ownership:** ACLs disabled (policy-based access only)
- **Versioning:** Enabled
- **Default Encryption:** SSE-S3 enabled; SSE-C blocked

### 3. Encryption in Transit — S3 Bucket Policy (JSON)
Attached resource-based bucket policy enforcing HTTPS:
- `Effect: Deny`, `Principal: "*"`, `Action: "s3:*"`
- `Condition: Bool aws:SecureTransport = false`
- Explicit Deny overrides even `AdministratorAccess` over HTTP.

### 4. Audit Logging (AWS CloudTrail)
- Verified 90-day Event History.
- Audited `CreateBucket`, `PutBucketVersioning`, `PutBucketEncryption`, `PutBucketPolicy` events.
- Confirmed identity (`AssumedRole`), source IP, region, timestamp, and resource.

### 5. Network Segmentation (VPC Security Groups)
- Reviewed `default` SG (`sg-08e2937c7864cb9d1`) — self-referencing internal-only trust.
- Created `future-unicorn-https-only` (`sg-044295a060f0b6be1`):
  - Inbound: HTTPS (TCP 443) from **My IP `/32` only**
  - Outbound: default All traffic to `0.0.0.0/0`
- Stateful firewall; implicit deny for all other traffic.

### 6. Least-Privilege IAM Policy (JSON)
Created custom policy `FutureUnicornReadOnlyBucketPolicy`:
- `s3:ListBucket` on bucket ARN (no `/*`)
- `s3:GetObject` on bucket ARN with `/*`
- No wildcard actions or resources; implicit deny for everything else.

---

## Labs

- [Lab 7 — Break & Fix: Public S3 Exposure Detection & Remediation](labs/lab7-break-and-fix.md)
- [Lab 8 — Least-Privilege IAM Policy](labs/lab8-least-privilege-iam.md)

---

## Policy Files

- [S3 Deny Insecure Transport](policies/s3-deny-insecure-transport.json)
- [IAM Read-Only Bucket](policies/iam-readonly-bucket.json)

---

## CompTIA Security+ (SY0-701) Mapping

| Security+ Concept | AWS Implementation |
|---|---|
| AAA | IAM Roles + CloudTrail |
| Least Privilege | `/32` SG inbound; custom read-only IAM policy; 0 IAM users |
| Encryption at Rest | S3 SSE-S3 |
| Encryption in Transit | S3 Bucket Policy `aws:SecureTransport` |
| Integrity & Availability | S3 Versioning + Block Public Access |
| Network Segmentation | VPC Security Groups (stateful) |
| Implicit / Explicit Deny | Default SG; S3 Bucket Policy explicit deny |
| JIT / Temporary Credentials | Root access management; `ASIA` assumed-role keys |
| Audit & Non-Repudiation | CloudTrail 90-day Event History |
| Incident Response | Lab 7 break → detect → remediate |

---

## Summary of Outcomes
1. Built an isolated AWS security baseline with **zero standing IAM users**.
2. Protected data at rest and in transit with **encryption and public-access blocks**.
3. Enforced **HTTPS-only** access via JSON S3 Bucket Policy.
4. Configured **stateful least-privilege Security Group**.
5. Authored **custom least-privilege IAM policy**.
6. Completed **break-fix incident response lab**.
7. Verified end-to-end auditability via CloudTrail.

---

## Author
Ahmed Jammoudy 

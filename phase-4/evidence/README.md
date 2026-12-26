# Phase 4 - Lab Evidence

Screenshots from the Phase 4 data security work: encryption, Block Public Access, secrets in Parameter Store, versioning and recovery, and alerting on risky changes.

Sensitive values (account ID, ARNs, KMS key IDs, and email addresses) are blacked out.

---

## Screenshot Index

### 1. Default Encryption (`phase-4-01-default-encryption.png`)
- **Shows:** The lab bucket's default encryption set to SSE-S3.
- **Proves:** Objects stored in the bucket are encrypted at rest automatically.

### 2. Block Public Access (`phase-4-02-block-public-access.jpg`)
- **Shows:** Block all public access is On, with the individual settings expanded.
- **Proves:** Public bucket policies and ACLs cannot grant public access.

### 3. Parameter Store SecureString (`phase-4-03-parameter-store-securestring.jpg`)
- **Shows:** `/lab/db/password` with type SecureString and the value hidden.
- **Proves:** Secrets are stored encrypted, not in code.

### 4. Object Versions (`phase-4-04-object-versions.jpg`)
- **Shows:** `customers-test.txt` with two stored versions.
- **Proves:** Earlier versions are kept when a file changes.

### 5. Versioning Enabled (`phase-4-05-versioning-enabled.jpg`)
- **Shows:** The bucket's Bucket Versioning setting as Enabled.
- **Proves:** Versioning is active on the lab bucket.

### 6. Delete Marker (`phase-4-06-delete-marker.jpg`)
- **Shows:** A delete marker at the top of the version list, with both older versions still present.
- **Proves:** Deleting a file adds a marker rather than erasing data, so the file can be restored.

### 7. CloudTrail Trail (`phase-4-07-cloudtrail-trail.jpg`)
- **Shows:** `lab-management-trail` with status Logging, multi-region, and log file validation enabled.
- **Proves:** Management events are recorded.

### 8. SNS Topic (`phase-4-08-sns-topic.jpg`)
- **Shows:** `lab-security-alerts`, a Standard topic.
- **Proves:** There is a destination for security alerts.

### 9. SNS Subscription (`phase-4-09-sns-subscription.jpg`)
- **Shows:** The email subscription to the topic with status Confirmed.
- **Proves:** Alerts will be delivered to my inbox.

### 10. EventBridge Rule (`phase-4-10-eventbridge-rule.jpg`)
- **Shows:** `Lab-management-trail` rule, enabled, matching `PutBucketVersioning` and `PutBucketPolicy`.
- **Proves:** Changes to those settings trigger an alert.

### 11. Alert Email (`phase-4-11-alert-email.jpg`)
- **Shows:** An AWS Notification Message from `lab-security-alerts` after I changed versioning.
- **Proves:** The alert pipeline works end to end.

### 12. Versioning Restored (`phase-4-12-versioning-restored.jpg`)
- **Shows:** Bucket Versioning set back to Enabled after the alert test.
- **Proves:** I restored the lab bucket to its protected state after testing.

### 13. Encryption in Transit Test (`phase-4-13-lesson3-transit-denied.jpg`)
- **Shows:** The same object requested over plain HTTP, returning AccessDenied, while the console (HTTPS) still opens it.
- **Proves:** The bucket policy refuses requests that are not encrypted in transit.

### 14. Encryption in Transit Policy (`phase-4-14-lesson3-transit-policy.jpg`)
- **Shows:** The DenyInsecureTransport statement in the bucket policy editor, applied to the lab bucket.
- **Proves:** The policy is written to deny any request where `aws:SecureTransport` is false.

### 15. CloudTrail Event History (`phase-4-15-lesson4-event-history.jpg`)
- **Shows:** Management events for the lab bucket on November 8, 2026, including CreateBucket and PutBucketEncryption, recorded by the Mycloudlab user.
- **Proves:** Changes to the bucket are recorded in CloudTrail, which lets me investigate who changed what and when.

---

**Status:** Phase 4 evidence complete

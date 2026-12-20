# Phase 4: Data Security

In this phase I learned how to protect data itself, not just the doors to it. I covered encryption at rest and in transit, Block Public Access, secrets management, backups with versioning, and alerting on risky changes.

---

## What I Built

- **Encryption at rest:** My lab bucket `george-phase4-lab-1777` uses SSE-S3 default encryption, so stored objects are encrypted automatically.
- **Block Public Access:** All four settings are on for the lab bucket, so a public bucket policy would not take effect.
- **Secrets in Parameter Store:** I stored a test database password at `/lab/db/password` as a SecureString, encrypted with the default AWS KMS key. Its value stays hidden until revealed.
- **Backups with versioning:** I enabled S3 Versioning, uploaded a second version of a test file, deleted it, and restored it by removing the delete marker.
- **Alerting on risky changes:** I created a CloudTrail management trail (`lab-management-trail`), an SNS topic (`lab-security-alerts`) with a confirmed email subscription, and an EventBridge rule that matches `PutBucketVersioning` and `PutBucketPolicy`. I tested it by suspending and re-enabling versioning, and the alert email arrived.

---

## Concepts I Worked Through

- **Encryption at rest vs in transit:** At rest protects data sitting in storage. In transit protects data while it moves, such as over HTTPS.
- **Encryption is not access control:** A stolen access key still reads decrypted data, because S3 decrypts for any identity with permission. Least privilege, rotation, and monitoring limit that damage.
- **Secrets:** A password in a `.env` file committed to GitHub stays exposed in history, even after deletion. A SecureString parameter is read at runtime by an IAM role, and the role needs two permissions: `ssm:GetParameter` to fetch the value and `kms:Decrypt` to unlock it.
- **Versioning vs Object Lock:** Versioning protects against accidental deletes. A user with `s3:DeleteObjectVersion` can still destroy every version. Object Lock stops that, but it has to be enabled when the bucket is created.
- **Management vs data events:** Management events (changing settings) are free to record and alert on. Data events (reading or deleting individual objects) cost money, so I left them off.

---

## Key Lessons

1. Encryption protects against stolen storage, not against stolen credentials.
2. Keep secrets out of code. Store them in SecureString parameters and read them with a role.
3. A backup an attacker can delete is not a real backup. Versioning helps, but Object Lock is the stronger control.
4. Alert on changes to protection settings, such as versioning, policies, and public access blocks, so you hear about them quickly.
5. Test the alert before you trust it. My first email took a while to arrive, and I found the rule was working once I checked each step.

---

## Known Gaps

- **No Object Lock** on the lab bucket. It has to be set at creation, and I didn't create the lab bucket with it.
- **Data-event logging is off** to save credits, so object reads and deletes are not recorded.
- **No bucket policy enforcing HTTPS** (`aws:SecureTransport`). I read the example but didn't add it, to avoid breaking my own uploads.
- **Lesson 4 (CloudTrail event history)** is covered in my notes, but I have no screenshot of it in the evidence folder.
- **Secrets Manager was skipped** because it costs about $0.40 per secret per month. I used free Parameter Store instead.
- **EventBridge rule and SNS subscription are kept** for the next phase. I'll delete them if costs build up.

---

## Status

Phase 4 complete, with the gaps above noted. Evidence is in `phase-4/evidence/`.

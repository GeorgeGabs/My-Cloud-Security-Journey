# Phase 4 Lessons: Data Security

These are the seven lessons from Phase 4, written in my own words, with what I did in the lab and what I took from each one.

---

## Lesson 1: Encryption at Rest

**What it is:** Encryption at rest means data is stored in a scrambled form. I think of it as a filing cabinet where every letter is written in code. If someone steals the cabinet, they get gibberish unless they also have the key.

**What I did:** I checked my lab bucket `george-phase4-lab-1777` and confirmed its default encryption is SSE-S3, which AWS applies automatically to every new object. I uploaded a test file and saw it stored encrypted.

**What I learned:** Encryption at rest protects against stolen storage, snapshots, or copied disks. It does not protect against someone who has a valid login or access key, because S3 decrypts data for any identity that has permission to read it.

*Evidence: phase-4-01-default-encryption.png*

---

## Lesson 2: Block Public Access

**What it is:** Block Public Access is a switch that stops public permissions from taking effect, even if someone writes a bucket policy or ACL that says "everyone." I think of it as a lock on the front door that stays on even if someone leaves a sign saying "walk in."

**What I did:** I confirmed that Block all public access is On for the lab bucket, and I expanded the four individual settings to check each one.

**What I learned:** Block Public Access applies to anonymous and public access. My own IAM users still get in, because their access comes from IAM permissions. This is why it works together with the IAM lessons from Phase 2.

*Evidence: phase-4-02-block-public-access.jpg*

---

## Lesson 3: Encryption in Transit

**What it is:** Encryption in transit protects data while it travels, such as over HTTPS. I think of it as sealing the envelope while the letter is in the post.

**What I did:** I added a bucket policy with a `Deny` statement on `aws:SecureTransport` set to `false`. I then requested the same file over plain `http://`, and S3 returned AccessDenied. The console, which uses HTTPS, still opened the file. I removed the test policy afterwards.

**What I learned:** `aws:SecureTransport` controls the trip, and SSE controls the storage. They are separate settings. A policy can require HTTPS without changing how the file is stored.

*Evidence: phase-4-13-lesson3-transit-denied.jpg, phase-4-14-lesson3-transit-policy.jpg*

---

## Lesson 4: Access Logging

**What it is:** CloudTrail is the security camera for AWS. Event history records management events, such as creating buckets or changing policies, for 90 days at no cost.

**What I did:** I filtered CloudTrail event history for write events on my lab bucket and found `CreateBucket` and `PutBucketEncryption` from November 8, 2026, recorded under my `Mycloudlab` user.

**What I learned:** Event history answers "who changed my settings?" It does not record object reads or deletes, because those are data events. Those need a paid trail, so I left them off. For a suspected download, I would check for `GetObject` events, but only if data events were already turned on before the download happened.

*Evidence: phase-4-15-lesson4-event-history.jpg*

---

## Lesson 5: Secrets Management

**What it is:** A secret is any credential that must stay private, such as a database password. Secrets management keeps those values in a locked box that the application opens only when it needs them.

**What I did:** I created a parameter `/lab/db/password` in Systems Manager Parameter Store, as a SecureString encrypted with the default `aws/ssm` KMS key. The value stays hidden until revealed.

**What I learned:** A password in a `.env` file committed to GitHub stays exposed in the history, even after deletion, and bots scan for it. A SecureString is read at runtime by an IAM role, which needs two permissions: `ssm:GetParameter` to fetch the value and `kms:Decrypt` to unlock it. Both should be scoped as narrowly as possible.

*Evidence: phase-4-03-parameter-store-securestring.jpg*

---

## Lesson 6: Backups and Recovery

**What it is:** A backup is a separate copy of data kept so I can recover after loss, corruption, or attack. Versioning keeps every version of a file when it changes or is deleted.

**What I did:** I enabled versioning on the lab bucket and uploaded a changed version of `customers-test.txt`. I then deleted the file, which added a delete marker, and restored it by deleting the marker. I also saw that permanently deleting a specific version destroys that copy.

**What I learned:** Deleting a file in a versioned bucket hides it but does not erase data. Permanent deletion needs `s3:DeleteObjectVersion`, which is why that permission should be tightly held. Versioning alone does not stop a determined admin. S3 Object Lock does, but it has to be turned on when the bucket is created.

*Evidence: phase-4-04-object-versions.jpg, phase-4-05-versioning-enabled.jpg, phase-4-06-delete-marker.jpg*

---

## Lesson 7: Alerting on Risky Changes

**What it is:** An alert is an automatic notification triggered when a specific event appears in the logs. A camera nobody watches only helps after the damage is done.

**What I did:** I confirmed the CloudTrail management trail `lab-management-trail` was logging, created an SNS topic `lab-security-alerts` with a confirmed email subscription, and created an EventBridge rule that matches `PutBucketVersioning` and `PutBucketPolicy`. I tested it by suspending and re-enabling versioning, and the alert email arrived.

**What I learned:** I should alert on changes to protection settings, not on every object delete, because object deletes are data events that the trail does not record. When an alert arrives, the first things to check are `eventName`, `userIdentity`, `sourceIPAddress`, and `eventTime`.

*Evidence: phase-4-07 through phase-4-12*

---

## Known Gaps

- No Object Lock on the lab bucket.
- Data-event logging is off to save credits.
- No bucket policy enforcing HTTPS on an ongoing basis (I tested it and removed it).
- Secrets Manager was skipped to avoid the per-secret cost.
- The EventBridge rule and SNS subscription are kept for the next phase, and I will delete them if costs build up.

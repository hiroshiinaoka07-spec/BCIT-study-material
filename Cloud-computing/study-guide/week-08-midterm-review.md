# Week 8 — Midterm (Weeks 1–7)

> **From `README.md`:** Tue **Oct 27, 14:00–15:00**, room **DTC-825**, **1 hour**. Worth **30%** of the course grade.
> **Scope intel (from a classmate, noted in the Week 5 guide):** Chapter 5 / IAM **theory** was **not** on the midterm. The Week 5 Bash was — **command substitution**, **heredocs**, and **what every `if` in the lab scripts does**.

The midterm has passed, but everything here can show up again on the **cumulative final**. Main practice set: [`../quizzes/final_comprehensive_review.md`](../quizzes/final_comprehensive_review.md) (concept map, command sheet and a 25-question mock exam for Weeks 1–7).

## What was in scope

Everything on the [Week 6 test page](week-06-test-review.md), **plus Week 7**:

| Week | Guide | Must-know list |
| ---- | ----- | -------------- |
| 7 | [Storage](week-07-aws-storage.md) | Object (S3) vs block (EBS) vs file (EFS); shared responsibility for storage; S3 11 nines, 5 TB max object, 99.99% availability; **storage classes** (Standard, Intelligent-Tiering, Express One Zone, Standard-IA, One Zone-IA, Glacier Instant / Flexible / Deep Archive); Outposts, Transfer Acceleration; bucket-creation defaults; EBS gp3 / io2 / st1 / sc1; snapshots (incremental); Elastic Volumes; Multi-Attach (io2 Block Express, same AZ); EFS (NFS 4.0/4.1, many instances, elastic, regional, access points); EFS lab (port **2049** from the EC2 SG); S3 lab (`s3` vs `s3api`, `LocationConstraint`, `s3 sync`) |

## Storage cram sheet

| Question says… | Answer |
| -------------- | ------ |
| Many servers, same files, at the same time | **EFS** |
| One server's disk / boot volume / database | **EBS** |
| Files fetched by name over the internet, backups, data lake | **S3** |
| Access pattern unknown or changing | **S3 Intelligent-Tiering** |
| Rarely accessed, but needed **instantly** | **S3 Glacier Instant Retrieval** |
| Kept for years, retrieval in 12–48 h is fine, **cheapest** | **S3 Glacier Deep Archive** |
| Infrequent, re-creatable, cheapest IA, one AZ | **S3 One Zone-IA** |
| Sub-millisecond, ML training | **S3 Express One Zone** |
| Data must stay on-premises | **S3 on Outposts** |
| Slow long-distance uploads | **S3 Transfer Acceleration** |
| Mission-critical database, guaranteed IOPS | **EBS io1/io2** (up to 256,000 IOPS) |
| Big sequential reads, data warehouse, HDD | **EBS st1** |
| Cold, rarely accessed, cheapest HDD | **EBS sc1** |
| Resize or change type with no downtime | **Elastic Volumes** |
| Durability as an annual failure rate (0.1–0.2%) | **EBS** |

Lab commands to recognize:

```bash
aws s3api create-bucket --bucket "$b" --region us-west-2 \
  --create-bucket-configuration LocationConstraint=us-west-2   # needed outside us-east-1
aws s3api head-bucket --bucket "$b"                            # exists? (idempotency guard)
aws s3 sync ./data "s3://$b/backups/"                          # backup (incremental)
aws s3 sync "s3://$b/backups/" ./restore                       # restore
aws s3 rb "s3://$b" --force                                    # empty and delete bucket
```

---

## Important Paths to Remember (Weeks 1–7)

Weeks 1–5 are summarized on the [Week 6 page](week-06-test-review.md#important-paths-to-remember-weeks-15). Week 7 adds:

| Path | What it is |
| ---- | ---------- |
| `/mnt/efs` | EFS mount point on each instance |
| `/mnt/efs/shared.txt` | Test file shared between the two instances |
| `/etc/fstab` | Where cloud-init adds the `nfs4` mount line (`_netdev`, `nfsvers=4.1`) |
| `<EFS_ID>.efs.<REGION>.amazonaws.com` | EFS DNS name |
| `efs_data`, `mount_data`, `instance_<id>_data` | EFS lab data files |
| `s3://<bucket>/backups/` | Backup prefix used by `s3 sync` |
| S3 → Create bucket | Bucket-creation settings (Bucket owner enforced, Block all public access, SSE-S3) |

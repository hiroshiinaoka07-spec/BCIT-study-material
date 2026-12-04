# Week 6 — In-Class Test (Weeks 1–5)

> **From `README.md`:** "The test will happen in class." No new flipped material this week. Students with Accessibility Services accommodations who want to write in their offices should start that process early.
> **Weight:** the test is **15%** of the course grade (Week 1 evaluation table).

Use this page as a one-page checklist, then drill with [`../quizzes/week_06_quiz.md`](../quizzes/week_06_quiz.md) and the 15-question quizzes at the end of each weekly guide.

## What's in scope

| Week | Guide | Must-know list |
| ---- | ----- | -------------- |
| 1 | [Cloud fundamentals](week-01-cloud-fundamentals.md) | NIST definition; **why** organizations use cloud (flexibility, security, efficiency, cost); servers / networking / storage; public / private / community / **hybrid**; on-prem ≠ private cloud; IaaS (EC2) / PaaS (Vercel) / SaaS (Google Docs); region vs AZ (≥ 3 AZs); multitenancy; IaC; WSL — stay off `/mnt/c` |
| 2 | [IAM](week-02-iam-security.md) | AuthN vs AuthZ; root lockdown (password, **MFA**, delete root access keys); password policy; access keys (no MFA, secret shown once); SSH key pairs; users / groups / roles; least privilege; `AdministratorAccess`; federation (SAML 2.0, AD); credential report (CSV); KMS (CMK), SSE-S3 vs SSE-KMS, client-side; Artifact (PCI DSS, SOC) |
| 3 | [EC2 & cloud-init](week-03-ec2-cloud-init.md) | AMI (region-specific; 4 collections); instance families; EBS vs instance store; On-Demand / Reserved / Spot; dedicated instance vs host; Elastic IP; `ssh-keygen -f`, `ssh -i … admin@`, `ssh-keygen -R`; `#cloud-config` keys; `cloud-init status --long`; `curl` |
| 4 | [VPC](week-04-vpc-networking.md) | Default VPC `172.31.0.0/16`; `/16`–`/28`; RFC 1918; forbidden ranges; 2^(32−n); 5 reserved IPs; subnet = one AZ; public subnet = IGW + `0.0.0.0/0` route + public IP; SG (instance, stateful, deny-in default) vs NACL (subnet, stateless, allow-all default); peering / VPN / Direct Connect; the two-subnet lab |
| 5 | [AWS CLI & Bash](week-05-aws-cli-bash.md) | CLI v2; `aws login`; `~/.aws/config`; command anatomy; `--query` (JMESPath) and `--output`; `file://` vs `fileb://`; `set -euo pipefail`; `err()` to stderr; **`$( )`**; **heredocs** (quoted vs unquoted `EOF`); **every `if`** in the lab scripts |

## Ten-minute cram sheet

- **Hybrid** = on-prem + public cloud. **Community** = several orgs with similar needs share.
- **IaaS** = you manage the OS. Most AWS services are IaaS.
- `us-west-2` = region; `us-west-2a` = AZ.
- Root-only task example: **close the account**. Daily admin = an IAM user with **`AdministratorAccess`**.
- **Groups** are the efficient way to give many users the same permissions. **Roles** are for applications/services (EC2 → S3).
- **Spot** = up to 90% off, 2-minute reclaim. **Reserved** = 1–3-year billing discount. **On-Demand** = no commitment, most expensive.
- Instance store: **faster**, but **ephemeral**, **no encryption**, can't become an AMI.
- `#cloud-config` **must** be line 1. `permissions: "0644"` is a quoted string. Most cloud-init errors are **YAML indentation**.
- `/24` = 256 addresses, 251 usable on AWS. Valid VPC sizes: **/16 to /28**.
- Ping works but SSH times out between subnets → the **security group** allows ICMP but not TCP 22.
- `KeyPairs | sort_by(@, &CreateTime) | [-1].KeyName` → **newest** key name. `[0]` → **oldest**.
- `cat > f <<EOF` **expands** variables; `<<'EOF'` writes them **literally**.
- `if aws … &>/dev/null; then` branches on the **exit code**, and `set -e` doesn't fire for commands used as an `if` condition.

## Tips for the test

- Read every scenario for the **constraint word**: "cheapest", "can't be interrupted", "same AZ", "from home", "must not be public".
- For CIDR questions, write 2^(32 − n) first, then subtract 5 if the question asks for **usable** addresses.
- For Bash questions, trace the script line by line: what is `$#`, what does each `if` test, and what does the heredoc write?

---

## Important Paths to Remember (Weeks 1–5)

Full tables are at the end of each weekly guide. The ones most likely to be asked:

| Path | Week | What it is |
| ---- | ---- | ---------- |
| `/mnt/c` | 1 | Windows file system inside WSL — don't work here |
| `/etc/wsl.conf` | 1 | WSL config (`[boot]` `systemd=true`) |
| IAM → Account settings | 2 | Password policy |
| Account menu → Security credentials | 2 | Access keys and MFA (delete root keys here) |
| `https://<account-number>.signin.aws.amazon.com/console` | 2 | IAM user sign-in URL |
| `~/.ssh/aws`, `~/.ssh/aws.pub` | 3 | Private and public key |
| `~/.ssh/known_hosts` | 3 | Saved host keys (`ssh-keygen -R`) |
| `/var/www/html/index.html` | 3 | nginx page (`web:web`, `0644`) |
| Launch instance → Advanced details → User data | 3 | Where cloud-init goes |
| `172.31.0.0/16` | 4 | Default VPC CIDR |
| Actions → Edit VPC settings → Enable DNS hostnames | 4 | Lab VPC setting |
| Actions → Edit subnet settings → Enable auto-assign public IPv4 | 4 | Makes the public subnet hand out public IPs |
| Main route table → Edit routes → `0.0.0.0/0` → IGW | 4 | What makes a subnet public |
| `~/.local/bin` | 5 | Where the AWS CLI is installed |
| `~/.aws/config` | 5 | CLI region / config |
| `infrastructure_data`, `key_data` | 5 | Script output files in the current directory |

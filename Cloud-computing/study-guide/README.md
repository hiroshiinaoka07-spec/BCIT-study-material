# 3640 Cloud Computing — Study Guide

A weekly guide built from the notes, textbook chapters, GitLab labs, and in-repo lab resources. Each week has learning objectives, a concept deep dive, a repository tour, practical takeaways, a 5-question quiz with a hidden answer key, and a 15-question multiple-choice quiz at the end.

Standalone practice quizzes (MC / short answer / scenario, with answer keys) live in [`../quizzes/`](../quizzes/).

| Week | Topic | Source files |
| ---- | ----- | ------------ |
| [Week 1](week-01-cloud-fundamentals.md) | Cloud fundamentals & your Linux workstation | `wk01.md`, `linux-environment.md` |
| [Week 2](week-02-iam-security.md) | Securing your AWS account with IAM | `chapter 5`, `transcripts/6.1 …`, `transcripts/6.2 …` |
| [Week 3](week-03-ec2-cloud-init.md) | Compute with EC2 & bootstrapping with cloud-init | `chapter 7.md`, `aws-ec2.md` |
| [Week 4](week-04-vpc-networking.md) | Networking with VPCs | `chpater10` (VPC section), `aws-vpc.md`, `assets/vpc-3640.png` |
| [Week 5](week-05-aws-cli-bash.md) | Automating AWS with the CLI & Bash | `aws-cli.md`, `aws-cli-exercise.md`, [GitLab: aws-cli-exercise-start](https://gitlab.com/cit_3640/aws-cli-exercise-start) |
| [Week 6](week-06-test-review.md) | In-class test (weeks 1–5) | Review checklist for weeks 1–5 — also [`../quizzes/week_06_quiz.md`](../quizzes/week_06_quiz.md) |
| [Week 7](week-07-aws-storage.md) | AWS storage services: S3, EBS & EFS | `chapter10-week7`, `aws-storage-services.md`, [GitLab: aws-cli-efs-exercise](https://gitlab.com/cit_3640/aws-cli-efs-exercise), [GitLab: aws-cli-s3-exercise](https://gitlab.com/cit_3640/aws-cli-s3-exercise) |
| [Week 8](week-08-midterm-review.md) | Midterm (1 hour) | Tue Oct 27, 14:00–15:00, DTC-825. **No Chapter 5 / IAM theory.** Week 5 Bash (heredoc, `$( )`, lab `if`s) is in. |
| [Week 9](week-09-load-balancing-auto-scaling.md) | Scalability, load balancing & auto scaling | `cloud-scalability.md`, `load-balancing.md`, ALB lab |
| [Week 10](week-10-opentofu-intro.md) | Infrastructure as code with OpenTofu | `what-is-opentofu.md`, `install-opentofu.md`, `opentofu-iam-user.md`, `opentofu-providers.md`, `opentofu-cli-commands.md`, `lab-opentofu/` |
| [Week 11](week-11-opentofu-locals-outputs.md) | OpenTofu locals, outputs & modules | Week 11 GitLab lab |
| [Week 12](week-12-dynamodb.md) | DynamoDB (NoSQL) with the CLI & OpenTofu | `dynamodb.md`, `characters-table.md`, Week 12 GitLab lab |
| [Week 13](week-13-dns-route53.md) | DNS & Route 53 | `chpater10` (Route 53 section) — `dns.md` not yet published |
| [Week 14](week-14-final-exam-review.md) | Final exam review | Fri Dec 11, 10:00–11:00, DTC 825 (1 hour, 40%) |

**Practice finals** (multiple choice, multi-select, short answer, with answer keys): [Practice Final 1](practice-final-1.md) · [Practice Final 2](practice-final-2.md) · [By week](practice-final-by-week.md) (score each week, then study the low ones). From week 10 on, the exam style is “what does this code do?” or fill-in-the-blank, not writing a security group or EC2 instance.

## How to use this guide

1. Read the source files listed for the week first (this mirrors the course's flipped-classroom setup in `README.md`).
2. Work through the guide's deep dive with the source file open beside it.
3. Take the in-guide quiz **before** opening the answer key, then the standalone quiz in `quizzes/`.
4. Do the hands-on parts in your Linux environment and AWS account — and always log in as your IAM user, not root.

> **Cost reminder:** terminate EC2 instances, delete unused EFS file systems and S3 buckets, and release Elastic IPs when you finish a lab. Idle resources can still bill you.

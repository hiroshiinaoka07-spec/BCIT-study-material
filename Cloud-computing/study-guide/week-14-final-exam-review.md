# Week 14 — Final Exam Review

> **From `README.md`:** Fri **Dec 11, 10:00–11:00**, room **DTC 825**, **1 hour**. Worth **40%** of the course grade, the biggest single item.
> **Scope:** the README doesn't say whether the final is cumulative. Expect **Weeks 9–13** (everything since the midterm) to be the focus, with Weeks 1–7 fair game. **Input variables (Week 11 optional reading) are explicitly not on the exam.**
> **Week 10 onward, question style:** more like the AWS CLI. A question can be **“what does the code below do?”** or, at most, **fill in the blanks**. You will **not** have to write a configuration that creates a security group or an EC2 instance.

## How to study (one week out)

1. Take [the week-by-week practice final](practice-final-by-week.md) and score each week. Study any week under 7/8 before you do a timed mixed paper.
2. Take [Practice Final 1](practice-final-1.md) **closed-book, 60 minutes**. Mark it with the key.
3. Revisit the guide sections behind every question you missed.
4. Take [Practice Final 2](practice-final-2.md) two or three days later, again timed.
5. For Weeks 1–7, take the mock exam in [`../quizzes/final_comprehensive_review.md`](../quizzes/final_comprehensive_review.md).
6. The night before: read the cram sheets below and the [Week 6](week-06-test-review.md) and [Week 8](week-08-midterm-review.md) pages.

## Post-midterm guides

| Week | Guide | Topics |
| ---- | ----- | ------ |
| 9 | [Load balancing & Auto Scaling](week-09-load-balancing-auto-scaling.md) | Horizontal vs vertical; LB benefits and algorithms; ELB types; ALB vs NLB; listeners, rules, target groups, health checks; ASG min/desired/max; launch template; the ALB lab |
| 10 | [OpenTofu intro](week-10-opentofu-intro.md) | IaC; declarative + idempotent; IAM user with access keys; credential methods; providers; `~>`; `init`/`fmt`/`validate`/`plan`/`apply`/`destroy`; HCL structure; `data` vs `resource`; state file; lab concepts |
| 11 | [Locals & outputs](week-11-opentofu-locals-outputs.md) | `locals` vs `local.`; when to use locals; outputs and `value`; `description` / `sensitive` / `depends_on`; outputs render on apply; `module.<name>.<output>` |
| 12 | [DynamoDB](week-12-dynamodb.md) | Serverless NoSQL; tables / items / attributes; partition + sort key; hashing; GSI; data types; key attributes in OpenTofu; billing modes; query vs scan; lab table design |
| 13 | [DNS & Route 53](week-13-dns-route53.md) | Name resolution; records (A, AAAA, CNAME, MX, TXT, NS, alias); TTL; registration vs hosting; public vs private hosted zones; routing policies; health checks; Traffic Flow |

## Cram sheet — Weeks 9–13

### Week 9

| If the question says… | Answer |
| --------------------- | ------ |
| Add more servers | **Horizontal** (scale out) — fault tolerant, needs a load balancer |
| Bigger server | **Vertical** (scale up) — simpler, hardware limit, may need downtime, single point of failure |
| HTTP/HTTPS, paths, hosts, headers, web app, online store | **ALB** (layer 7, content-based, no static IP) |
| TCP/UDP/TLS, static IP, millions of requests/s, gaming, IoT | **NLB** (layer 4, IP/port-based) |
| Third-party firewall appliances | **Gateway Load Balancer** |
| Fewest active connections | **Least connection** (dynamic) |
| Each server in turn | **Round robin** (static; ALB default) |
| Same client → same server based on its IP | **IP hash** |
| Group never goes below / above | **Min / max** capacity |
| Instance terminated → replaced | ASG **health monitoring** keeps **desired** capacity |
| Template for ASG instances | **Launch template** |
| Clean-up order for the ALB lab | **LB → target group → instances → SG** |

### Week 10

| Command | Does | Creates |
| ------- | ---- | ------- |
| `tofu init` | Install providers | `.terraform/`, `.terraform.lock.hcl` |
| `tofu fmt` | Format code | — |
| `tofu validate` | Check for errors | — |
| `tofu plan` | Show changes (no changes made) | (`-out=file` saves a plan) |
| `tofu apply` | Make changes, prompt `yes` | `terraform.tfstate` + `.backup` |
| `tofu destroy` | Delete everything in state | — |

- **Declarative** = describe the end state. **Idempotent** = re-running gives the same result.
- `~> 6.0` = ≥ 6.0 and < 7.0.
- A resource has two labels: the **type** (fixed by the provider) and the **given name** (yours). `data` blocks **read** existing things and aren't destroyed; `resource` blocks **create and manage** things.
- References between resources create dependencies, so OpenTofu works out the creation order itself.
- Credentials: **not** in the provider block. Class = `aws configure` → `~/.aws/credentials`.
- State = JSON that tracks managed resources; don't edit or delete it; keep it out of Git.
- Applying a **saved plan** → no `yes` prompt.
- An OpenTofu-made security group has **no egress** rule until you add one (console SGs get allow-all outbound by default).

### Week 11

- Block `locals { }` (plural), reference `local.x` (singular). Scope: same module only.
- Use locals for values **repeated** and **likely to change**; overuse hurts readability.
- Output needs `value`; renders after **apply**, not plan. `sensitive = true` hides it on screen but **not** in state.
- Function analogy: variables = arguments, outputs = return values, locals = local variables.

### Week 12

- Provision **tables**, not a database. Table = items; item = attributes; attribute = key-value pair.
- Primary key = **partition key** (required, hashed → partition) + optional **sort key**.
- GSI = query by a non-key attribute; maintained automatically.
- OpenTofu declares **key attributes only**, typed **`S`, `N` or `B`**. HASH = partition key; RANGE = sort key.
- `PROVISIONED` = predictable; `PAY_PER_REQUEST` = unpredictable; changeable later.
- `query` (by key / index) beats `scan` (reads everything). Queries are case sensitive.

### Week 13

| Need | Routing policy |
| ---- | -------------- |
| One static value, default | **Simple** (no health checks) |
| 20% / 80% split | **Weighted** |
| Best performance by Region | **Latency** |
| Primary + backup | **Failover** |
| By continent / country / state | **Geolocation** |
| All healthy records, random order | **Multivalue Answer** |
| By physical distance (Traffic Flow only) | **Geoproximity** |

- Public hosted zone = internet; **private** = associated VPCs only, any name, one zone can serve many VPCs.
- Registration: 1–10 years; transfer adds ≥ 1 year; Route 53 = registrar **and** DNS host.
- Health checks: **Endpoint** (HTTP/HTTPS/TCP), **CloudWatch alarm**, **Calculated**; every 10 or 30 s.
- A = IPv4, AAAA = IPv6, CNAME = alias to another name, MX = mail, TXT = text, NS = name servers.

## Cross-week connections examiners love

| Connection | Weeks |
| ---------- | ----- |
| `169.254.169.254` metadata is **link-local**, the same range you can't use for a VPC CIDR | 4 ↔ 9 |
| The ALB lab's cloud-init uses `$( )` and an **unquoted heredoc** to write the private IP | 5 ↔ 9 |
| An ASG can mix **On-Demand and Spot** | 3 ↔ 9 |
| Bash idempotency guards (`if aws … describe …`) vs OpenTofu's built-in idempotency | 5 ↔ 10 |
| `data "aws_ami"` = the Week 5 `describe-images … sort_by()[-1]` lookup | 5 ↔ 10 |
| New IAM user with **access keys** (no MFA, shown once) for OpenTofu | 2 ↔ 10 |
| Public S3 bucket policy (`Principal = "*"`, `s3:GetObject`) vs "Block all public access" | 7 ↔ 10 |
| Big media in **S3**, metadata in **DynamoDB** | 7 ↔ 12 |
| Point a domain at an **ALB DNS name** (CNAME/alias) or an **Elastic IP** (A record) | 3, 9 ↔ 13 |
| Private hosted zones need a **VPC** (with DNS hostnames enabled, as in the Week 4 lab) | 4 ↔ 13 |

## Important Paths to Remember (Weeks 9–13)

Full tables are at the end of each weekly guide (Weeks 1–7 are summarized on the [Week 6](week-06-test-review.md) and [Week 8](week-08-midterm-review.md) pages).

### Files and folders

| Path | Week | What it is |
| ---- | ---- | ---------- |
| `/usr/local/bin/create-instance-page.sh` | 9 | ALB lab script (`root:root`, `0755`), run by `runcmd` |
| `/var/www/html/index.html` | 3, 9 | nginx page (Week 9: shows the private IP) |
| `~/.aws/config` | 5, 10 | Region (`us-west-2`) |
| `~/.aws/credentials` | 10 | OpenTofu user's access keys (from `aws configure`), shared with the CLI |
| `.env` | 10 | Alternative credential file — never commit |
| `.terraform/` | 10 | Provider plugins (from `init`) — gitignored |
| `.terraform.lock.hcl` | 10 | Provider checksums (from `init`) — **committed** |
| `terraform.tfstate` / `.backup` | 10, 11 | State: what OpenTofu manages, plus outputs (and `sensitive` values in cleartext) — gitignored |
| `*.tfvars` | 11 | Variable files — gitignored |
| `opentofu/main.tf`, `opentofu/short-answers.md` | 10–12 | Lab submission files |
| `scripts/add_comic`, `search_comic`, `list_all_comics` | 12 | put-item / query / scan |
| `/etc/resolv.conf` | 13 | Linux's configured DNS server *(supplementary)* |

### Reference paths (HCL)

| Reference | Points to |
| --------- | --------- |
| `<type>.<name>.<attr>` (e.g. `aws_instance.web.public_ip`) | A resource attribute |
| `data.<type>.<name>.<attr>` (e.g. `data.aws_ami.debian.id`) | A data source attribute |
| `local.<name>` | A local value (block is `locals`) |
| `module.<module>.<output>` | A child module's output |

### AWS console paths

| Console path | Week | What it changes |
| ------------ | ---- | --------------- |
| EC2 → Launch Templates → Create launch template | 9 | Template for ASG instances |
| EC2 → Auto Scaling Groups → Create (and Actions → Delete first at clean-up) | 9 | Min/desired/max, target tracking |
| EC2 → Target Groups → Create → Include as pending below | 9 | Register the two instances |
| EC2 → Load Balancers → Create → Application Load Balancer → Listeners and routing | 9 | ALB → target group |
| IAM → Users → Create user → Attach policies directly → `AdministratorAccess` | 10 | The OpenTofu user |
| User → Security credentials → Create access key → Command Line Interface | 10 | Its access keys |
| Route 53 → Hosted zones → Create hosted zone (public / private + VPCs) | 13 | Where a domain's records live |
| Hosted zone → Create record (type, TTL, routing policy) | 13 | DNS records |
| Route 53 → Health checks / Traffic policies | 13 | Health checks; Traffic Flow (Geoproximity) |

### Addresses

| Address | Week | What it is |
| ------- | ---- | ---------- |
| `http://169.254.169.254/latest/api/token` | 9 | IMDSv2 token (`PUT`) |
| `http://169.254.169.254/latest/meta-data/local-ipv4` | 9 | Instance's private IP |
| `https://<bucket>.s3.us-west-2.amazonaws.com/cat.webp` | 10 | Public S3 object URL |
| `arn:aws:dynamodb:us-west-2:<account-id>:table/ComicCollection` | 12 | Table ARN *(format supplementary)* |
| Port 53 / VPC base + 2 | 13 | DNS / the VPC's Route 53 Resolver |

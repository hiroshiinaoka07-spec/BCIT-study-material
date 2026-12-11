# CIT 3640 — Practice Final Exam 1

**Time:** 60 minutes (matches the real final: Fri Dec 11, 10:00–11:00, DTC 825).
**Format:** Part A — 25 multiple choice (1 mark each). Part B — 10 multi-select (2 marks each, all-or-nothing). Part C — 6 short answer (5 marks each). **Total: 75 marks.**
**Scope:** cumulative, weighted toward Weeks 9–13 (load balancing & Auto Scaling, OpenTofu, locals & outputs, DynamoDB, DNS). Input variables aren't tested (per `README.md`). From week 10 on, OpenTofu and DynamoDB questions are **“what does this code do?”** or **fill in the blanks**. You do not have to write a security group or an EC2 instance from scratch. Part C3 is the find-the-errors version of that.

Do it closed-book. The answer key is at the bottom, hidden.

---

## Part A — Multiple Choice (choose ONE)

**A1.** A company keeps its HR database in its own data center and runs its public website on AWS. Which deployment model is this?

- A) Private cloud
- B) Hybrid cloud
- C) Community cloud
- D) Public cloud

**A2.** The Week 1 notes list reasons organizations use the cloud. "New resources can be created quickly, so teams can experiment and push updates quickly" describes which one?

- A) Flexibility
- B) Security
- C) Efficiency
- D) Cost

**A3.** An application on an EC2 instance needs to write to one S3 bucket. What's the most secure way to give it access?

- A) Put an IAM user's access keys in the application's config file
- B) Use the root user's access keys
- C) Attach an IAM role to the instance, with a policy allowing only the needed actions on that bucket
- D) Make the bucket public

**A4.** A nightly batch job can be interrupted and restarted, and cost is the top priority. Which EC2 pricing model fits?

- A) Spot
- B) On-Demand
- C) Reserved, 3-year All Upfront
- D) Dedicated host

**A5.** How many IP addresses can you assign to instances in a `/26` subnet on AWS?

- A) 64
- B) 62
- C) 59
- D) 32

**A6.** An instance's security group allows inbound HTTP. Response traffic back to the client is allowed automatically. Why?

- A) Security groups are stateful
- B) NACLs allow all outbound traffic by default
- C) The route table includes a local route
- D) The internet gateway allows return traffic

**A7.** What does the file `out` contain after this runs, if `vpc_id=vpc-123`?

```bash
cat > out <<'EOF'
vpc_id=$vpc_id
EOF
```

- A) `vpc_id=vpc-123`
- B) `vpc_id=`
- C) `vpc_id=$vpc_id`
- D) Nothing — the script errors

**A8.** Hospital X-rays older than 60 days are rarely opened, but must load in milliseconds when a doctor asks. Which S3 class is the best fit for them?

- A) S3 Glacier Deep Archive
- B) S3 Glacier Instant Retrieval
- C) S3 Standard
- D) S3 Glacier Flexible Retrieval

**A9.** In the EFS lab, the EFS security group allows TCP **2049** from where?

- A) `0.0.0.0/0`
- B) The default VPC's CIDR only
- C) Your home IP address
- D) The EC2 instances' security group

**A10.** Which statement about **vertical scaling** is correct?

- A) It adds more servers behind a load balancer
- B) It's limited by the hardware capacity of the server and may need downtime
- C) It gives higher fault tolerance than horizontal scaling
- D) It requires an Auto Scaling group

**A11.** A game server fleet needs **UDP**, ultra-low latency and a **static IP**. Which load balancer fits?

- A) Application Load Balancer
- B) Classic Load Balancer
- C) Gateway Load Balancer
- D) Network Load Balancer

**A12.** An Auto Scaling group is set to min 2, desired 3, max 5. How many instances does it try to run right now?

- A) 2
- B) 3
- C) 5
- D) It depends on the launch template

**A13.** Which load balancing algorithm sends a new request to the server with the **fewest active connections**?

- A) Round robin
- B) IP hash
- C) Least connection
- D) Weighted round robin

**A14.** You run `tofu apply` on an unchanged configuration for the third time. What does OpenTofu do?

- A) Creates a third copy of each resource
- B) Reports no changes, because the infrastructure already matches the configuration
- C) Destroys and re-creates everything
- D) Fails because the resources already exist

**A15.** After writing the `terraform { required_providers { … } }` block, you run `tofu init`. What does it create?

- A) `.terraform/` and `.terraform.lock.hcl`
- B) `terraform.tfstate` and `terraform.tfstate.backup`
- C) `~/.aws/credentials`
- D) `main.tf`

**A16.** With `version = "~> 6.0"`, which provider version could OpenTofu install?

- A) 5.99.0
- B) 7.0.0
- C) 6.14.1
- D) 7.1.0

**A17.** A teammate deletes `terraform.tfstate` from a project whose resources are still running in AWS. What's the main consequence?

- A) Nothing — OpenTofu rebuilds the state from `main.tf`
- B) All the AWS resources are automatically deleted
- C) OpenTofu no longer knows it manages those resources; you may have to delete them in the console
- D) The provider has to be re-downloaded

**A18.** You run `tofu destroy` on a configuration that has a `data "aws_vpc" "default"` block and a `resource "aws_instance" "web"` block. What is destroyed?

- A) The instance only — the default VPC is only read by the data block
- B) The default VPC and the instance
- C) The default VPC only
- D) Nothing — data blocks block `destroy`

**A19.** Given `locals { region_tag = "west" }`, which reference is correct?

- A) `locals.region_tag`
- B) `var.region_tag`
- C) `local.region_tag`
- D) `${locals[region_tag]}`

**A20.** When are a root module's output values rendered on the command line?

- A) After `tofu validate`
- B) After `tofu plan`
- C) After `tofu fmt`
- D) After `tofu apply`

**A21.** What do you provision when you use DynamoDB?

- A) Tables
- B) A database instance size
- C) An EBS volume
- D) A database engine version

**A22.** A `Students` table has `StudentID` as its partition key. You often need to find students by `LastName` without scanning the table. What should you add?

- A) A sort key of `LastName`
- B) A Global Secondary Index with `LastName` as its partition key
- C) A second table with the same data
- D) A `PROVISIONED` billing mode

**A23.** Which billing mode does AWS recommend for a new app with **unpredictable** traffic?

- A) `PROVISIONED`
- B) `RESERVED`
- C) `PAY_PER_REQUEST`
- D) `SPOT`

**A24.** You want traffic to go to a primary site, and to a backup site **only** if the primary's health check fails. Which Route 53 routing policy fits?

- A) Failover
- B) Weighted
- C) Simple
- D) Geolocation

**A25.** EC2 instances in a VPC need to resolve `db.internal.example` to a database's private IP, and nobody on the internet may resolve it. What do you create?

- A) A public hosted zone
- B) A domain registration for `internal.example`
- C) A Traffic Flow policy
- D) A private hosted zone associated with the VPC

---

## Part B — Multi-Select (choose ALL that apply; the number to choose is given)

**B1.** Which are advantages of **horizontal** scaling according to the course notes? (Select TWO.)

- A) Higher fault tolerance
- B) Simpler to manage than vertical scaling
- C) Supports high availability
- D) Never needs a load balancer
- E) No configuration changes required

**B2.** Which are **Application Load Balancer** capabilities? (Select THREE.)

- A) Routing based on the URL path
- B) Routing based on the host header
- C) A static IP address per AZ
- D) Lambda functions as targets
- E) Load balancing UDP traffic

**B3.** Which files does `tofu apply` create or update in the project directory? (Select TWO.)

- A) `terraform.tfstate`
- B) `.terraform.lock.hcl`
- C) `terraform.tfstate.backup`
- D) `.terraform/`
- E) `main.tf`

**B4.** Which methods of giving AWS credentials to OpenTofu are acceptable according to the course notes? (Select TWO.)

- A) Writing the keys as arguments in the `provider "aws"` block
- B) Environment variables in a `.env` file that you `source`
- C) Shared credentials files created with `aws configure`
- D) Committing `~/.aws/credentials` to the project's Git repo
- E) Using the root user's access keys

**B5.** Which DynamoDB types can be used in an OpenTofu `aws_dynamodb_table` **`attribute`** block? (Select THREE.)

- A) `S`
- B) `BOOL`
- C) `N`
- D) `M`
- E) `B`

**B6.** Which statements about a DynamoDB **Global Secondary Index** are true? (Select TWO.)

- A) It lets you query by an attribute other than the table's primary key
- B) You must update it manually every time an item changes
- C) DynamoDB maintains it automatically when items are added, updated or deleted
- D) It must use the same partition key as the table
- E) It turns every query into a scan

**B7.** Which statements about Route 53's **Simple** routing policy are true? (Select TWO.)

- A) It is the default for new records
- B) It returns all records in random order
- C) It doesn't check whether the resource is available
- D) It splits traffic by ratio
- E) It's only available through Traffic Flow

**B8.** Which should you do to secure the AWS root user? (Select TWO.)

- A) Enable MFA
- B) Use it for day-to-day administration
- C) Create a strong password
- D) Add it to an "admins" IAM group
- E) Create long-lived access keys for it

**B9.** Why might you choose an EC2 **instance store** volume over EBS? (Select TWO.)

- A) It provides faster read/write performance
- B) Its data survives an instance stop
- C) It's physically attached to the host
- D) It can be encrypted with KMS
- E) It can be converted into an AMI

**B10.** Which commands **change** real AWS infrastructure? (Select THREE.)

- A) `tofu plan`
- B) `tofu apply`
- C) `tofu validate`
- D) `tofu destroy`
- E) `aws ec2 run-instances …`
- F) `aws ec2 describe-instances …`

---

## Part C — Short Answer (5 marks each)

**C1. Declarative and idempotent.** Define both terms as the course does. Then contrast how the Week 5 Bash key-import script achieves "don't create a duplicate" with how OpenTofu achieves it.

**C2. Pick the load balancer.** A company runs (a) an online store with separate services for `/products/*` and `/cart/*`, and (b) a real-time multiplayer game server that uses UDP. Choose ALB or NLB for each, and justify with at least two features from the course comparison table.

**C3. Find the errors.** This `main.tf` fails `tofu validate`. Identify **five** problems and give the fix for each.

```hcl
local {
  instance_type = "t3.micro"
}

data "aws_ami" "debian" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["debian-13-amd64-*"]
  }
}

resource "aws_instance" {
  ami           = aws_ami.debian.id
  instance_type = locals.instance_type
}

outpt "instance_id" {
  value = aws_instance.web.id
}
```

**C4. DynamoDB design.** A game studio stores each player's **match history**: `PlayerID`, `MatchDate`, `Score`, `Map`. It needs to (1) get all matches for one player, sorted by date, and (2) find all matches on a given `Map`. Propose the primary key (partition key and sort key) and any index. Explain how DynamoDB uses the partition key to store items, and why you didn't choose `Map` as the table's partition key.

**C5. DNS resolution.** A user types `www.example.com` into a browser for the first time. Describe the steps from the browser to the authoritative server and back. Where would Route 53 fit, and what does the record's **TTL** control?

**C6. Self-healing web tier.** You put an ALB in front of an Auto Scaling group (min 2, desired 2, max 4) spread across three AZs, with target tracking on CPU. Describe what happens (a) when one instance fails its health check, and (b) when average CPU climbs well above the target. Then give the clean-up steps so nothing keeps running or billing.

---

<details>
<summary><strong>Answer Key — Part A (click to expand)</strong></summary>

| Q | Ans | Why |
| - | --- | --- |
| A1 | **B** | Your own infrastructure + a public cloud = **hybrid**. On-prem ≠ private cloud. |
| A2 | **C** | **Efficiency**: new resources can be created quickly, so teams experiment and push updates quickly. |
| A3 | **C** | An **IAM role** with EC2 as the trusted entity gives temporary credentials, and least privilege limits it to one bucket. Keys on disk can leak. |
| A4 | **A** | **Spot** is up to 90% off and fine when interruptions are acceptable. |
| A5 | **C** | 2^(32−26) = 64, minus AWS's **5 reserved** = **59**. |
| A6 | **A** | Security groups are **stateful**: replies to allowed traffic are allowed automatically. |
| A7 | **C** | A **quoted** `'EOF'` disables expansion, so the text is written literally. |
| A8 | **B** | **Glacier Instant Retrieval** = archive pricing with **millisecond** access; medical imaging is the textbook example. |
| A9 | **D** | NFS port 2049 is allowed only from the **EC2 security group**, never from the internet. |
| A10 | **B** | Vertical scaling is limited by hardware and may need downtime; it's still a single point of failure. |
| A11 | **D** | **NLB**: layer 4, TCP/UDP, very high performance, static IP. |
| A12 | **B** | The group keeps **desired** capacity (3) between min and max. |
| A13 | **C** | **Least connection** is a dynamic algorithm based on active connections. |
| A14 | **B** | **Idempotent**: re-applying converges on the same state, so there are no changes. |
| A15 | **A** | `init` installs providers into `.terraform/` and writes the lock file. State comes from `apply`. |
| A16 | **C** | `~> 6.0` allows ≥ 6.0 and < 7.0. |
| A17 | **C** | State is how OpenTofu tracks what it manages. Without it, the resources are "orphaned" but still running and billing. |
| A18 | **A** | Data blocks only **read** existing objects; `destroy` removes managed **resources**. |
| A19 | **C** | Declared in `locals`, referenced as `local.` (singular). |
| A20 | **D** | The docs: outputs are only rendered when OpenTofu **applies** a plan. |
| A21 | **A** | DynamoDB is serverless: you **provision tables**, not a database. |
| A22 | **B** | A **GSI** lets you query by a non-key attribute without a scan. |
| A23 | **C** | `PAY_PER_REQUEST` for unpredictable workloads; `PROVISIONED` for predictable. |
| A24 | **A** | **Failover** routes to the primary unless it's unhealthy. |
| A25 | **D** | A **private hosted zone** resolves only from associated VPCs. |

</details>

<details>
<summary><strong>Answer Key — Part B (click to expand)</strong></summary>

| Q | Ans | Why |
| - | --- | --- |
| B1 | **A, C** | Horizontal scaling improves performance, **high availability** and **fault tolerance**. It's **more** complex and usually **needs** a load balancer. |
| B2 | **A, B, D** | Path- and host-based routing and Lambda targets are ALB features. Static IP and UDP are **NLB**. |
| B3 | **A, C** | `apply` writes `terraform.tfstate` and its `.backup`. The lock file and `.terraform/` come from `init`. |
| B4 | **B, C** | The notes show environment variables (common in practice) and shared credentials via `aws configure` (class method). Never put keys in the provider block or Git, and never use root keys. |
| B5 | **A, C, E** | OpenTofu's `attribute` block supports only `S`, `N` and `B`. |
| B6 | **A, C** | A GSI queries by another attribute and is **maintained automatically**. It can use a **different** partition key. |
| B7 | **A, C** | Simple is the **default** and **doesn't check health**. Random order is Multivalue; ratio is Weighted; Traffic Flow-only is Geoproximity. |
| B8 | **A, C** | Chapter 5 review question: **MFA** and a **strong password**. Never use root daily, and delete its access keys. |
| B9 | **A, C** | Instance store is **faster** because it's **directly attached**. It's ephemeral, unencrypted, and can't become an AMI. |
| B10 | **B, D, E** | `apply`, `destroy` and `run-instances` change infrastructure. `plan`, `validate` and `describe-*` only read or check. |

</details>

<details>
<summary><strong>Answer Key — Part C (click to expand)</strong></summary>

**C1 (5).** **Declarative** (1): you describe what the end result should look like, and OpenTofu works out the changes needed. **Idempotent** (1): running it repeatedly produces the same end result without extra unintended changes (no "million EC2 instances"). **Bash** (1.5): the Week 5 script is **imperative** — it has to check by hand with `if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null; then err …; fi` and stop if the key exists. **OpenTofu** (1.5): compares the desired configuration with the **state file** and real infrastructure, and only creates, changes or destroys what differs. Idempotency is built in.

**C2 (5).** (a) **ALB** (2.5): layer 7, HTTP/HTTPS, **content-based (path) routing** sends `/products/*` and `/cart/*` to different target groups; "web apps and APIs / online store" is the table's example. (b) **NLB** (2.5): layer 4, supports **UDP** (TCP/UDP/TLS), **very high performance / low latency**, **static IP**; the table lists **gaming**. Any two correct table features per choice.

**C3 (5, one per error).**
1. `local {` → **`locals {`** (the block is plural).
2. `resource "aws_instance" {` is missing the **name label** → `resource "aws_instance" "web" {`.
3. `ami = aws_ami.debian.id` → **`data.aws_ami.debian.id`** (data sources need the `data.` prefix).
4. `instance_type = locals.instance_type` → **`local.instance_type`** (the reference is singular).
5. `outpt` → **`output`**. (Once error 2 is fixed with the name `web`, `aws_instance.web.id` resolves.)

**C4 (5).**
- **Partition key `PlayerID`, sort key `MatchDate`** (2). All of a player's matches share a partition key and are **sorted by date** within it. The combination is unique.
- **A GSI with `Map` as its partition key** (optionally `MatchDate` as sort key) (1) to query by map without a **scan**.
- **Hashing** (1): DynamoDB feeds the partition key value into an internal **hash function**, and the output decides which **partition** (physical storage) holds the item.
- **Why not `Map`** (1): it has few distinct values, so traffic would concentrate on a few partitions (hot partitions), and it doesn't identify a player's matches. Partition keys should have many distinct, evenly accessed values.

**C5 (5).**
1. The browser/OS asks a **recursive resolver** (ISP, VPC resolver, 8.8.8.8). If it's cached, the resolver answers. (1)
2. If not, the resolver asks a **root** server, which points to the **`.com` TLD** servers. (1)
3. The TLD servers return the **NS** records for `example.com`'s **authoritative** name servers. (1)
4. The authoritative server (a **Route 53 hosted zone**, if Route 53 hosts the DNS) returns the **A/AAAA** (or CNAME/alias) record. The resolver caches it and returns the IP to the browser. (1)
5. **TTL** = how many seconds resolvers may **cache** the answer before asking again. A long TTL means fewer lookups but slower propagation of changes. (1)

**C6 (5).**
- (a) The **ALB** health check marks the instance unhealthy and **stops routing** to it. The ASG (using ELB/EC2 health checks) **terminates and replaces** it to keep **desired = 2**, and the new instance is **registered** with the target group automatically. (2)
- (b) **Target tracking** raises desired capacity, launching instances (up to **max 4**), balanced across AZs, and registers them with the ALB. When load drops, it scales back **in** (never below **min 2**). (2)
- **Clean-up** (1): delete the **load balancer** and **target group**, then delete the **Auto Scaling group** (which terminates its instances), then the **launch template**, then any security groups. Don't just terminate instances, because the ASG will replace them.

</details>

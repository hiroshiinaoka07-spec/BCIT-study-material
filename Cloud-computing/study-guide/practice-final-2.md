# CIT 3640 — Practice Final Exam 2

**Time:** 60 minutes (matches the real final: Fri Dec 11, 10:00–11:00, DTC 825).
**Format:** Part A — 25 multiple choice (1 mark each). Part B — 10 multi-select (2 marks each, all-or-nothing). Part C — 6 short answer (5 marks each). **Total: 75 marks.**
**Scope:** cumulative, weighted toward Weeks 9–13. No question repeats [Practice Final 1](practice-final-1.md).

Do it closed-book, ideally a few days after Practice Final 1. The answer key is at the bottom, hidden.

---

## Part A — Multiple Choice (choose ONE)

**A1.** Several universities with the same research-data rules pool their infrastructure and share it among themselves. Which deployment model is this?

- A) Public cloud
- B) Hybrid cloud
- C) Community cloud
- D) Private cloud

**A2.** Google Docs is the course's example of which service model?

- A) SaaS
- B) PaaS
- C) IaaS
- D) FaaS

**A3.** Which IAM tool gives you a **CSV** showing each user's last login, MFA status and access-key rotation dates?

- A) AWS Artifact
- B) The credential report
- C) AWS KMS
- D) The IAM Policies page

**A4.** Which credential type has **no MFA option** and shows its secret **only once**?

- A) A console password
- B) An SSH key pair
- C) An IAM role
- D) Access keys (access key ID + secret access key)

**A5.** You spent a week configuring an EC2 server and want to launch exact copies. What do you do?

- A) Create an AMI from a snapshot of the instance's EBS volume
- B) Copy the instance store volume to S3
- C) Buy a Reserved Instance
- D) Attach an Elastic IP

**A6.** What must the **first line** of a cloud-init YAML user-data file be?

- A) `#!/bin/bash`
- B) `---`
- C) `#cloud-config`
- D) `cloud-init: true`

**A7.** An instance is in a subnet whose route table has **only the local route**. It has a public IP, and its security group allows SSH from anywhere. Why can't you SSH in from home?

- A) The NACL blocks SSH by default
- B) There's no route `0.0.0.0/0 → internet gateway`, so the subnet isn't public
- C) Security groups block all inbound traffic
- D) Public IPs only work in the default VPC

**A8.** Two instances in the **same subnet** must not talk on port 5432. Which tool can enforce this?

- A) The subnet's network ACL
- B) The route table
- C) The internet gateway
- D) The instances' security groups

**A9.** What does this command print?

```bash
aws ec2 describe-instances --instance-ids "$instance_id" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```

- A) The instance's private IP
- B) The instance's public IP, as plain text
- C) A JSON list of every instance
- D) The instance ID

**A10.** A script has `set -euo pipefail` and uses `$subnet_id`, which was never set. What happens?

- A) It continues with an empty string
- B) It uses the default subnet
- C) It stops with an error about the unbound variable
- D) It prompts the user for a value

**A11.** What's the availability of **S3 One Zone-IA**?

- A) 99.5%
- B) 99.99%
- C) 99.9%
- D) 11 nines

**A12.** Which statement about EBS **Multi-Attach** is correct?

- A) Works with every volume type across any AZ
- B) Only gp3 supports it
- C) Lets EFS attach to EC2
- D) io2 Block Express only, instances in the same AZ, and the application must handle concurrent writes

**A13.** One of three targets behind an ALB fails its health check. What does the ALB do?

- A) Keeps sending it a third of the traffic
- B) Shuts down the whole load balancer
- C) Routes traffic only to the healthy targets
- D) Deletes the target group

**A14.** In the ALB lab's cloud-init, what is `169.254.169.254`?

- A) The ALB's private IP
- B) The instance metadata service, a link-local address reachable only from the instance
- C) The default VPC's DNS server
- D) The internet gateway

**A15.** Which is a **static** load balancing algorithm?

- A) Weighted round robin
- B) Least connection
- C) Least response time
- D) Resource-based

**A16.** How much does EC2 Auto Scaling itself cost?

- A) A fixed monthly fee per group
- B) A charge per scaling event
- C) Double the EC2 price
- D) Nothing extra — you pay for the instances and other resources it uses

**A17.** Which OpenTofu command checks your code for errors **without** contacting AWS to plan changes?

- A) `tofu validate`
- B) `tofu apply`
- C) `tofu destroy`
- D) `tofu output`

**A18.** You run `tofu plan -out=release` and then `tofu apply "release"`. What's different from a plain `tofu apply`?

- A) You must type `yes` twice
- B) It applies to every Region
- C) The saved plan is applied without being printed again or asking for `yes`
- D) It runs `tofu destroy` first

**A19.** In `resource "aws_security_group" "allow_ssh" { … }`, which part **can't** you rename to something of your choosing?

- A) `allow_ssh`
- B) `aws_security_group`
- C) The `name` argument's value
- D) The `description` argument's value

**A20.** In the Week 10 lab, how does the bucket name get into `cloud-init.yaml`?

- A) `file()` reads it from the state file
- B) An environment variable
- C) The `templatefile()` function fills in `${bucket_name}` from a map passed in
- D) A data block

**A21.** An output is marked `sensitive = true`. Which is true?

- A) The value is encrypted in the state file
- B) The value is hidden in CLI messages but still stored in state in cleartext
- C) The output is never created
- D) Only the root user can see it

**A22.** A child module `network` declares `output "vpc_id"`. How does the parent reference it?

- A) `module.network.vpc_id`
- B) `output.network.vpc_id`
- C) `local.network.vpc_id`
- D) `data.network.vpc_id`

**A23.** A DynamoDB table has a **partition key only** (`OrderID`). What happens if you `put-item` with an `OrderID` that already exists?

- A) A second item with the same key is added
- B) DynamoDB creates a sort key automatically
- C) The table switches to a composite key
- D) Two items can't share a partition key value, so the existing item is replaced

**A24.** Why is `query` preferred over `scan` for looking up items?

- A) `scan` can't read strings
- B) `query` uses a key condition and reads only matching items; `scan` reads every item
- C) `query` works without a key
- D) `scan` only works on GSIs

**A25.** Which DNS record type makes `shop.example.com` an alias for another **name** (like an ALB's DNS name)?

- A) A
- B) MX
- C) CNAME
- D) TXT

---

## Part B — Multi-Select (choose ALL that apply; the number to choose is given)

**B1.** Which are true about EC2 Auto Scaling? (Select TWO.)

- A) It can balance instances across multiple AZs
- B) It replaces terminated or impaired instances to maintain desired capacity
- C) It can scale above the maximum capacity during spikes
- D) It requires an Application Load Balancer
- E) It only supports one instance type per group

**B2.** Which are true about a **Network Load Balancer**? (Select TWO.)

- A) It operates at OSI layer 4
- B) It routes based on URL paths
- C) It supports a static IP address
- D) It's best suited to HTTP header routing
- E) It can only route HTTPS

**B3.** Which block types take **exactly two labels**? (Select TWO.)

- A) `resource`
- B) `output`
- C) `data`
- D) `provider`
- E) `locals`

**B4.** Which are **optional** arguments of an `output` block? (Select THREE.)

- A) `description`
- B) `value`
- C) `sensitive`
- D) `depends_on`
- E) `hash_key`

**B5.** In a streaming service, which are good fits for DynamoDB? (Select TWO.)

- A) Each user's watch-later list
- B) Storing the actual movie files
- C) Metadata used for recommendations
- D) Hosting the website's HTML pages
- E) Encrypting video streams

**B6.** Which are true about Route 53 **private hosted zones**? (Select TWO.)

- A) You can use any domain name you want
- B) Names resolve only from the associated VPCs
- C) The domain must be registered with a registrar first
- D) You need one private hosted zone per VPC for the same domain
- E) Anyone on the internet can resolve them

**B7.** Which are Route 53 **health check** types? (Select THREE.)

- A) Endpoint
- B) Simple
- C) CloudWatch alarm
- D) Calculated
- E) Latency

**B8.** Which are true about **security groups**? (Select TWO.)

- A) They operate at the instance level
- B) They operate at the subnet level
- C) They're stateful
- D) By default they allow all inbound traffic
- E) They can't restrict traffic between instances in the same subnet

**B9.** Which are true about **EFS**? (Select TWO.)

- A) It uses NFS 4.0 and 4.1
- B) Many EC2 instances can read and write it at the same time
- C) It's block storage for a single instance
- D) A regional file system lives in one AZ only
- E) Its maximum file system size is 5 TB

**B10.** Which files or folders should normally be kept **out of Git** for an OpenTofu project, per the lab `.gitignore` and notes? (Select THREE.)

- A) `terraform.tfstate`
- B) `.terraform/`
- C) `main.tf`
- D) `.terraform.lock.hcl`
- E) `*.tfvars` files

---

## Part C — Short Answer (5 marks each)

**C1. The state file.** What is `terraform.tfstate`, what format is it in, and why does OpenTofu need it? What happens if you delete it, and give two reasons it shouldn't be committed to a public Git repo.

**C2. Locals and outputs.** Write HCL that (a) defines a local map of tags with `Name = "final-demo"` and `Project = "3640"`, (b) applies those tags to an `aws_instance` named `app`, and (c) outputs the instance's public IP and ID together as a map. Then explain in one sentence each why you'd use a local here and what the output is for.

**C3. Build a DynamoDB table in OpenTofu.** Write an `aws_dynamodb_table` resource for a table `Students` with partition key `StudentID` (String), on-demand billing, and a GSI `NameIndex` on `LastName` (String) that returns full items. Explain why `FirstName` is **not** declared as an `attribute`.

**C4. Explain the cloud-init.** In the ALB lab, explain what these lines do and why the page ends up showing each server's real IP:

```bash
TOKEN=$(curl -sS -X PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
PRIVATE_IP=$(curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" \
  "http://169.254.169.254/latest/meta-data/local-ipv4")
cat > /var/www/html/index.html <<EOF
<div class="ip">${PRIVATE_IP}</div>
EOF
```

**C5. Scaling choices.** A small company's single database server runs out of RAM at month-end, and its web tier of two servers slows to a crawl on Black Friday. For each problem, recommend vertical or horizontal scaling and the AWS feature(s) you'd use, and give one drawback of each choice.

**C6. Registration vs hosting.** A company registered `brand.ca` with another registrar years ago but wants Route 53 to host its DNS. Explain the difference between registration and DNS hosting, what kind of hosted zone they create, and what changes at the registrar. Then name the routing policy you'd use to send 10% of traffic to a new version of the site.

---

<details>
<summary><strong>Answer Key — Part A (click to expand)</strong></summary>

| Q | Ans | Why |
| - | --- | --- |
| A1 | **C** | Organizations with similar needs pooling infrastructure = **community cloud**. |
| A2 | **A** | Google Docs = **SaaS**; Vercel = PaaS; EC2 = IaaS. |
| A3 | **B** | The **credential report** is a CSV of users' security status. |
| A4 | **D** | Access keys have no MFA option and the secret is shown once. |
| A5 | **A** | Snapshot the EBS volume and create an **AMI** (My AMIs). |
| A6 | **C** | `#cloud-config` must be line 1 for YAML config. |
| A7 | **B** | A **public subnet** needs the `0.0.0.0/0 → IGW` route as well as a public IP. The default NACL allows all. |
| A8 | **D** | NACLs **can't** filter traffic between instances in the same subnet; security groups (instance level) can. |
| A9 | **B** | `PublicIpAddress` of the first instance, with `--output text` = a bare IP. |
| A10 | **C** | `-u` makes unset variables an error, and `-e` exits. |
| A11 | **A** | One Zone-IA = **99.5%** (Standard-IA = 99.9%, Standard = 99.99%). |
| A12 | **D** | Multi-Attach = **io2 Block Express**, **same AZ**, and the application must coordinate writes. |
| A13 | **C** | ELB routes **only to healthy targets**. |
| A14 | **B** | IMDS at link-local `169.254.169.254`. |
| A15 | **A** | Weighted round robin follows fixed rules; the others check server state (dynamic). |
| A16 | **D** | No additional fees for Auto Scaling. |
| A17 | **A** | `validate` catches errors before `plan`/`apply`. |
| A18 | **C** | A saved plan is applied as-is, with no re-print and no `yes` prompt. |
| A19 | **B** | The resource type label is defined by the provider. |
| A20 | **C** | `templatefile("${path.module}/cloud-init.yaml", { bucket_name = local.bucket_name })`. |
| A21 | **B** | Sensitive hides CLI output only; state keeps cleartext. |
| A22 | **A** | `module.<module name>.<output name>`. |
| A23 | **D** | With only a partition key, values must be unique; `put-item` with an existing key **replaces** that item. |
| A24 | **B** | Query = key condition (table or index); scan = whole table. |
| A25 | **C** | **CNAME** points a name at another name. (In Route 53, an **alias** record also works and is preferred for AWS targets.) |

</details>

<details>
<summary><strong>Answer Key — Part B (click to expand)</strong></summary>

| Q | Ans | Why |
| - | --- | --- |
| B1 | **A, B** | AZ balancing and health replacement are ASG features. It never exceeds **max**, the course lab had **no** load balancer, and groups can mix instance types. |
| B2 | **A, C** | NLB = layer 4, static IP. Path and header routing are ALB features. |
| B3 | **A, C** | `resource "type" "name"` and `data "type" "name"`. `output` and `provider` take one label; `locals` takes none. |
| B4 | **A, C, D** | `value` is **required**; `hash_key` belongs to DynamoDB tables. |
| B5 | **A, C** | Watchlists and metadata/recommendations are AWS-listed uses. Movie files belong in **S3**. |
| B6 | **A, B** | Private zones use any name (no registrar) and resolve only in associated VPCs; one zone can serve multiple VPCs. |
| B7 | **A, C, D** | Endpoint, CloudWatch alarm and Calculated. Simple and Latency are routing policies. |
| B8 | **A, C** | Instance level and stateful. Default inbound = **nothing**. The same-subnet limitation belongs to NACLs. |
| B9 | **A, B** | NFS 4.0/4.1, shared by many instances. EFS is file storage, regional = **multi-AZ**, and scales to **petabytes**. (5 TB is S3's max object size.) |
| B10 | **A, B, E** | The lab `.gitignore` ignores `*.tfstate*`, `.terraform/` and `*.tfvars`. `main.tf` is your code, and the **lock file is meant to be shared**. |

</details>

<details>
<summary><strong>Answer Key — Part C (click to expand)</strong></summary>

**C1 (5).** `terraform.tfstate` is a **JSON** document that **tracks which real resources OpenTofu manages** and their attributes (1). OpenTofu compares it with your configuration to work out what to create, change or destroy, which is how it stays idempotent (1). If you delete it, OpenTofu **forgets** the resources: they keep running and billing, and you may have to delete them by hand in the console (1). Don't commit it because (any two, 2): it can contain **secrets in cleartext** (including `sensitive` outputs); teammates editing local copies cause **conflicts and drift**; and it exposes your infrastructure's IDs and IPs publicly. (Next term: **remote backends**.)

**C2 (5).**

```hcl
locals {
  common_tags = {
    Name    = "final-demo"
    Project = "3640"
  }
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.debian.id
  instance_type = "t3.micro"
  tags          = local.common_tags
}

output "app_info" {
  description = "Public IP and ID of the app instance."
  value = {
    public_ip = aws_instance.app.public_ip
    id        = aws_instance.app.id
  }
}
```

Marks: correct `locals` block with a map (1), `tags = local.common_tags` (1), output with a map `value` and the right attributes (1). **Why a local** (1): the tags are reused and likely to change, so they're defined in one central place. **Why an output** (1): it prints the IP and ID after `apply` so a person or script can use them without opening the console.

**C3 (5).**

```hcl
resource "aws_dynamodb_table" "students" {
  name         = "Students"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "StudentID"

  attribute {
    name = "StudentID"
    type = "S"
  }

  attribute {
    name = "LastName"
    type = "S"
  }

  global_secondary_index {
    name            = "NameIndex"
    projection_type = "ALL"

    key_schema {
      attribute_name = "LastName"
      key_type       = "HASH"
    }
  }
}
```

Marks: `billing_mode = "PAY_PER_REQUEST"` (1), `hash_key = "StudentID"` (1), two `attribute` blocks with type `S` (1), the GSI with `projection_type = "ALL"` and `LastName` as HASH (1). (Older provider versions write the GSI key as `hash_key = "LastName"` instead of a `key_schema` block; either is accepted.) **Why not `FirstName`** (1): only attributes used as **table or index keys** are declared. Other attributes are written with each item, and DynamoDB is schemaless beyond the keys.

**C4 (5).**
- The first `curl` sends a **`PUT`** to the **instance metadata service** (link-local `169.254.169.254`) to get an **IMDSv2 session token**, valid for 21,600 s (6 h). `$( )` stores it in `TOKEN` (2).
- The second `curl` sends the token in the `X-aws-ec2-metadata-token` header and reads `meta-data/local-ipv4`, the instance's **private IP**, into `PRIVATE_IP` (1).
- `cat > … <<EOF` is a heredoc that writes `index.html`. Because **`EOF` is unquoted**, `${PRIVATE_IP}` is **expanded** to the real address (1).
- Each instance runs this at boot, so each page shows **its own** IP, and refreshing through the ALB shows them alternating (1).

**C5 (5).**
- **Database (month-end RAM):** **vertical** scaling — change to a bigger instance type with more RAM (1). Drawback: **hardware limits**, possible **downtime** to resize, and still a **single point of failure** (1).
- **Web tier (Black Friday):** **horizontal** scaling — an **Auto Scaling group** (launch template, min/desired/max, target tracking on CPU) behind an **Application Load Balancer**, spread across **multiple AZs** (2). Drawback: **more complex** to configure and manage, and the app must work across many servers (1).

**C6 (5).**
- **Registration** gives control of the name for a lease term (1–10 years) through a registrar. **DNS hosting** is running the authoritative servers that answer for the name. They're separate functions and can be different companies (2).
- Create a **public hosted zone** for `brand.ca` in Route 53 and recreate its records there (1).
- At the current registrar, change the domain's **name servers** to the four Route 53 name servers listed in the zone's **NS** record (1). (Optionally, transfer the registration to Route 53, which extends it by at least a year.)
- **Weighted** routing, e.g. weights 90 and 10 (1).

</details>

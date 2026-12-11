# CIT 3640 — Practice final, one week at a time

Do a week, score it, then decide. The real final is **1 hour, Fri Dec 11, 10:00–11:00, DTC 825, 40%**. It leans on **weeks 9–13**. Weeks 1–7 are still fair game. **Input variables are not on the exam** (week 11 optional reading), so they are not in here.

From **week 10 on**, questions are like the AWS CLI weeks: **what does this code do**, or **fill in the blanks**. You will not be asked to write a configuration that creates a security group or an EC2 instance. The week 10–13 questions below are already in that style.

Weeks 6 and 8 were review weeks. They have no new topics. If weeks 1–5 and 7 are solid, those two are solid.

Each week is **8 questions**. Mark it before you open the key.

| Score | What it means |
| ----- | ------------- |
| 7–8 | You have this week. Move on. |
| 5–6 | Shaky. Read that week's cram rows on the [week 14 page](week-14-final-exam-review.md), then redo the ones you missed. |
| 0–4 | You do not have this week. Open that week's study guide and do the knowledge check. |

## Scorecard

Fill this in as you go. Study the low weeks first, and do **9–13 before 1–7** if you run out of time.

| Week | Topic | Score / 8 | Action |
| ---- | ----- | --------- | ------ |
| 1 | Cloud fundamentals | | |
| 2 | IAM | | |
| 3 | EC2 and cloud-init | | |
| 4 | VPC | | |
| 5 | AWS CLI and Bash | | |
| 7 | S3, EBS, EFS | | |
| 9 | Load balancing and Auto Scaling | | |
| 10 | OpenTofu intro | | |
| 11 | Locals and outputs | | |
| 12 | DynamoDB | | |
| 13 | DNS and Route 53 | | |

The course README lists the last topics in a different order (10 DNS, 11 DynamoDB, 12 OpenTofu, 13 OpenTofu 2). This file follows the study-guide weeks. Match by **topic**, not by that README number.

---

## Week 1 — Cloud fundamentals

**1.** Which phrase is part of the NIST definition this course uses?

- A) You buy and own the servers
- B) On-demand network access to a shared pool of resources that can be rapidly provisioned and released
- C) Every customer gets dedicated hardware
- D) Software is always installed for you

**2.** A company runs payroll on its own servers and its public website on AWS. What is that?

- A) Private cloud
- B) Community cloud
- C) Hybrid cloud
- D) On-premises, which the notes treat as the same thing as private cloud

**3.** You rent an EC2 instance and you patch the OS yourself. Which service model is that?

- A) SaaS
- B) PaaS
- C) IaaS
- D) FaaS

**4.** In `us-west-2b`, what is `us-west-2`, what is `us-west-2b`, and what is the minimum number of those per region?

**5.** Your WSL prompt ends in `/mnt/c/Users/you/projects`. What is wrong for this course, and what command fixes it?

**6.** "New resources can be created quickly, so teams can experiment" is which of the four reasons in the week 1 notes?

- A) Cost
- B) Security
- C) Efficiency
- D) Flexibility

**7.** One web server in `us-west-2a` goes down because that data center loses power. Using only week 1, what do you change?

- A) Move the server to a private cloud
- B) Run copies in more than one Availability Zone in the same region
- C) Buy a bigger single server
- D) Put the server on `/mnt/c`

**8.** On-premises infrastructure is the same thing as a private cloud.

- A) True
- B) False. On-prem means you run your own local infrastructure. A private cloud does not have to be on-premises.

<details>
<summary>Week 1 answers</summary>

1. **B.**
2. **C.** On-prem plus public cloud is hybrid. On-prem by itself is not a private cloud.
3. **C.** You get the infrastructure and manage the OS. The notes say most AWS services are IaaS.
4. **Region; Availability Zone; at least three.**
5. You are on the **Windows** filesystem mounted into WSL, which causes permission errors. Run **`cd`** with no arguments.
6. **D.**
7. **B.**
8. **B.**

</details>

---

## Week 2 — IAM

**1.** Authentication answers which question?

- A) What are you allowed to touch?
- B) Who are you?
- C) Which region is the bucket in?
- D) Which AMI should boot?

**2.** Fifteen people need the same S3 permissions. What is the efficient way?

- A) Attach the policy to each user
- B) Share the root password
- C) Put them in a group and attach the policy to the group
- D) Give each person a role password

**3.** A program on EC2 must upload to one S3 bucket. What do you attach to the instance?

- A) The root access keys
- B) An IAM user's access keys in the app config
- C) An IAM role whose trusted entity is EC2, with a policy for only that bucket
- D) `AdministratorAccess` on the bucket's public ACL

**4.** Access keys used from a laptop: which facts are true?

- A) They support MFA, and the secret can be viewed any time
- B) No MFA, and the secret is shown only once
- C) They replace the SSH key for Debian login
- D) They are stored in `~/.ssh/known_hosts`

**5.** Which task can an IAM user with `AdministratorAccess` still not do, so the root user has to exist?

- A) Launch EC2
- B) Close the account
- C) Create an S3 bucket
- D) Attach a policy to a group

**6.** You SSH to this course's Debian instance. Which user name is correct?

- A) `ec2-user`
- B) `admin`
- C) `ubuntu`
- D) `root`

**7.** Root lockdown includes all of these except:

- A) MFA on root
- B) Delete root access keys
- C) Use root for daily admin work
- D) A strong random password, then an IAM admin user for everyday work

**8.** A role is a shared login that several people use with one password.

- A) True
- B) False. A role is permissions a trusted entity (a service, a federated user, or another account) assumes.

<details>
<summary>Week 2 answers</summary>

1. **B.** Authorization is "what are you allowed to do?"
2. **C.**
3. **C.** No long-lived keys on the instance. Least privilege: only the actions that bucket needs.
4. **B.**
5. **B.**
6. **B.** `ec2-user` is Amazon Linux.
7. **C.**
8. **B.**

</details>

---

## Week 3 — EC2 and cloud-init

**1.** Steady traffic all year, plus short spikes that must not be interrupted. Which pricing mix?

- A) Spot for the base, Reserved for the spikes
- B) Reserved for the base, On-Demand for the spikes
- C) Spot for everything
- D) Dedicated hosts for the spikes

**2.** Which statement about instance store is true?

- A) Data survives stop, and you can encrypt it with KMS
- B) It is faster because it is on the host, but it is ephemeral, cannot be encrypted, and cannot become an AMI
- C) It is shared by every instance in the region
- D) It is the boot disk you snapshot for an AMI

**3.** Spot instances are cheap because:

- A) You commit for 3 years
- B) AWS can reclaim them with about two minutes' notice
- C) They only run in one AZ
- D) They include a free Elastic IP

**4.** In the lab cloud-config, `permissions` for the HTML file must be written as:

- A) `0644` unquoted, so YAML keeps it as a number
- B) `"0644"` quoted
- C) `644` with no leading zero
- D) `rw-r--r--` as a word

**5.** You terminate an instance, launch another, and get the same public IP. SSH says `REMOTE HOST IDENTIFICATION HAS CHANGED`. What command clears the old key, and which file held it?

**6.** `curl http://<ip>` hangs until it times out. What is the first check?

- A) The HTML indentation inside cloud-init
- B) An inbound security-group rule for HTTP port 80
- C) Whether the AMI is Amazon Linux
- D) Whether the instance store was encrypted

**7.** `#cloud-config` must be:

- A) The last line of user data
- B) Line 1 of user data
- C) Inside `runcmd` only
- D) A comment AWS ignores

**8.** After boot, where do you look for cloud-init errors, and where is the page the lab writes?

<details>
<summary>Week 3 answers</summary>

1. **B.** Spot can be reclaimed, so it is wrong for the base and for spikes that cannot stop.
2. **B.**
3. **B.** Up to about 90% off.
4. **B.** `content: |` is the multi-line block, and the HTML under it must be indented the same way. Most failures are YAML indentation.
5. **`ssh-keygen -R <ip>`**. The old host key is in **`~/.ssh/known_hosts`**.
6. **B.** A timeout usually means the firewall dropped the packet. "Connection refused" would mean something is listening and rejected you.
7. **B.**
8. **`cloud-init status --long`**. The page is **`/var/www/html/index.html`**, owner **`web:web`**. User data is pasted under Launch instance → Advanced details → User data.

</details>

---

## Week 4 — VPC

**1.** Which CIDR can be a VPC?

- A) `10.0.0.0/15`
- B) `10.0.0.0/28`
- C) `10.0.0.0/29`
- D) `10.0.0.0/8`

**2.** Security groups and NACLs:

- A) Security groups are on the instance and stateful. NACLs are on the subnet.
- B) Both are on the instance and both are stateless
- C) Security groups are on the subnet. NACLs are on the instance
- D) The default security group allows all inbound. The default NACL denies all inbound

**3.** The subnet `10.0.1.0/24` has how many addresses in total, and how many can you assign to instances on AWS? A subnet spans how many AZs?

**4.** From the public instance you can ping the private instance, but SSH to `10.0.2.x` times out. Why, and what do you add?

**5.** Two things make `bcit-demo-sub-pb` a working public subnet. One thing keeps `bcit-demo-sub-pr` private. Name them.

**6.** `10.0.0.0/16` contains how many addresses?

- A) 256
- B) 4,096
- C) 65,536
- D) 59

**7.** Why can't you use `169.254.0.0/16` as a VPC CIDR?

- A) It is too small
- B) It is the link-local range
- C) It is only valid in `us-east-1`
- D) It is reserved for S3

**8.** The default VPC CIDR in this course's notes is:

- A) `10.0.0.0/16`
- B) `172.31.0.0/16`
- C) `192.168.0.0/24`
- D) `169.254.0.0/16`

<details>
<summary>Week 4 answers</summary>

1. **B.** Allowed VPC sizes are **/16 through /28**.
2. **A.** Default security group: deny inbound. Default NACL: allow. Return traffic for a security group is allowed because it is stateful.
3. **256 total, 251 usable** (AWS reserves 5). **One** AZ.
4. The VPC local route lets the ping through, but the private instance's security group allows **ICMP only**, not TCP 22. Add SSH from **`10.0.1.0/24`** (or the public instance's security group), not from `0.0.0.0/0`.
5. Public: main route table has **`0.0.0.0/0` → the internet gateway**, and **auto-assign public IPv4** is on. Private: `sub-pr` is associated with a route table that has **no** internet-gateway route.
6. **C.**
7. **B.** Same range as the instance metadata address `169.254.169.254`.
8. **B.**

</details>

---

## Week 5 — AWS CLI and Bash

**1.** Why does the course say not to install the AWS CLI from Debian's package manager?

- A) Package managers cannot install CLIs
- B) The packaged copy is often v1, or an old v2
- C) It only works as root
- D) It writes keys into the provider block

**2.** `aws login` set the region to `us-west-2`. Where is that saved?

- A) `~/.ssh/config`
- B) `~/.aws/config`
- C) The IAM user's console settings only
- D) `terraform.tfstate`

**3.** What does this print?

```bash
aws ec2 describe-key-pairs \
  --query 'KeyPairs | sort_by(@, &CreateTime) | [-1].KeyName' \
  --output text
```

- A) The oldest key pair's name
- B) The newest key pair's name
- C) Every key name, oldest first
- D) The key's private material

**4.** In `set -euo pipefail`, what do `-e`, `-u`, and `pipefail` do?

**5.** `vpc_id` is `vpc-123`. What is in the file after each command?

```bash
cat > out <<EOF
vpc_id=$vpc_id
EOF
```

```bash
cat > out <<'EOF'
vpc_id=$vpc_id
EOF
```

**6.** `debian_ami=$(aws ec2 describe-images ... --query 'sort_by(Images, &CreationDate)[-1].ImageId' --output text)` stores the ID because of:

- A) A quoted heredoc
- B) Command substitution
- C) `set -u`
- D) `&>/dev/null`

**7.** `if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null; then err "exists"; fi`

The `then` branch runs when:

- A) The key name is unset
- B) The describe command succeeds, meaning that key already exists
- C) The describe command fails
- D) `set -e` aborts the script before the `if`

**8.** `[0]` after `sort_by(@, &CreateTime)` is the newest item.

- A) True
- B) False. Sort is oldest to newest, so `[0]` is oldest and `[-1]` is newest.

<details>
<summary>Week 5 answers</summary>

1. **B.** Fedora 44 is the exception the notes mention.
2. **B.**
3. **B.**
4. **`-e`** exits when a command fails. **`-u`** errors on an unset variable. **`pipefail`** fails the pipeline if any command in it fails. A command used as an `if` test does not trigger `set -e`.
5. Unquoted `EOF` writes **`vpc_id=vpc-123`**. Quoted `'EOF'` writes **`vpc_id=$vpc_id`**.
6. **B.**
7. **B.** `&>/dev/null` throws away stdout and stderr. The `if` looks only at the exit code.
8. **B.**

</details>

---

## Week 7 — S3, EBS, EFS

**1.** Three instances in three AZs must read and write the same files at the same time. What do you use?

- A) One gp3 volume
- B) EFS
- C) Glacier Deep Archive
- D) io2 Multi-Attach

**2.** Which S3 class keeps data in a single Availability Zone?

- A) S3 Standard
- B) S3 Standard-IA
- C) S3 One Zone-IA
- D) S3 Glacier Instant Retrieval

**3.** S3 durability is how many nines, and what is the max size of one object?

- A) 9 nines, 1 TB
- B) 11 nines, 5 TB
- C) 5 nines, 5 GB
- D) 11 nines, 5 GB

**4.** X-rays older than 30 days are rarely opened, but a doctor must see one in milliseconds. Which class, and what moves them there?

- A) Glacier Deep Archive, moved by hand
- B) Glacier Instant Retrieval, moved by a lifecycle policy
- C) One Zone-IA, because medical data should live in one AZ
- D) EBS sc1

**5.** A PostgreSQL database on EC2 needs guaranteed high IOPS. Which volume?

- A) sc1
- B) st1
- C) gp3, which is the only choice for databases
- D) io1/io2 (Provisioned IOPS SSD)

**6.** "Bucket owner enforced" and "Block all public access" are whose job under the shared responsibility model?

- A) AWS, because they own the disks
- B) Yours. Security in the cloud
- C) The EFS mount target
- D) The NACL on the default VPC

**7.** EBS snapshots after the first one store:

- A) A full copy of the volume every time
- B) Only the blocks that changed
- C) The volume in one AZ only, with no copy
- D) The instance store

**8.** EFS uses which protocol, and the lab opens which port from the instance security group?

<details>
<summary>Week 7 answers</summary>

1. **B.** Regional EFS is NFS and spans AZs. Multi-Attach is same-AZ only, and the app must handle concurrent writes.
2. **C.** 99.5% availability. Express One Zone is also single-AZ, but it is not one of these options.
3. **B.** 99.999999999%, 5 TB.
4. **B.** Deep Archive is cheaper but retrieval is 12–48 hours.
5. **D.** gp3 tops out lower and is not the mission-critical choice in the notes. st1 is throughput HDD. sc1 is cold HDD.
6. **B.** Bucket owner enforced turns off ACLs so the account owns every object. Block public access stops a public bucket or object.
7. **B.** Incremental.
8. **NFS** (4.0 and 4.1), TCP **2049**. Mount point in the lab is **`/mnt/efs`**. EBS durability in the notes is an annual failure rate around 0.1–0.2%, not 11 nines.

</details>

---

## Week 9 — Load balancing and Auto Scaling

**1.** You add RAM to the one database server. What kind of scaling is that, and what is still true afterward?

- A) Horizontal. The server is no longer a single point of failure
- B) Vertical. Hardware has a ceiling, you may need downtime, and it is still one server
- C) Horizontal. You now need a load balancer
- D) Vertical. It removes the single point of failure

**2.** A game sends millions of UDP packets a second and clients need a fixed IP. Which load balancer?

- A) ALB
- B) NLB
- C) Gateway Load Balancer
- D) Classic, because it is the only one with a static IP

**3.** HTTP path and host rules for a web app. Which load balancer, and at which layer?

- A) NLB, layer 4
- B) ALB, layer 7
- C) Gateway Load Balancer, layer 3
- D) NLB, layer 7

**4.** Match the algorithm: fewest active connections; each server in turn; same client IP keeps the same server.

**5.** The lab Auto Scaling group is min ____, desired ____, max ____. You terminate one instance. What happens?

**6.** You try to delete the `launch-wizard` security group first and AWS refuses. What is the clean-up order?

**7.** In the ALB lab, the first request to `169.254.169.254` is a PUT. Why, and why does the heredoc write the real private IP instead of the text `${PRIVATE_IP}`?

**8.** Third-party firewall appliances in the traffic path use which load balancer?

- A) ALB
- B) NLB
- C) Gateway Load Balancer
- D) A weighted Route 53 record

<details>
<summary>Week 9 answers</summary>

1. **B.** Out = more boxes. Up = a bigger box.
2. **B.** ALB is HTTP/HTTPS and has no static IP.
3. **B.**
4. **Least connection** (dynamic). **Round robin** (static; the ALB default in the cram sheet). **IP hash**.
5. **2, 2, 3.** The group launches a replacement to get back to desired 2. The instance pattern comes from a **launch template**.
6. **Load balancer → target group → instances → security group.** The group is still in use.
7. **IMDSv2** needs a session token from `PUT /latest/api/token` before you can read `local-ipv4`. The heredoc delimiter is **unquoted**, so Bash expands the variable. `169.254.169.254` is link-local metadata, reachable only from the instance.
8. **C.**

</details>

---

## Week 10 — OpenTofu

**1.** You run `tofu apply` twice and change nothing. The second run:

- A) Creates a second copy of every resource
- B) Changes nothing, because the infrastructure already matches the configuration
- C) Destroys and recreates everything
- D) Errors because the resources exist

**2.** `tofu init` creates:

- A) `terraform.tfstate` and the backup
- B) `.terraform/` and `.terraform.lock.hcl`
- C) `main.tf` and `.env`
- D) `~/.aws/credentials`

**3.** `~> 6.0` allows which versions?

- A) 6.0 and above, including 7.0.0
- B) 6.0 up to but not including 7.0. 6.11.2 yes, 7.0.0 no
- C) Only exactly 6.0.0
- D) Any version

**4.** A `data` block and a `resource` block differ because:

- A) `data` creates and destroys the object. `resource` only reads it
- B) `data` reads something that already exists and is not destroyed with the config. `resource` creates and manages it
- C) They are the same
- D) `data` stores the state file

**5.** Where do this course's OpenTofu credentials go?

- A) Inside the `provider "aws"` block, then commit it
- B) `aws configure`, which writes `~/.aws/credentials`. Not in the provider block
- C) In `terraform.tfstate`, which you commit
- D) In the root user's access keys

**6.** Which file is committed, and which is not?

- A) Commit `terraform.tfstate`. Ignore `.terraform.lock.hcl`
- B) Commit `.terraform.lock.hcl`. Ignore `terraform.tfstate` and `.terraform/`
- C) Commit both
- D) Ignore both

**7.** An OpenTofu-created security group, before you add rules:

- A) Allows all outbound, like a console security group
- B) Has no egress rule until you add one
- C) Allows all inbound
- D) Cannot be attached to an instance

**8.** In `resource "aws_instance" "web"`, which label is fixed by the provider, and which one did you choose?

<details>
<summary>Week 10 answers</summary>

1. **B.** Declarative and idempotent. It compares config, state, and the real infrastructure.
2. **B.** `apply` creates the state files. A saved plan (`tofu apply saved.plan`) does not ask you to type `yes`.
3. **B.**
4. **B.**
5. **B.** Keys in the provider block, then a public git push, leak long-term `AdministratorAccess` credentials. Delete them and make new ones.
6. **B.**
7. **B.**
8. **`aws_instance`** is the type. **`web`** is the given name. You refer to it as `aws_instance.web.<attr>`. OpenTofu is a fork of Terraform. `tofu plan` changes nothing.

</details>

---

## Week 11 — Locals and outputs

Input variables are **not** on the exam. These questions stay on locals and outputs.

**1.** Which pair is correct?

- A) Block `local`, reference `locals.name`
- B) Block `locals`, reference `local.name`
- C) Block `locals`, reference `locals.name`
- D) Block `variable`, reference `local.name`

**2.** Output values show up on the command line after:

- A) `tofu init`
- B) `tofu plan`
- C) `tofu apply`
- D) `tofu validate`

**3.** An output has `sensitive = true`. What is protected, and what is not?

- A) Hidden on the CLI and removed from the state file
- B) Hidden on the CLI. Still stored in cleartext in the state file
- C) Encrypted in the state file and shown in the plan
- D) Hidden from `tofu apply` but shown by `tofu plan`

**4.** In the function analogy, variables, outputs, and locals correspond to:

- A) Return values, arguments, globals
- B) Arguments, return values, local variables
- C) Locals, arguments, return values
- D) Providers, resources, data sources

**5.** Five resources repeat the same three tags. You want one place to change `Project`. What do you use, and what is the risk of doing this everywhere?

**6.** A child module named `network` has an output named `vpc_id`. How do you read it from the parent?

- A) `local.network.vpc_id`
- B) `module.network.vpc_id`
- C) `output.network.vpc_id`
- D) `data.network.vpc_id`

**7.** Locals are visible to every module in the configuration.

- A) True
- B) False. A local is visible only in the same module.

**8.** `tofu plan` prints output values so you can check them before you apply.

- A) True
- B) False. Outputs render on apply. You can read them later from state.

<details>
<summary>Week 11 answers</summary>

1. **B.**
2. **C.**
3. **B.** The screen shows `(sensitive value)`. Anyone who can read the state can read the password.
4. **B.**
5. One map in a **`locals`** block, and every resource uses that local. Overusing locals hides the real values and makes the file harder to read. Use them for values that repeat and are likely to change.
6. **B.**
7. **B.**
8. **B.**

</details>

---

## Week 12 — DynamoDB

**1.** What do you provision?

- A) An EC2 database server
- B) A cluster of a chosen instance size
- C) Tables
- D) An EBS volume for the rows

**2.** The table has only a partition key. Which statement is true?

- A) Two items may share that key if their other attributes differ
- B) No two items may have the same partition-key value
- C) Every item must have the same attributes
- D) The key must be a number

**3.** DynamoDB feeds the partition key into a hash function to choose:

- A) The sort order
- B) Which partition stores the item
- C) The billing mode
- D) Whether the query is case sensitive

**4.** The lab key is `ComicID`. Search-by-series uses `SeriesIndex` because:

- A) A query on the table can filter any attribute
- B) You can query only by a key. The GSI lets you query by `Series`. Without it you would scan
- C) `SeriesIndex` is the sort key of the base table
- D) Scans are faster than queries

**5.** A query for `radiant black` returns nothing, but the comics are stored as `Radiant Black`. Why?

- A) The GSI is eventually consistent for an hour
- B) Queries are case sensitive
- C) `PAY_PER_REQUEST` disables queries
- D) The partition key must be a number

**6.** In OpenTofu, key attributes are typed:

- A) `string`, `number`, `binary`
- B) `S`, `N`, or `B`. HASH is the partition key. RANGE is the sort key
- C) `S` only
- D) Whatever attributes the first item happens to have

**7.** Spiky, unpredictable traffic. Which billing mode?

- A) `PROVISIONED`, because you cannot change it later
- B) `PAY_PER_REQUEST`
- C) A Reserved Instance
- D) Glacier Instant Retrieval

**8.** A streaming app has watch-later lists, the movie files, and recommendation metadata. What goes in DynamoDB, and what does not?

<details>
<summary>Week 12 answers</summary>

1. **C.** Serverless. You do not pick a database server.
2. **B.** Items may still have different attributes. With a sort key, the pair (partition, sort) must be unique.
3. **B.** The partition key is also called the hash key.
4. **B.**
5. **B.**
6. **B.** OpenTofu declares the key attributes only, not every attribute.
7. **B.** `PROVISIONED` is for predictable traffic. You can change the mode later.
8. **Watch-later lists and recommendation metadata: DynamoDB.** Movie files: **S3**. DynamoDB can store the S3 key. Items are small.

</details>

---

## Week 13 — DNS and Route 53

**1.** 20% of traffic to one instance and 80% to another. Which routing policy?

- A) Simple
- B) Failover
- C) Weighted
- D) Multivalue Answer

**2.** Names that only instances inside a VPC should resolve. What do you create?

- A) A public hosted zone
- B) A private hosted zone associated with that VPC
- C) A new 10-year registration and nothing else
- D) A geoproximity policy

**3.** Users should hit `us-west-2` normally and `eu-west-1` only if `us-west-2` fails. Which policy, and why not Simple?

**4.** Users in Europe should reach the European Region and users in the US the Oregon Region, based on where the DNS query comes from, for speed. Which policy?

- A) Geolocation
- B) Latency
- C) Failover
- D) Simple

**5.** "Only users in Canada" is which policy? "Closer by physical distance, and only inside Traffic Flow" is which policy?

**6.** Match the record type to the job: IPv4, IPv6, another hostname, mail, free text, the zone's name servers.

**7.** Registering a domain with Route 53 is a lease of how many years, and what does Route 53 create for you? How often can a health check run?

**8.** Simple routing will fail over when the endpoint health check goes red.

- A) True
- B) False. Simple routing does not use health checks.

<details>
<summary>Week 13 answers</summary>

1. **C.**
2. **B.** A public zone is resolvable on the internet. One private zone can be attached to several VPCs. Those VPCs need DNS hostnames, as in the week 4 lab.
3. **Failover**, primary `us-west-2`, secondary `eu-west-1`, plus an **endpoint** health check (HTTP, HTTPS, or TCP) on the primary. Simple has no health checks, so it would keep sending people to the dead Region.
4. **B.** Geolocation is "this country/continent," not "whichever Region is faster."
5. **Geolocation.** **Geoproximity** (Traffic Flow only).
6. **A** IPv4, **AAAA** IPv6, **CNAME** another hostname, **MX** mail, **TXT** text (SPF is the example), **NS** name servers. An **alias** record can point at an AWS resource such as an ALB DNS name. A plain A record is what you use for an Elastic IP.
7. **1 to 10 years.** It creates a **public** hosted zone. Health checks run every **10 or 30** seconds. Types: endpoint, CloudWatch alarm, calculated.
8. **B.** Multivalue answer returns healthy records in random order, and it does use health checks. Weighted splits by ratio.

</details>

---

## If you only have an hour

Do the scorecard weeks in this order: **9, 10, 12, 13, 11**, then **7, 5, 4**. Those are the ones the week 14 review treats as the core of the final, plus the earlier topics that keep showing up inside the later labs (Bash heredocs, security groups, S3).

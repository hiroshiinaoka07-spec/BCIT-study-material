# Week 10 — Infrastructure as Code with OpenTofu

> **Flipped material (`README.md`):** `what-is-opentofu.md`, `install-opentofu.md`, `opentofu-iam-user.md`, `opentofu-providers.md`, `opentofu-cli-commands.md`.
> **Lab:** [GitLab: lab-opentofu](https://gitlab.com/cit_3640/lab-opentofu) (your copy is in `Cloud-computing/lab-opentofu/`). EC2 + S3 website with a cat picture, submitted as a Sourcehut repo.
> **Theory-focused version:** code samples have been trimmed. The concepts are all here; the full code walkthrough is in the git history and the course notes.
>
> **Exam format (week 10 onward):** same style as the AWS CLI weeks. Expect **“what does the code below do?”** or, at most, **fill in the blanks**. You will **not** have to write a configuration that creates a security group or an EC2 instance.

## Learning Objectives

By the end of this week you should be able to:

1. **Define IaC, declarative and idempotent**, and explain why OpenTofu (a Terraform fork) uses those ideas.
2. **Explain how OpenTofu authenticates** to AWS with a dedicated IAM user's **access keys**, and which ways of supplying them are safe.
3. **Explain providers**, the registry, `.terraform/`, `.terraform.lock.hcl` and the `~>` version constraint.
4. **Describe the core workflow** — `init`, `fmt`, `validate`, `plan`, `apply`, `destroy` — and what each produces.
5. **Explain HCL's structure**: blocks (type + labels), arguments, `resource` vs `data` blocks, and how references create dependencies.
6. **Explain the state file** (`terraform.tfstate`), why it matters, and what a saved plan is.

---

## Key Concepts & Deep Dive

### 1. What OpenTofu is (`what-is-opentofu.md`)

- **OpenTofu** is an **Infrastructure as Code (IaC)** tool for provisioning infrastructure **in the cloud and on-premises**.
- It is a **fork of Terraform** (same HCL language, same file names like `terraform.tfstate`).
- You write **declarative**, **idempotent**, plain-text configuration files.
- It uses **providers** to talk to a huge number of platforms: you can create an EC2 instance on AWS **and order a pizza from Domino's**.

| Term | Course definition | In OpenTofu |
| ---- | ----------------- | ----------- |
| **Declarative** | Describe **what the end result looks like**, not the steps to get there | You declare the **desired state**; OpenTofu works out what changes make reality match |
| **Idempotent** | Doing it many times gives the **same end result**, without unintended extra changes | Re-running `apply` **doesn't keep creating duplicates** — "you won't end up with a million EC2 instances" |

**Why it matters in DevOps:** IaC is **predictable, repeatable, and easy to automate**. You can **version-control** infrastructure, run it through **CI/CD pipelines**, and re-apply it with confidence that it **converges** toward the defined state.

> **Contrast with Week 5:** a Bash + AWS CLI script is **imperative** (do step 1, then step 2). You had to *write* idempotency yourself (check whether a resource exists before creating it). OpenTofu gives you idempotency for free by comparing the desired state with the **state file**.

### 2. Installing OpenTofu (`install-opentofu.md`)

- The course uses **v1.13**. Distro packages may be older (Fedora's was **1.11**), so the notes use the **official install script**.
- ⚠️ **Inspect the script before you run it.** Never pipe an unknown script straight into a shell — it runs with your permissions and could do anything.
- The download is restricted to **HTTPS with TLS 1.2 or newer**, so the script can't be tampered with in transit.
- After installing, you confirm the version and can enable **tab autocompletion** for the `tofu` command.

### 3. A dedicated IAM user with access keys (`opentofu-iam-user.md`)

OpenTofu needs **programmatic** credentials. Instead of `aws login` (Week 5's short-term console session), you create a **new IAM user** just for OpenTofu.

- The user gets **no console access** — it exists only for the API.
- It's given the **`AdministratorAccess`** policy (fine for a student account; in an organization you'd use least privilege).
- An optional **tag** (e.g. `user=opentofu`) is overkill for one person but really helps in an organization.
- You create an **access key** for it. The **Access key** and **Secret access key** are **shown only once**, so you download the CSV, store the keys, then **delete the CSV**.

> Week 2 link: access keys are long-term credentials with **no MFA option**, and the secret is shown **only once**. AWS recommends alternatives (like IAM Identity Center) in organizations; for one student, keys are simpler and you don't have to log in each time.

**Three ways to give the keys to OpenTofu:**

| Method | Verdict |
| ------ | ------- |
| **Parameters in the `provider` block** | **Don't!** Keys end up in code and in Git |
| **Environment variables** (e.g. in a `.env` file you load into the shell) | Common in practice for local development |
| **Shared credentials files** `~/.aws/config` (region) and `~/.aws/credentials` (keys), set up with `aws configure` | **Used in class**. Also lets the **AWS CLI** use the same user |

> **Never commit `.env` or `~/.aws/credentials` to Git.** Leaked access keys are how accounts get hijacked (Week 2).

### 4. Providers and the registry (`opentofu-providers.md`)

- A **provider** is a **plugin** that lets OpenTofu work with a service. The AWS provider uses the **same API the AWS CLI uses**.
- Providers are **distributed separately** from OpenTofu, with their own release schedules, and must be **explicitly added** to each project (in a `terraform` → `required_providers` block, with a source and version).
- There are **thousands**. The **OpenTofu Registry** ([search.opentofu.org](https://search.opentofu.org/providers)) lists them, with good docs and examples. The course uses the **AWS provider** docs there.
- A `provider "aws"` block configures it — in class, just the **region** (`us-west-2`).
- Make a **new directory per project**; OpenTofu treats each directory as one configuration.

After `tofu init`, the project contains:

| Item | What it is |
| ---- | ---------- |
| `.terraform/` | The downloaded **provider plugin** |
| `.terraform.lock.hcl` | **Checksums** so a whole team uses the same provider version |

You generally **don't edit** either by hand. The lab `.gitignore` ignores `.terraform/` but **not** the lock file, so the lock file gets committed and shared.

#### The pessimistic version constraint `~>`

`~> 6.0` means **"6.0 or newer, but below 7.0"**. Only the **right-most** number given can increase.

| Constraint | Allows | Blocks |
| ---------- | ------ | ------ |
| `~> 6.0` | 6.0, 6.1, … 6.11.2 | 7.0 and up |
| `~> 6.11.0` | 6.11.0, 6.11.5 | 6.12 and up |

Why: **major versions** (6 → 7) are where **breaking changes** usually happen.

#### File names and conventions

- HCL = **HashiCorp Configuration Language**, used by Terraform, OpenTofu and other HashiCorp tools.
- Files end in **`.tf`** or **`.tofu`**. `.tofu` is by convention for modules and OpenTofu-specific code. Use **`.tf`** this term.
- **`main.tf` is only a convention.** `batmanspjs.tf` would work just as well — OpenTofu reads every `.tf` file in the directory.

### 5. The core commands (`opentofu-cli-commands.md`)

| Command | What it does | Artifacts |
| ------- | ------------ | --------- |
| `tofu init` | Initializes or updates a project; **installs providers** | `.terraform/`, `.terraform.lock.hcl` |
| `tofu fmt` | **Formats** your code ("so it isn't ugly") | Rewrites `.tf` files in place |
| `tofu validate` | **Checks the code** for errors before plan/apply | None |
| `tofu plan` | **Shows the changes** that will be made (nothing is changed) | None (unless saved to a file) |
| `tofu apply` | **Applies** the changes and **updates the state file**; asks you to type `yes` | `terraform.tfstate`, `terraform.tfstate.backup` |
| `tofu destroy` | **Destroys everything in the state file**; asks for `yes` | Empties the state |

**Typical flow:** `init` once (again only if the providers change) → `validate` as you work → `plan` → `apply` → `fmt` before pushing to Git → `destroy` when you're done.

**Saved plans:** `plan` can save its plan to a file, and `apply` can then apply **exactly that plan**. It doesn't print the plan again and **doesn't ask for `yes`**, because you already reviewed it.

**Checking that everything is gone:** after `destroy`, showing the state reports that the state file is empty — no resources are represented.

### 6. HCL structure

**Blocks** hold most of your code. A resource block has a **type**, **labels** and a **body**:

| Part | Example | Rule |
| ---- | ------- | ---- |
| **Block type** | `resource` | Says what kind of block it is |
| **Label 1 — resource type** | `aws_instance` | **Fixed by the provider**. You can't rename it to `my_instance` |
| **Label 2 — given name** | `example` | **Your choice**. Used to reference it elsewhere, e.g. `aws_instance.example.id` |
| **Body** | `{ … }` | Arguments and nested blocks |

The number of labels depends on the block type (`resource` and `data` take **2**, `provider` and `output` take **1**, `terraform` and `locals` take **0**).

- **Arguments** assign a value to a name (a key/value pair).
- **Comments:** `#` is idiomatic.
- **Encoding:** files must be **UTF-8**. **LF (Unix) line endings are idiomatic**, and `tofu fmt` may convert CRLF to LF.

### 7. `data` vs `resource` blocks

| | **`data` block** | **`resource` block** |
| - | --------------- | -------------------- |
| Purpose | **Reads/looks up** something that already exists | **Creates and manages** infrastructure |
| Example | Latest Debian AMI; the default VPC | An EC2 instance, a key pair, a security group |
| Reference prefix | `data.` | none |
| Destroyed by `tofu destroy`? | **No** (OpenTofu doesn't own it) | **Yes** |

The course example uses a `data` block to find the **most recent Debian 13 AMI** owned by Amazon, and the instance uses that AMI's ID. This is the OpenTofu version of the Week 5 "describe images, sort by date, take the newest" lookup.

### 8. The full Week 10 example (what each block does)

| Block | What it does |
| ----- | ------------ |
| `locals` | A named value (the tag name), reused across resources (more in Week 11) |
| `data "aws_vpc"` | Looks up the **default VPC** ID |
| `resource "aws_key_pair"` | Uploads your **public key** so you can SSH into the instance |
| `resource "aws_security_group"` | A new SG in the default VPC |
| `resource "aws_vpc_security_group_ingress_rule"` | Inbound **TCP 22** (SSH) from anywhere, attached to that SG |
| `resource "aws_instance"` | A Debian `t3.micro` using the SG, the key pair and the tag |
| `output` | Prints the instance's **public IP and DNS** after `apply` |

- You need a **local SSH key pair** first (same as Week 3); OpenTofu reads the public key file from your home directory.
- **References create dependencies.** Because the instance references the SG and key pair, OpenTofu creates them **first**, automatically. You don't list the order yourself.
- **Changing infrastructure:** you don't delete anything before editing. OpenTofu changes a resource **in place** if it can; otherwise it **destroys and re-creates** it. `tofu plan` tells you which.

### 9. The state file

- **`terraform.tfstate`** — a **JSON** document that **tracks which resources OpenTofu manages**. It's how OpenTofu knows what already exists, which is what makes it idempotent.
- **`terraform.tfstate.backup`** — the previous version.
- **Don't edit it by hand. Don't delete it.** If you lose it, OpenTofu forgets your resources, and you may have to **delete them by hand in the console**.
- It's **local** this term. Next term: **remote backends** and **TACOS** (Terraform Automation and Collaboration Software).
- The lab `.gitignore` ignores the state files — state can contain secrets and shouldn't go in Git.

### 10. The lab (`lab-opentofu`) — concepts

Goal: an EC2 nginx site that shows a **cat picture stored in a public S3 bucket**.

| Lab piece | Concept to know |
| --------- | --------------- |
| Starter code has **deliberate errors** | `tofu validate` finds them; **read the error messages**. Typical mistakes: misspelled block types, `local` vs `locals`, references to names that don't exist |
| A bucket-name local | **S3 bucket names are globally unique** (Week 7) |
| Public access block settings | Turning off "block public policy" lets a public **bucket policy** work, while ACLs stay blocked |
| Bucket policy | `Principal = "*"` with `s3:GetObject` means **anyone can read (only read) objects** |
| `depends_on` on the policy | An **explicit** dependency: the policy must wait until the public access block allows it |
| An **egress** rule | A security group made by OpenTofu has **no outbound rule** unless you add one. Without it the instance can't download nginx |
| cloud-init as a template | OpenTofu fills the bucket name into the cloud-init file, so the web page knows where the image is |
| Outputs | Public IP/DNS, bucket name, and the image URL |

> ⚠️ Console vs OpenTofu: a security group created in the **console** gets a default allow-all **outbound** rule (Week 4). One created by OpenTofu does **not**, so outbound must be added explicitly.

- The AWS CLI uses the **same credentials** (thanks to `aws configure`) to upload the image to the bucket.
- **Delete the object before `tofu destroy`.** AWS won't delete a **non-empty** bucket, so destroy would fail on the bucket.
- **Deliverables:** demo the working site; submit a Sourcehut repo with the code and short answers. The lab rule is **no AI tools** — work from the error messages, notes and docs.

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/what-is-opentofu.md` | IaC, fork of Terraform, **declarative** and **idempotent** definitions, why it matters for DevOps |
| `3640-f26/install-opentofu.md` | v1.13, inspect the install script first |
| `3640-f26/opentofu-iam-user.md` | API-only IAM user, `AdministratorAccess`, access keys shown once, three credential methods |
| `3640-f26/opentofu-providers.md` | What providers are, the registry, `tofu init` artifacts, `~>` |
| `3640-f26/opentofu-cli-commands.md` | The six commands, HCL blocks/labels/arguments, `data` vs `resource`, state file, saved plans |
| `lab-opentofu/` | Starter code with errors and TODOs, cloud-init template, short answers |

---

## Practical Takeaways — Why This Matters

- **OpenTofu replaces the long Week 5 scripts.** One configuration declares the key pair, SG, rules and instance, and OpenTofu figures out the order from references.
- **`plan` is your safety net.** It shows exactly what will be created, changed or **destroyed** before anything happens. In teams, plans are reviewed like code.
- **Guard the state file.** Losing it means OpenTofu forgets what it built. Committing it can leak secrets. Next term's remote backends solve both problems.
- **Credentials never go in code.** Use `~/.aws/credentials` or environment variables, and keep `.env` out of Git.
- **Always `tofu destroy`.** Infrastructure you forget about keeps billing you.

---

## Knowledge Check

**Q1 (Multiple choice).** You run `tofu apply` twice in a row on the same configuration without changing anything. Because OpenTofu is **idempotent**, what happens on the second run?

- A) A second copy of every resource is created
- B) Nothing changes — the infrastructure already matches the configuration
- C) Everything is destroyed and re-created
- D) OpenTofu errors because the resources already exist

**Q2 (Multiple choice).** Which files or directories does `tofu init` create?

- A) `terraform.tfstate` and `terraform.tfstate.backup`
- B) `.terraform/` and `.terraform.lock.hcl`
- C) `main.tf` and `.env`
- D) `~/.aws/config` and `~/.aws/credentials`

**Q3 (Fill in the blank).** A resource block has two labels. The first is the ________ , which is fixed by the ________ and can't be renamed. The second is the ________ , which you choose and use to reference the resource elsewhere.

**Q4 (Short answer).** What does the version constraint `~> 6.0` allow? Would it install 6.11.2? 7.0.0? Why does the course use it?

**Q5 (Scenario).** A classmate puts their access key and secret key directly in the `provider "aws"` block and pushes the project to a public Git repo. List what's wrong and what they should have done instead.

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — B).** Idempotent means repeated applies converge on the same result. OpenTofu compares the configuration to the **state file** and real infrastructure, finds no differences, and reports no changes.

**Q2 — B).** `init` downloads the provider into `.terraform/` and writes checksums to `.terraform.lock.hcl`. The state files are created by `apply`.

**Q3** — **resource type**; **provider**; **given name** (local name).

**Q4** — The **pessimistic constraint**: version **6.0 or higher but below 7.0**. 6.11.2 is allowed; 7.0.0 is not. Major-version jumps are where **breaking changes** usually happen, so this gets bug fixes and features without surprise breakage.

**Q5** — Keys in the provider block are the method the notes say **never** to use, and pushing them publicly **leaks** long-term credentials with `AdministratorAccess`. They should **deactivate and delete the keys immediately**, create new ones, and store them with `aws configure` (shared credentials files, the class method) or as environment variables in a file that is **not committed**. Long-term keys have no MFA and the secret is only shown once, so treat them like a password.

</details>

---

## Multiple-Choice Quiz (15 Questions)

One correct answer per question. Try all 15 before opening the key.

**1.** OpenTofu is a fork of which tool?

- A) Ansible
- B) CloudFormation
- C) Terraform
- D) Pulumi

**2.** Which statement best describes **declarative** configuration?

- A) You list each command to run, in order
- B) You describe the end result you want, and the tool works out the steps
- C) You click through the console and record the steps
- D) You write Bash scripts that check whether each resource exists

**3.** Which command shows the changes OpenTofu **would** make, without changing anything?

- A) `tofu apply`
- B) `tofu validate`
- C) `tofu fmt`
- D) `tofu plan`

**4.** Which command deletes **all** of the infrastructure tracked in the state file?

- A) `tofu destroy`
- B) `tofu delete`
- C) Deleting `terraform.tfstate`
- D) `tofu init -destroy`

**5.** What is the purpose of `.terraform.lock.hcl`?

- A) It stores your AWS access keys
- B) It stores cryptographic checksums so everyone on a team uses the same provider version
- C) It records every resource OpenTofu manages
- D) It locks the state so only one person can run `apply`

**6.** Which method of giving AWS credentials to OpenTofu does the course say **never** to use?

- A) Shared credentials files in `~/.aws/`
- B) Environment variables in a `.env` file
- C) Putting the keys as parameters in the `provider` block
- D) `aws configure`

**7.** Which file does OpenTofu use to track the resources it manages?

- A) `main.tf`
- B) `.terraform.lock.hcl`
- C) `~/.aws/config`
- D) `terraform.tfstate`

**8.** You save a plan to a file and then apply that saved plan. What's different from a normal `apply`?

- A) Nothing — it still prints the plan and asks for `yes`
- B) The saved plan is applied without printing the plan again or asking for `yes`
- C) The plan is applied to a different AWS region
- D) The resources are only simulated

**9.** In the course example, what does the `data "aws_ami"` block do?

- A) Creates a new Debian AMI
- B) Uploads a Debian image to S3
- C) Looks up the most recent Debian 13 AMI so a resource can use its ID
- D) Deletes old Debian AMIs

**10.** What happens to things looked up with a `data` block when you run `tofu destroy`?

- A) They're destroyed along with everything else
- B) Nothing — OpenTofu only reads them; it doesn't own or delete them
- C) They're moved into the state file as resources
- D) OpenTofu asks you whether to delete them

**11.** Why does an OpenTofu-created security group in the lab need an explicit **egress** rule?

- A) Egress rules are required for SSH to work
- B) Unlike a console-created SG, it has no default outbound rule, so the instance couldn't download packages
- C) AWS blocks all inbound traffic without an egress rule
- D) It doesn't — OpenTofu adds one automatically

**12.** How does OpenTofu decide the order in which to create resources?

- A) Top to bottom in `main.tf`
- B) Alphabetically by resource name
- C) From the references between resources — anything referenced is created first
- D) You must number each resource

**13.** When creating the OpenTofu IAM user, why don't you give it console access?

- A) The user only needs programmatic access with access keys
- B) Console access costs extra
- C) `AdministratorAccess` doesn't work with console users
- D) Console users can't have tags

**14.** Your configuration file is saved as `batmanspjs.tf`. What happens when you run `tofu plan`?

- A) Error — the file must be named `main.tf`
- B) It works — `main.tf` is only a naming convention
- C) It only works if you rename the provider
- D) OpenTofu ignores the file

**15.** You change the instance type in an `aws_instance` resource and run `tofu plan`. What does OpenTofu do?

- A) Creates a second instance alongside the old one
- B) Shows an update in place if possible, or a destroy-and-recreate if the change requires it
- C) Refuses until you delete the old instance in the console
- D) Ignores the change because the instance already exists

<details>
<summary><strong>Multiple-Choice Answer Key (click to expand)</strong></summary>

1. **C.** The notes say OpenTofu **is a fork of Terraform**, which is why the files are still called `terraform.tfstate` and `.terraform/`.
2. **B.** Declarative means describing the desired end result. Option A describes imperative scripting like Week 5's Bash.
3. **D.** `plan` shows the changes. `apply` makes them, `validate` checks syntax and `fmt` formats.
4. **A.** `tofu destroy` removes everything in the state file. Deleting the state file (option C) just makes OpenTofu *forget* resources that still exist and still cost money.
5. **B.** The lock file holds checksums for the provider versions. State (option C) is `terraform.tfstate`.
6. **C.** Keys in the provider block end up in code and Git. The class uses shared credentials files via `aws configure`.
7. **D.** `terraform.tfstate` is the JSON file that tracks managed resources.
8. **B.** You already reviewed the saved plan, so applying it doesn't print it again or prompt for `yes`.
9. **C.** A `data` block **reads** existing information. It doesn't create anything.
10. **B.** Data sources are read-only lookups of things OpenTofu doesn't manage, so destroy leaves them alone.
11. **B.** Console SGs get a default allow-all outbound rule; OpenTofu SGs don't, so outbound traffic must be allowed explicitly.
12. **C.** References create an implicit dependency graph; OpenTofu builds referenced resources first.
13. **A.** This user exists only so OpenTofu (and the CLI) can authenticate with **access keys**.
14. **B.** OpenTofu loads every `.tf` file in the directory; `main.tf` is a convention.
15. **B.** OpenTofu updates in place when it can, otherwise it destroys and re-creates the resource. Either way you don't delete anything first.

</details>

---

## Important Paths to Remember

### Credentials and install

| Path | What it is |
| ---- | ---------- |
| `~/.aws/config` | Holds the **region** (`us-west-2`), written by `aws configure` |
| `~/.aws/credentials` | Holds the OpenTofu user's **access key and secret key**, written by `aws configure`. Shared by OpenTofu **and** the AWS CLI. Never commit |
| `~/.aws` (old contents) | Removed first (`rm -rf ~/.aws`) to clear the Week 5 `aws login` setup |
| `.env` (project root) | Alternative: `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` environment variables. Never commit |
| `/opt/opentofu/tofu` | Where the standalone install puts the `tofu` binary |
| `~/.bashrc` | `tofu -install-autocomplete` adds the tab-completion line here |

### Inside an OpenTofu project

| Path | Created by | Commit to Git? | What it is |
| ---- | ---------- | -------------- | ---------- |
| `~/Projects/OpenTofu/wk10/` | You | — | One directory **per project** (the root module) |
| `main.tf` (any `*.tf`) | You | ✅ Yes | Your configuration — OpenTofu reads **every** `.tf` file in the directory |
| `.terraform/` | `tofu init` | ❌ No (gitignored) | Downloaded **provider plugins** |
| `.terraform.lock.hcl` | `tofu init` | ✅ Yes | Provider **checksums** so the team uses the same versions |
| `terraform.tfstate` | `tofu apply` | ❌ No (gitignored) | **Where OpenTofu records what it manages** — the changes it made live here |
| `terraform.tfstate.backup` | `tofu apply` | ❌ No | The **previous** state |
| `aws-plan` (any name) | `tofu plan -out=…` | — | A **saved plan**; applying it skips the `yes` prompt |
| `~/.ssh/aws.pub` | You (Week 3) | — | Public key read into the `aws_key_pair` resource |

### Lab repo layout (`lab-opentofu`)

| Path | What it is |
| ---- | ---------- |
| `opentofu/main.tf` | The configuration you fix and complete |
| `opentofu/short-answers.md` | Your short answers |
| `cloud-init.yaml` (in the module folder, `path.module`) | Template that gets the bucket name filled in |
| `README.md`, `.gitignore` | Required in the submitted Sourcehut repo |
| `s3://<bucket>/cat.webp` | Where the AWS CLI uploads the image (delete it before `tofu destroy`) |
| `https://<bucket>.s3.us-west-2.amazonaws.com/cat.webp` | The public image URL shown in the outputs |

### Reference paths in HCL

| Reference | Points to |
| --------- | --------- |
| `aws_instance.web.public_ip` | An attribute of a **resource** (`<type>.<name>.<attribute>`) |
| `data.aws_ami.debian.id` | An attribute of a **data source** (`data.<type>.<name>.<attribute>`) |
| `local.tag_name` | A **local value** |

### AWS console paths

| Console path | What you do there |
| ------------ | ----------------- |
| IAM → **Users → Create user** | The OpenTofu user (e.g. `kim-tofu`), **no** console access |
| Create user → **Attach policies directly** | `AdministratorAccess` |
| The user → **Security credentials → Create access key → Command Line Interface** | Generate the keys (shown **once** — download the CSV, then delete it) |
| [search.opentofu.org](https://search.opentofu.org/providers) | The OpenTofu **Registry** — AWS provider docs |


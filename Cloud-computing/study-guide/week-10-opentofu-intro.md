# Week 10 — Infrastructure as Code with OpenTofu

> **Flipped material (`README.md`):** `what-is-opentofu.md`, `install-opentofu.md`, `opentofu-iam-user.md`, `opentofu-providers.md`, `opentofu-cli-commands.md`.
> **Lab:** [GitLab: lab-opentofu](https://gitlab.com/cit_3640/lab-opentofu) (your copy is in `Cloud-computing/lab-opentofu/`). EC2 + S3 website with a cat picture, submitted as a Sourcehut repo.

## Learning Objectives

By the end of this week you should be able to:

1. **Define IaC, declarative and idempotent**, and explain why OpenTofu (a Terraform fork) uses those ideas.
2. **Install OpenTofu v1.13** and **authenticate it** with a dedicated IAM user's **access keys** through the shared credentials files.
3. **Explain providers**, the registry, `.terraform/`, `.terraform.lock.hcl` and the `~>` version constraint.
4. **Use the core workflow** — `init`, `fmt`, `validate`, `plan`, `apply`, `destroy` — and say what each produces.
5. **Read and write HCL**: blocks (type + labels), arguments, comments, `resource` vs `data` blocks, references, and the `file()` / `pathexpand()` functions.
6. **Explain the state file** (`terraform.tfstate`), why it matters, and what `tofu plan -out` does.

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

> **Contrast with Week 5:** a Bash + AWS CLI script is **imperative** (do step 1, then step 2). You had to *write* idempotency yourself (`if aws ec2 describe-key-pairs … then err "already exists"`). OpenTofu gives you idempotency for free by comparing the desired state with the **state file**.

### 2. Installing OpenTofu (`install-opentofu.md`)

- The course uses **v1.13**. Distro packages may be older (Fedora's was **1.11**), so the notes use the **official install script**.
- ⚠️ **Inspect the script before you run it.** Never pipe an unknown script straight into a shell.

```bash
# Download the installer script
curl --proto '=https' --tlsv1.2 -fsSL https://get.opentofu.org/install-opentofu.sh -o install-opentofu.sh
chmod u+x install-opentofu.sh       # give it execute permission
# ...inspect the script...
./install-opentofu.sh --install-method deb                          # Debian / Ubuntu / Mint
./install-opentofu.sh --skip-verify --install-method standalone     # Fedora (tested by instructor)
rm install-opentofu.sh

tofu --version                      # confirm v1.13
tofu -install-autocomplete          # adds: complete -C /opt/opentofu/tofu tofu  to ~/.bashrc
```

| Flag | Meaning |
| ---- | ------- |
| `--proto '=https'` | Only allow HTTPS |
| `--tlsv1.2` | Require TLS 1.2 or newer |
| `-fsSL` | Fail on HTTP errors, silent, show errors, follow redirects |
| `-o file` | Save to a file instead of printing |

### 3. A dedicated IAM user with access keys (`opentofu-iam-user.md`)

OpenTofu needs **programmatic** credentials. Instead of `aws login` (Week 5's short-term console session), you create a **new IAM user** just for OpenTofu.

1. IAM → **Users** → **Create user**. Name it something like **`kim-tofu`**.
2. **Don't** tick *Provide user access to the AWS Management Console* (this user is for the API only).
3. **Attach policies directly** → **`AdministratorAccess`**.
4. Optional tag, e.g. **`user=opentofu`** (overkill for one person, but tags really help in an organization).
5. Open the user → **Security credentials** → **Create access key** → **Command Line Interface** → confirm the recommended alternatives warning.
6. You get an **Access key** and a **Secret access key**. They're **shown only once**, so **download the CSV**.

> Week 2 link: access keys are long-term credentials with **no MFA option**, and the secret is shown **only once**. AWS recommends alternatives (like IAM Identity Center) in organizations; for one student, keys are simpler and you don't have to log in each time.

**Three ways to give the keys to OpenTofu:**

| Method | Verdict |
| ------ | ------- |
| **Parameters in the `provider` block** | **Don't!** Keys end up in code and in Git |
| **Environment variables** in a `.env` file you `source` | Common in practice for local development |
| **Shared credentials files** `~/.aws/config` and `~/.aws/credentials` | **Used in class**. Also lets the **AWS CLI** use the same user |

Environment-variable method (for reference):

```bash
# .env in the project root
export AWS_ACCESS_KEY_ID="your-access-key-id"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
```

```bash
source .env
```

Shared-credentials method (class method):

```bash
rm -rf ~/.aws        # remove the old aws login config/credentials
aws configure
# AWS Access Key ID [None]: your-access-key-id
# AWS Secret Access Key [None]: your-secret-access-key
# Default region name [None]: us-west-2
# Default output format [None]:          (leave blank)
```

Check `~/.aws/config` (region) and `~/.aws/credentials` (keys), then **delete the CSV** so the keys aren't stored in plain text in two places.

> **Never commit `.env` or `~/.aws/credentials` to Git.** Leaked access keys are how accounts get hijacked (Week 2).

### 4. Providers and the registry (`opentofu-providers.md`)

- A **provider** is a **plugin** that lets OpenTofu work with a service. The AWS provider uses the **same API the AWS CLI uses**.
- Providers are **distributed separately** from OpenTofu, with their own release schedules, and must be **explicitly added** to each project.
- There are **thousands**. The **OpenTofu Registry** ([search.opentofu.org](https://search.opentofu.org/providers)) lists them, with good docs and examples. The course uses the **AWS provider** docs there.

The first project:

```bash
mkdir -p ~/Projects/OpenTofu/wk10   # really do make a new directory per project
cd ~/Projects/OpenTofu/wk10
```

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
  region = "us-west-2"
}
```

```bash
tofu init
```

After `init`:

```
wk10/
  .terraform/             # the provider plugin is downloaded here
  .terraform.lock.hcl     # checksums so a whole team uses the same provider version
  main.tf
```

You generally **don't edit** `.terraform/` or `.terraform.lock.hcl` by hand. (The lab `.gitignore` ignores `.terraform/` but **not** the lock file, so the lock file gets committed and shared.)

#### The pessimistic version constraint `~>`

`version = "~> 6.0"` means **"6.0 or newer, but below 7.0"**. Only the **right-most** number given can increase.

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
| `tofu plan` | **Shows the changes** that will be made (nothing is changed) | None (unless `-out`) |
| `tofu apply` | **Applies** the changes and **updates the state file**; asks you to type `yes` | `terraform.tfstate`, `terraform.tfstate.backup` |
| `tofu destroy` | **Destroys everything in the state file**; asks for `yes` | Empties the state |

Help: `tofu -help` and `tofu <subcommand> -help` (e.g. `tofu plan -help`).

**Typical flow:**

```bash
tofu init        # once, after adding the terraform/required_providers block (again only if it changes)
tofu validate    # as you work
tofu plan
tofu apply
tofu fmt         # before pushing to Git
tofu destroy     # when you're done
```

**Saved plans:**

```bash
tofu plan -out=aws-plan    # save the plan to a file
tofu apply "aws-plan"      # apply exactly that plan — no plan printout and NO "yes" prompt
```

You skip the prompt because you already reviewed the plan.

**Check that everything is gone:**

```bash
tofu show -state
# The state file is empty. No resources are represented.
```

### 6. HCL syntax

**Blocks** hold most of your code:

```hcl
resource "aws_instance" "example" {
  ami = "abc123"
}
```

| Part | Example | Rule |
| ---- | ------- | ---- |
| **Block type** | `resource` | Says what kind of block it is |
| **Label 1 — resource type** | `"aws_instance"` | **Fixed by the provider**. You can't rename it to `"my_instance"` |
| **Label 2 — given name** | `"example"` | **Your choice**. Used to reference it elsewhere: `aws_instance.example.id` |
| **Body** | `{ … }` | Arguments and nested blocks |

The number of labels depends on the block type (`resource` and `data` take **2**, `provider` and `output` take **1**, `terraform` and `locals` take **0**).

**Arguments** assign a value to a name (a key/value pair): `image_id = "abc123"`.

**Comments:** `#` (idiomatic) or `//` for one line; `/* … */` for multiple lines.

**Encoding:** files must be **UTF-8**. LF or CRLF line endings both work, but **LF (Unix) is idiomatic**, and `tofu fmt` may convert CRLF to LF.

### 7. `data` vs `resource` blocks

| | **`data` block** | **`resource` block** |
| - | --------------- | -------------------- |
| Purpose | **Reads/looks up** something that already exists | **Creates and manages** infrastructure |
| Example | Latest Debian AMI; the default VPC | An EC2 instance, a key pair, a security group |
| Reference | `data.aws_ami.debian.id` | `aws_instance.web.public_ip` |
| Destroyed by `tofu destroy`? | **No** (OpenTofu doesn't own it) | **Yes** |

```hcl
# get the most recent debian AMI
data "aws_ami" "debian" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["debian-13-amd64-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_instance" "web" {
  ami           = data.aws_ami.debian.id   # use the AMI ID the data block found
  instance_type = "t3.micro"

  tags = {
    Name = "HelloWorld"
  }
}
```

This is the OpenTofu version of the Week 5 `describe-images … sort_by(…)[-1]` lookup.

### 8. The full Week 10 example (what each block does)

| Block | What it does |
| ----- | ------------ |
| `locals { tag_name = "lab_week_10" }` | A named value, used as `local.tag_name` (more in Week 11) |
| `data "aws_vpc" "default" { default = true }` | Looks up the **default VPC** ID |
| `resource "aws_key_pair" "ssh-key"` | Uploads your public key as **`bcitkey2`**, using `file(pathexpand("~/.ssh/aws.pub"))` |
| `resource "aws_security_group" "allow_ssh"` | A new SG in the default VPC (`vpc_id = data.aws_vpc.default.id`) |
| `resource "aws_vpc_security_group_ingress_rule" "allow_ssh"` | Inbound **TCP 22** from `0.0.0.0/0`, attached with `security_group_id = aws_security_group.allow_ssh.id` |
| `resource "aws_instance" "web"` | Debian `t3.micro` using the SG (`vpc_security_group_ids = [ … ]`), the key (`key_name = aws_key_pair.ssh-key.key_name`) and the tag |
| `output "instance_ip_addr"` | Prints the instance's **public IP and DNS** after `apply` |

Functions used:

- **`pathexpand("~/.ssh/aws.pub")`** turns `~` into your home directory path.
- **`file(path)`** reads the file's contents as a string (here, the public key).

You need a local key pair first: `ssh-keygen -f ~/.ssh/aws -C "aws lab key"` (same as Week 3).

**References create dependencies.** Because the instance references the SG and key pair, OpenTofu creates them **first**, automatically. You don't list the order yourself.

**Changing infrastructure:** you don't delete anything before editing. OpenTofu changes a resource **in place** if it can; otherwise it **destroys and re-creates** it. `tofu plan` tells you which.

### 9. The state file

- **`terraform.tfstate`** — a **JSON** document that **tracks which resources OpenTofu manages**. It's how OpenTofu knows what already exists, which is what makes it idempotent.
- **`terraform.tfstate.backup`** — the previous version.
- **Don't edit it by hand. Don't delete it.** If you lose it, OpenTofu forgets your resources, and you may have to **delete them by hand in the console**.
- It's **local** this term. Next term: **remote backends** and **TACOS** (Terraform Automation and Collaboration Software).
- The lab `.gitignore` ignores `*.tfstate*` — state can contain secrets and shouldn't go in Git.

### 10. The lab (`lab-opentofu`)

Goal: an EC2 nginx site that shows a **cat picture stored in a public S3 bucket**.

What's in the starter code:

| Piece | Idea to know |
| ----- | ------------ |
| `main.tf` has **deliberate errors** | Run `tofu validate`, **read the error messages**, fix, repeat. Typical HCL errors: misspelled block types or arguments, `local` vs `locals`, references to names that don't exist |
| TODO: a `bucket_name` local | **S3 bucket names are globally unique** (Week 7) |
| TODO: `aws_s3_bucket` labelled `website_images` | Other blocks already reference `aws_s3_bucket.website_images`, so the name must match |
| `aws_s3_bucket_public_access_block` | `block_public_policy = false` and `restrict_public_buckets = false` let a public **bucket policy** work; ACLs stay blocked |
| `aws_s3_bucket_policy` with `jsonencode({…})` | `Principal = "*"`, `Action = s3:GetObject`, `Resource = "${…arn}/*"` means **anyone can read (only read) objects** |
| `depends_on = [ …public_access_block ]` | An **explicit** dependency: the policy must wait until the public access block allows it |
| TODO: an **egress** rule | A security group made by OpenTofu has **no outbound rule** unless you add one. Without it the instance can't download nginx. `ip_protocol = "-1"` means **all protocols** |
| `user_data = templatefile("${path.module}/cloud-init.yaml", { bucket_name = local.bucket_name })` | **`templatefile()`** reads the cloud-init file and fills in `${bucket_name}` |
| Outputs | Public IP/DNS, bucket name, and the image URL `https://<bucket>.s3.us-west-2.amazonaws.com/cat.webp` |

> ⚠️ Console vs OpenTofu: a security group created in the **console** gets a default allow-all **outbound** rule (Week 4). The `aws_security_group` resource in this lab has **no inline rules**, so outbound must be added with `aws_vpc_security_group_egress_rule`.

The lab also uses the AWS CLI with the **same credentials** (thanks to `aws configure`):

```bash
aws s3 cp cat.webp s3://BUCKET-NAME/cat.webp   # upload
aws s3 rm s3://BUCKET-NAME/cat.webp            # delete before tofu destroy
```

> Why delete the object first? AWS won't delete a **non-empty** bucket, so `tofu destroy` would fail on the bucket.

**Deliverables:** demo the working site; submit a Sourcehut repo with `README.md`, the provided `.gitignore`, and `opentofu/main.tf` + `opentofu/short-answers.md`. The lab rule is **no AI tools** — work from the error messages, notes and docs.

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/what-is-opentofu.md` | IaC, fork of Terraform, **declarative** and **idempotent** definitions, why it matters for DevOps |
| `3640-f26/install-opentofu.md` | v1.13, install script flags, inspect the script, `tofu --version`, `tofu -install-autocomplete` |
| `3640-f26/opentofu-iam-user.md` | API-only IAM user, `AdministratorAccess`, access keys shown once, three credential methods, `aws configure` |
| `3640-f26/opentofu-providers.md` | What providers are, the registry, the first `main.tf`, `tofu init` artifacts, `~>` |
| `3640-f26/opentofu-cli-commands.md` | The six commands, HCL blocks/labels/arguments/comments, `data` vs `resource`, the full example, state file, `plan -out`, `tofu show -state` |
| `lab-opentofu/` | Starter `main.tf` with errors and TODOs, `cloud-init.yaml` template, `short-answers.md` |

---

## Practical Takeaways — Why This Matters

- **OpenTofu replaces the long Week 5 scripts.** One `main.tf` declares the key pair, SG, rules and instance, and OpenTofu figures out the order from references.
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

**Q3 (Fill in the blank).** In `resource "aws_instance" "web" { … }`, `resource` is the block ________ , `"aws_instance"` is the ________ (which you can't change), and `"web"` is the ________ you use to reference it, as in `aws_instance.web.________` for its public IP.

**Q4 (Code reading).** What does `version = "~> 6.0"` allow? Would it install 6.11.2? 7.0.0? Why does the course use it?

**Q5 (Scenario).** A classmate puts their access key and secret key directly in the `provider "aws"` block and pushes the project to a public Git repo. List what's wrong and what they should have done instead.

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — B).** Idempotent means repeated applies converge on the same result. OpenTofu compares the configuration to the **state file** and real infrastructure, finds no differences, and reports no changes.

**Q2 — B).** `init` downloads the provider into `.terraform/` and writes checksums to `.terraform.lock.hcl`. The state files are created by `apply`.

**Q3** — **type**; **resource type** (defined by the provider); **given name** (local name); **`public_ip`**.

**Q4** — The **pessimistic constraint**: version **6.0 or higher but below 7.0**. 6.11.2 is allowed; 7.0.0 is not. Major-version jumps are where **breaking changes** usually happen, so this gets bug fixes and features without surprise breakage.

**Q5** — Keys in the provider block are the method the notes say **never** to use, and pushing them publicly **leaks** long-term credentials with `AdministratorAccess`. They should **deactivate and delete the keys immediately**, create new ones, and store them with `aws configure` (shared credentials files, the class method) or in a `.env` file of environment variables that is **not committed**. Long-term keys have no MFA and the secret is only shown once, so treat them like a password.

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
- C) `rm terraform.tfstate`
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

**8.** You run `tofu plan -out=aws-plan` and then `tofu apply "aws-plan"`. What's different from a normal `apply`?

- A) Nothing — it still prints the plan and asks for `yes`
- B) The saved plan is applied without printing the plan again or asking for `yes`
- C) The plan is applied to a different AWS region
- D) The resources are only simulated

**9.** In the course example, what does the `data "aws_ami" "debian"` block do?

- A) Creates a new Debian AMI
- B) Uploads a Debian image to S3
- C) Looks up the most recent Debian 13 AMI so a resource can use its ID
- D) Deletes old Debian AMIs

**10.** How do you reference the AMI ID found by that data block?

- A) `data.aws_ami.debian.id`
- B) `aws_ami.debian.id`
- C) `local.aws_ami.debian`
- D) `${debian.ami}`

**11.** Which is the idiomatic single-line comment style in HCL?

- A) `//`
- B) `--`
- C) `<!-- -->`
- D) `#`

**12.** What does `file(pathexpand("~/.ssh/aws.pub"))` do?

- A) Uploads the private key to AWS
- B) Expands `~` to your home directory and reads the public key file's contents
- C) Creates a new SSH key pair
- D) Copies the key into the state file only

**13.** When creating the OpenTofu IAM user, why don't you tick "Provide user access to the AWS Management Console"?

- A) The user only needs programmatic access with access keys
- B) Console access costs extra
- C) `AdministratorAccess` doesn't work with console users
- D) Console users can't have tags

**14.** Your `main.tf` is saved as `batmanspjs.tf`. What happens when you run `tofu plan`?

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
8. **B.** You already reviewed the saved plan, so `apply "aws-plan"` doesn't print it again or prompt for `yes`.
9. **C.** A `data` block **reads** existing information. It doesn't create anything.
10. **A.** Data sources are referenced with the `data.` prefix: `data.<type>.<name>.<attribute>`.
11. **D.** `#` is idiomatic; `//` also works but isn't the preferred style.
12. **B.** `pathexpand` turns `~` into the full home path, and `file` returns the file's contents as a string.
13. **A.** This user exists only so OpenTofu (and the CLI) can authenticate with **access keys**.
14. **B.** OpenTofu loads every `.tf` file in the directory; `main.tf` is a convention.
15. **B.** OpenTofu updates in place when it can, otherwise it destroys and re-creates the resource. Either way you don't delete anything first.

</details>

# Week 11 — OpenTofu Locals & Outputs

> **Flipped reading (`README.md`):** [Local Values in OpenTofu HCL](https://opentofu.org/docs/language/values/locals/) and [Output Values in OpenTofu HCL](https://opentofu.org/docs/language/values/outputs/).
> **Optional:** [Input Variables](https://opentofu.org/docs/language/values/variables/). The README says these **won't be on the exam**; you'll cover them next term with modules.
> **Lab:** [GitLab: opentofu-locals-output-exercise](https://gitlab.com/cit_3640/opentofu-locals-output-exercise). An EC2 instance whose type and tags come from locals, plus outputs for its IPs and ID.

## Learning Objectives

By the end of this week you should be able to:

1. **Declare locals** in a `locals` block and **reference** them as `local.<name>` (singular).
2. **Explain when to use locals** (one value used in many places that may change) and when **not** to.
3. **Declare outputs** with `value`, and know the optional `description`, `sensitive` and `depends_on` arguments.
4. **Explain what outputs are for** — printing values after `apply`, and passing values out of a child module.
5. **Relate locals, variables and outputs** to a function's local variables, arguments and return values.

---

## Key Concepts & Deep Dive

### 1. The function analogy (OpenTofu docs)

If an OpenTofu **module** (a folder of `.tf` files) were a **function**:

| OpenTofu | Function equivalent | This term? |
| -------- | ------------------- | ---------- |
| **Input variables** (`variable`, `var.x`) | Function **arguments** | Optional reading, **not on the exam** |
| **Output values** (`output`) | Function **return values** | ✅ Yes |
| **Local values** (`locals`, `local.x`) | Function's **temporary local variables** | ✅ Yes |

Your `wk10`/`wk11` project directory is the **root module**.

### 2. Local values

A **local value** gives a **name to an expression** so you can use the name many times instead of repeating the expression.

**Declare** related locals together in one `locals` block (plural):

```hcl
locals {
  service_name = "forum"
  owner        = "Community Team"
}
```

Local values don't have to be constants. They can **reference other values** — variables, resource attributes, other locals — and transform or combine them:

```hcl
locals {
  # Common tags to be assigned to all resources
  common_tags = {
    Service = local.service_name
    Owner   = local.owner
  }
}
```

**Use** them as `local.<name>` (singular):

```hcl
resource "aws_instance" "example" {
  # ...
  tags = local.common_tags
}
```

> ⚠️ **The #1 locals mistake:** the block is **`locals`** (with an **s**), the reference is **`local.`** (no **s**). Writing `local { … }` for the block, or `locals.tag_name` for the reference, fails `tofu validate`.

**Scope:** a local can only be used **inside the module where it's declared**.

**You can have several `locals` blocks** in the same module (the docs example uses two). All the names share one namespace, so each name must be unique.

#### When to use locals (OpenTofu docs)

- ✅ A **single value or result is used in many places** and is **likely to change**. The key advantage is changing it in **one central place**.
- ❌ **Overusing** them makes configuration **hard to read**, because the real values are hidden behind names.

Course examples:

| Local | Why it's a good local |
| ----- | --------------------- |
| `tag_name = "lab_week_10"` (Week 10) | The same tag on many resources |
| `bucket_name` (Week 10 lab) | Used by the bucket, the policy, the outputs **and** passed into `templatefile()` for cloud-init |
| An instance type like `"t3.micro"` (Week 11 lab) | Change the size of every instance in one place |
| A map of tags (Week 11 lab) | One map reused as `tags = local.<name>` on every resource |

### 3. Output values

Outputs **make information about your infrastructure available on the command line** and can expose it to other configurations. They're like **return values**.

**Three uses** (OpenTofu docs):

1. A **child module** uses outputs to expose some of its resource attributes to its **parent module**.
2. A **root module** uses outputs to **print values in the CLI after `tofu apply`** — this is what the course does.
3. With **remote state**, other configurations can read root-module outputs (via a `terraform_remote_state` data source). That's next term.

**Declare** one `output` block per value:

```hcl
output "instance_ip_addr" {
  value = aws_instance.server.private_ip
}
```

- The **label** (`"instance_ip_addr"`) is the output's **name**. In a root module it's shown to the user.
- **`value`** is required. It can be **any valid expression** — a single attribute, a string, or a whole **map**.
- **Outputs are only rendered when OpenTofu applies your plan. `tofu plan` doesn't render them.**

A map output, from Week 10:

```hcl
output "instance_ip_addr" {
  description = "The public IP and dns of the web ec2 instance."
  value = {
    "public_ip" = aws_instance.web.public_ip
    "dns_name"  = aws_instance.web.public_dns
  }
}
```

A string-interpolation output, from the Week 10 lab:

```hcl
output "s3_image_url" {
  description = "The public URL of the cat image."
  value       = "https://${aws_s3_bucket.website_images.bucket}.s3.us-west-2.amazonaws.com/cat.webp"
}
```

**Child module outputs** are read as `module.<module name>.<output name>`, e.g. `module.web_server.instance_ip_addr`.

#### Optional output arguments

| Argument | What it does | Key fact |
| -------- | ------------ | -------- |
| **`description`** | Documents the output's purpose | Write it for the **user** of the module, not the maintainer (use `#` comments for maintainers) |
| **`sensitive = true`** | Hides the value in `plan` / `apply` messages, showing `(sensitive value)` | ⚠️ The value is **still stored in the state file in cleartext** |
| **`depends_on = [ … ]`** | Adds an **explicit** dependency | Rarely needed — OpenTofu works out dependencies from the `value` expression. Use as a **last resort**, with a comment explaining why |
| `precondition { … }` | A custom check, e.g. "the root volume must be encrypted" | Fails early with a clear `error_message` |
| `ephemeral`, `deprecated` | Advanced options for child modules | Not needed this term |

```hcl
output "db_password" {
  value       = aws_db_instance.db.password
  description = "The password for logging in to the database."
  sensitive   = true
}
```

### 4. Reading outputs from the CLI

After `tofu apply`, outputs print at the end under `Outputs:`. You can read them again later, without re-applying, from the state file:

```bash
tofu output                     # all outputs
tofu output instance_ip_addr    # one output
tofu output -raw s3_bucket_name # a plain string, handy in Bash: name=$(tofu output -raw s3_bucket_name)
tofu output -json               # everything as JSON (pipe into jq)
```

> These `tofu output` sub-commands come from the general OpenTofu CLI docs, not the course notes. They connect Weeks 5 and 11: OpenTofu builds the infrastructure, and a Bash script can grab an ID with `$(tofu output -raw …)`.

### 5. Input variables (optional, not on the exam)

Just enough to recognize them:

```hcl
variable "instance_type" {
  type        = string
  default     = "t3.micro"
  description = "EC2 instance size"
}

resource "aws_instance" "web" {
  instance_type = var.instance_type
  # ...
}
```

| | **Local** | **Input variable** |
| - | --------- | ------------------ |
| Set by | The module's own code | The **caller** — `-var`, a `.tfvars` file, `TF_VAR_name` env var, or a parent module |
| Reference | `local.x` | `var.x` |
| Can be overridden from outside? | **No** | **Yes** |

The lab `.gitignore` ignores `*.tfvars` because variable files often contain secrets.

### 6. The Week 11 lab (`opentofu-locals-output-exercise`)

The starter `main.tf` is the Week 10 example with these changes:

- The security group now has an **egress** rule (`aws_vpc_security_group_egress_rule` with `ip_protocol = "-1"`, meaning all protocols) — the fix you had to write yourself in the Week 10 lab.
- The `aws_instance` block has empty `ami` and `instance_type`, and no `tags`.

**TODOs and the idea behind each** (work them out yourself — the lab rule is no AI tools):

| TODO | Idea |
| ---- | ---- |
| Locals for tags: a **name** tag `"week11"` and a **project** tag `"exercise-3640"` | A local whose value is a **map**, like `common_tags` above |
| A local for the instance type `"t3.micro"` | A simple string local |
| Complete `aws_instance.web` | `ami` comes from the **data block** (`data.<type>.<name>.id`); `instance_type` and `tags` come from **locals** (`local.<name>`) |
| An output for the instance's **public IP, private IP and ID** | One output whose `value` is a map, or three separate outputs. The attributes are `public_ip`, `private_ip` and `id` (see the provider docs for `aws_instance`) |

**Demo:** show the output of `tofu show -state`. **Submit** a Sourcehut repo with `README.md`, the provided `.gitignore`, and `opentofu/main.tf` + `opentofu/short-answers.md`.

The short answers ask again about the six commands, **why `tofu plan` matters even though it builds nothing** (it shows exactly what will be created, changed or **destroyed** before you commit, so you catch mistakes before they cost money or delete data), what **locals** and **outputs** are for, and what **`~>`** means (Week 10).

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/README.md` | Week 11 links; note that input variables are optional and **not on the exam** |
| [OpenTofu docs: Locals](https://opentofu.org/docs/language/values/locals/) | Function analogy, `locals` vs `local.`, references to other values, module scope, use in moderation |
| [OpenTofu docs: Outputs](https://opentofu.org/docs/language/values/outputs/) | Three uses, outputs render only on apply, `module.<name>.<output>`, `description` / `sensitive` / `depends_on` / `precondition` |
| `3640-f26/opentofu-cli-commands.md` | The Week 10 example already uses a `locals` block and a map `output` |
| [GitLab: opentofu-locals-output-exercise](https://gitlab.com/cit_3640/opentofu-locals-output-exercise) | The TODOs, the egress rule, and the short answers |

---

## Practical Takeaways — Why This Matters

- **Locals are your single source of truth.** Change the tag or instance size in one place and every resource follows. That's why the lab moves both into locals.
- **Outputs are the interface of your infrastructure.** They're how a human (or a script, or another module) finds the IP, ID or URL without digging through the console.
- **`sensitive` is not encryption.** It only hides the value on screen. The state file still holds it in plain text, which is one more reason to keep state out of Git.
- **Variables come next term.** Locals are fixed inside the module; variables let the same module be reused with different inputs. That's the foundation for modules.

---

## Knowledge Check

**Q1 (Multiple choice).** Which pair is correct?

- A) Declare with `local { }`, reference with `locals.name`
- B) Declare with `locals { }`, reference with `local.name`
- C) Declare with `locals { }`, reference with `locals.name`
- D) Declare with `variable { }`, reference with `local.name`

**Q2 (Multiple choice).** When are output values shown on the command line?

- A) After `tofu init`
- B) After `tofu plan`
- C) After `tofu apply`
- D) After `tofu validate`

**Q3 (Fill in the blank).** In the function analogy, input variables are like function ________ , outputs are like ________ values, and locals are like temporary ________ variables.

**Q4 (Code reading).** What does this print after `apply`, and what does `sensitive = true` actually protect?

```hcl
output "db_password" {
  value     = aws_db_instance.db.password
  sensitive = true
}
```

**Q5 (Scenario).** Your configuration has five resources, and each has the same three tags typed out by hand. Your manager wants the `Project` tag changed on all of them. How would you restructure the code so the next change happens in one place, and what's the trade-off of doing this too much?

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — B).** The block is `locals` (plural); references use `local.` (singular).

**Q2 — C).** The docs say outputs are **only rendered when OpenTofu applies your plan**; `tofu plan` doesn't render them. You can read them later with `tofu output`.

**Q3** — **arguments**; **return**; **local**.

**Q4** — The output appears as `db_password = <sensitive>` (shown as `(sensitive value)` in plan/apply messages). It only hides the value from **CLI messages**. The password is **still stored in cleartext in the state file**, so anyone who can read the state can read it.

**Q5** — Put the tags in a `locals` block as a map (for example `common_tags = { Name = …, Project = …, Owner = … }`) and set `tags = local.common_tags` on each resource. Changing `Project` then means editing one line. The trade-off: the docs warn that **overusing** locals hides the real values and makes configuration **harder to read**, so use them for values that are repeated and likely to change.

</details>

---

## Multiple-Choice Quiz (15 Questions)

One correct answer per question. Try all 15 before opening the key.

**1.** What does a local value do?

- A) Assigns a name to an expression so you can reuse it in the module
- B) Lets a user pass a value in from the command line
- C) Prints a value after `apply`
- D) Downloads a provider

**2.** Where can a local value be used?

- A) In any module in the project
- B) Only inside the module where it was declared
- C) Only in `output` blocks
- D) Only in the `terraform` block

**3.** Which of these is a valid local definition?

- A) `locals { tag_name = "lab_week_10" }`
- B) `local "tag_name" { value = "lab_week_10" }`
- C) `locals = { tag_name: "lab_week_10" }`
- D) `variable locals { tag_name = "lab_week_10" }`

**4.** According to the docs, what is the **key advantage** of local values?

- A) They encrypt values in the state file
- B) They make plans run faster
- C) They let you change a value in one central place
- D) They can be overridden from the command line

**5.** What can the expression of a local refer to?

- A) Only string literals
- B) Only other locals
- C) Only data sources
- D) Variables, resource attributes and other locals

**6.** Which block type has **one label**, its name?

- A) `resource`
- B) `output`
- C) `locals`
- D) `terraform`

**7.** Which argument is **required** in an `output` block?

- A) `description`
- B) `sensitive`
- C) `value`
- D) `depends_on`

**8.** A parent module calls a child module named `web_server`, which declares an output `instance_ip_addr`. How does the parent reference it?

- A) `output.web_server.instance_ip_addr`
- B) `module.web_server.instance_ip_addr`
- C) `local.web_server.instance_ip_addr`
- D) `web_server.output.instance_ip_addr`

**9.** What does `sensitive = true` on an output do?

- A) Encrypts the value in the state file
- B) Prevents the output from being created
- C) Hides the value in `plan`/`apply` messages, though it's still stored in state
- D) Deletes the value after it's printed

**10.** Who should an output's `description` be written for?

- A) The user of the module
- B) The module's maintainers only
- C) AWS support
- D) The provider

**11.** When does the docs say to use `depends_on` in an output?

- A) On every output
- B) Only as a last resort, for dependencies OpenTofu can't work out itself, with a comment explaining why
- C) Whenever an output references a resource
- D) Never — it's not allowed in outputs

**12.** Which of these outputs is valid?

- A) `output { value = aws_instance.web.id }`
- B) `output "id" = aws_instance.web.id`
- C) `output "id" { aws_instance.web.id }`
- D) `output "instance_id" { value = aws_instance.web.id }`

**13.** In the Week 11 lab, where should the instance's `ami` value come from?

- A) A hard-coded AMI ID copied from the console
- B) A local called `ami`
- C) The `data "aws_ami" "debian"` block's `id`
- D) The output block

**14.** Why does the README say input variables won't be on the exam?

- A) They don't exist in OpenTofu
- B) They're covered next term when you learn about modules
- C) They only work with Terraform
- D) They were removed in OpenTofu v1.13

**15.** How is a **local** different from an **input variable**?

- A) A local can be overridden from outside the module; a variable can't
- B) There is no difference
- C) A local is set by the module's own code; a variable is set by the caller (CLI, `.tfvars`, environment, or parent module)
- D) Locals can only hold numbers

<details>
<summary><strong>Multiple-Choice Answer Key (click to expand)</strong></summary>

1. **A.** A local names an expression for reuse. Option B describes input variables and option C describes outputs.
2. **B.** The docs say a local can only be accessed **within the module where it was declared**.
3. **A.** Locals are declared as arguments inside a `locals` block. The other options aren't valid HCL for locals.
4. **C.** The docs: "The ability to easily change the value in a central place is the key advantage of local values."
5. **D.** Locals can transform or combine variables, resource attributes and other locals.
6. **B.** `output "name"` has one label. `resource` has two; `locals` and `terraform` have none.
7. **C.** `value` is the only required argument; `description`, `sensitive` and `depends_on` are optional.
8. **B.** Child module outputs are `module.<module name>.<output name>`.
9. **C.** It hides the value in CLI messages, but the docs warn sensitive values are still recorded in state in cleartext.
10. **A.** Descriptions are part of the module's interface, so write them for the module's **users**; use comments for maintainers.
11. **B.** OpenTofu normally infers dependencies from the `value` expression, so `depends_on` is a last resort and should come with an explanatory comment.
12. **D.** An output needs a name label and a body with a `value` argument.
13. **C.** The TODO says to use the AMI from the data block: `data.aws_ami.debian.id`.
14. **B.** The README marks variables optional because modules (and variables) are covered next term.
15. **C.** Locals are internal and fixed by the module. Variables are inputs that callers can set or override.

</details>

# Week 11 — OpenTofu Locals & Outputs

> **Flipped reading (`README.md`):** [Local Values in OpenTofu HCL](https://opentofu.org/docs/language/values/locals/) and [Output Values in OpenTofu HCL](https://opentofu.org/docs/language/values/outputs/).
> **Optional:** [Input Variables](https://opentofu.org/docs/language/values/variables/). The README says these **won't be on the exam**; you'll cover them next term with modules.
> **Lab:** [GitLab: opentofu-locals-output-exercise](https://gitlab.com/cit_3640/opentofu-locals-output-exercise). An EC2 instance whose type and tags come from locals, plus outputs for its IPs and ID.
> **Theory-focused version:** code samples have been trimmed. The concepts are all here; the full code walkthrough is in the git history and the OpenTofu docs.
>
> **Exam format (week 10 onward):** same style as the AWS CLI weeks. Expect **“what does the code below do?”** or, at most, **fill in the blanks**. You will **not** have to write a configuration that creates a security group or an EC2 instance. Input variables stay off the exam.

## Learning Objectives

By the end of this week you should be able to:

1. **Explain local values**: declared in a `locals` block, referenced as `local.<name>` (singular).
2. **Explain when to use locals** (one value used in many places that may change) and when **not** to.
3. **Explain output values**: the required `value`, and the optional `description`, `sensitive` and `depends_on` arguments.
4. **Explain what outputs are for** — printing values after `apply`, and passing values out of a child module.
5. **Relate locals, variables and outputs** to a function's local variables, arguments and return values.

---

## Key Concepts & Deep Dive

### 1. The function analogy (OpenTofu docs)

If an OpenTofu **module** (a folder of `.tf` files) were a **function**:

| OpenTofu | Function equivalent | This term? |
| -------- | ------------------- | ---------- |
| **Input variables** (`var.x`) | Function **arguments** | Optional reading, **not on the exam** |
| **Output values** (`output`) | Function **return values** | ✅ Yes |
| **Local values** (`local.x`) | Function's **temporary local variables** | ✅ Yes |

Your `wk10`/`wk11` project directory is the **root module**.

### 2. Local values

A **local value** gives a **name to an expression** so you can use the name many times instead of repeating the expression.

- **Declare** related locals together in one **`locals`** block (plural) — e.g. a service name and an owner.
- Locals **don't have to be constants.** They can **reference other values** — variables, resource attributes, other locals — and transform or combine them. A classic example is a **map of common tags** built from other locals.
- **Use** them as **`local.<name>`** (singular), e.g. setting every resource's tags to the common-tags local.

> ⚠️ **The #1 locals mistake:** the block is **`locals`** (with an **s**), the reference is **`local.`** (no **s**). Mixing them up fails `tofu validate`.

**Scope:** a local can only be used **inside the module where it's declared**.

**You can have several `locals` blocks** in the same module. All the names share one namespace, so each name must be unique.

#### When to use locals (OpenTofu docs)

- ✅ A **single value or result is used in many places** and is **likely to change**. The key advantage is changing it in **one central place**.
- ❌ **Overusing** them makes configuration **hard to read**, because the real values are hidden behind names.

Course examples:

| Local | Why it's a good local |
| ----- | --------------------- |
| A tag name (Week 10) | The same tag on many resources |
| A bucket name (Week 10 lab) | Used by the bucket, the policy, the outputs **and** the cloud-init template |
| An instance type like `t3.micro` (Week 11 lab) | Change the size of every instance in one place |
| A map of tags (Week 11 lab) | One map reused on every resource |

### 3. Output values

Outputs **make information about your infrastructure available on the command line** and can expose it to other configurations. They're like **return values**.

**Three uses** (OpenTofu docs):

1. A **child module** uses outputs to expose some of its resource attributes to its **parent module**.
2. A **root module** uses outputs to **print values in the CLI after `tofu apply`** — this is what the course does.
3. With **remote state**, other configurations can read root-module outputs. That's next term.

Key facts:

- You declare **one `output` block per value**. Its **label** is the output's **name**; in a root module it's shown to the user.
- **`value`** is required. It can be **any valid expression** — a single attribute (like an instance's IP), a built-up string (like the S3 image URL in the Week 10 lab), or a whole **map** (like public IP + DNS name together).
- **Outputs are only rendered when OpenTofu applies your plan. `tofu plan` doesn't render them.**
- A parent module reads a child module's output as **`module.<module name>.<output name>`**.

#### Optional output arguments

| Argument | What it does | Key fact |
| -------- | ------------ | -------- |
| **`description`** | Documents the output's purpose | Write it for the **user** of the module, not the maintainer (use comments for maintainers) |
| **`sensitive = true`** | Hides the value in `plan` / `apply` messages, showing `(sensitive value)` | ⚠️ The value is **still stored in the state file in cleartext** |
| **`depends_on`** | Adds an **explicit** dependency | Rarely needed — OpenTofu works out dependencies from the `value` expression. Use as a **last resort**, with a comment explaining why |
| `precondition` | A custom check, e.g. "the root volume must be encrypted" | Fails early with a clear error message |
| `ephemeral`, `deprecated` | Advanced options for child modules | Not needed this term |

The docs' `sensitive` example is a **database password** output: it's hidden on screen, but anyone who can read the state file can still read it.

### 4. Reading outputs later

Outputs print at the end of `apply` under `Outputs:`. You can read them again later **without re-applying** (they're read from the state file), either all at once, one by name, as a plain string, or as JSON.

> This connects Weeks 5 and 11: OpenTofu builds the infrastructure, and a Bash script can grab an ID or IP from the outputs instead of looking it up in the console.

### 5. Input variables (optional, not on the exam)

Just enough to recognize them: a `variable` block declares an input with a type, a default and a description, and code references it as `var.<name>`.

| | **Local** | **Input variable** |
| - | --------- | ------------------ |
| Set by | The module's own code | The **caller** — the command line, a `.tfvars` file, an environment variable, or a parent module |
| Reference | `local.x` | `var.x` |
| Can be overridden from outside? | **No** | **Yes** |

The lab `.gitignore` ignores `.tfvars` files because variable files often contain secrets.

### 6. The Week 11 lab (`opentofu-locals-output-exercise`) — concepts

The starter is the Week 10 example with the instance's AMI, type and tags left blank, and an **egress rule** already added to the security group (the fix you had to write yourself in the Week 10 lab).

| TODO | Concept |
| ---- | ------- |
| Locals for a **name** tag and a **project** tag | A local whose value is a **map** of tags |
| A local for the instance type | A simple string local |
| Complete the instance | The AMI comes from the **data block** (a lookup); the instance type and tags come from **locals** |
| An output for the instance's **public IP, private IP and ID** | One output whose value is a map, or three separate outputs |

The short answers ask again about the six commands, **why `tofu plan` matters even though it builds nothing** (it shows exactly what will be created, changed or **destroyed** before you commit, so you catch mistakes before they cost money or delete data), what **locals** and **outputs** are for, and what **`~>`** means (Week 10).

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/README.md` | Week 11 links; note that input variables are optional and **not on the exam** |
| [OpenTofu docs: Locals](https://opentofu.org/docs/language/values/locals/) | Function analogy, `locals` vs `local.`, references to other values, module scope, use in moderation |
| [OpenTofu docs: Outputs](https://opentofu.org/docs/language/values/outputs/) | Three uses, outputs render only on apply, `module.<name>.<output>`, `description` / `sensitive` / `depends_on` / `precondition` |
| `3640-f26/opentofu-cli-commands.md` | The Week 10 example already uses a `locals` block and a map output |
| [GitLab: opentofu-locals-output-exercise](https://gitlab.com/cit_3640/opentofu-locals-output-exercise) | The TODOs and the short answers |

---

## Practical Takeaways — Why This Matters

- **Locals are your single source of truth.** Change the tag or instance size in one place and every resource follows. That's why the lab moves both into locals.
- **Outputs are the interface of your infrastructure.** They're how a human (or a script, or another module) finds the IP, ID or URL without digging through the console.
- **`sensitive` is not encryption.** It only hides the value on screen. The state file still holds it in plain text, which is one more reason to keep state out of Git.
- **Variables come next term.** Locals are fixed inside the module; variables let the same module be reused with different inputs. That's the foundation for modules.

---

## Knowledge Check

**Q1 (Multiple choice).** Which pair is correct?

- A) Declare with `local`, reference with `locals.name`
- B) Declare with `locals`, reference with `local.name`
- C) Declare with `locals`, reference with `locals.name`
- D) Declare with `variable`, reference with `local.name`

**Q2 (Multiple choice).** When are output values shown on the command line?

- A) After `tofu init`
- B) After `tofu plan`
- C) After `tofu apply`
- D) After `tofu validate`

**Q3 (Fill in the blank).** In the function analogy, input variables are like function ________ , outputs are like ________ values, and locals are like temporary ________ variables.

**Q4 (Short answer).** An output exposes a database password and is marked `sensitive = true`. What appears after `apply`, and what does `sensitive` actually protect — and not protect?

**Q5 (Scenario).** Your configuration has five resources, and each has the same three tags typed out by hand. Your manager wants the `Project` tag changed on all of them. How would you restructure the configuration so the next change happens in one place, and what's the trade-off of doing this too much?

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — B).** The block is `locals` (plural); references use `local.` (singular).

**Q2 — C).** The docs say outputs are **only rendered when OpenTofu applies your plan**; `tofu plan` doesn't render them. You can read them again later from the state.

**Q3** — **arguments**; **return**; **local**.

**Q4** — The output shows as `(sensitive value)` instead of the password. It only hides the value from **CLI messages**. The password is **still stored in cleartext in the state file**, so anyone who can read the state can read it.

**Q5** — Put the tags in a `locals` block as one map of common tags and have every resource use that local for its tags. Changing `Project` then means editing one line. The trade-off: the docs warn that **overusing** locals hides the real values and makes configuration **harder to read**, so use them for values that are repeated and likely to change.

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

**3.** Which of these is the best candidate for a local value?

- A) A value used once and never changed
- B) An instance type used by every instance, which may change later
- C) An AWS access key
- D) The provider's version constraint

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

**12.** What is the main risk of **overusing** local values?

- A) Higher AWS costs
- B) The configuration becomes hard to read because real values are hidden behind names
- C) `tofu plan` stops working
- D) Locals leak into other modules

**13.** In the Week 11 lab, where should the instance's AMI come from?

- A) A hard-coded AMI ID copied from the console
- B) A local called `ami`
- C) The Debian `data` block's lookup result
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
3. **B.** Locals fit values that are **repeated** and **likely to change**. Secrets (C) don't belong in code at all.
4. **C.** The docs: "The ability to easily change the value in a central place is the key advantage of local values."
5. **D.** Locals can transform or combine variables, resource attributes and other locals.
6. **B.** `output "name"` has one label. `resource` has two; `locals` and `terraform` have none.
7. **C.** `value` is the only required argument; `description`, `sensitive` and `depends_on` are optional.
8. **B.** Child module outputs are `module.<module name>.<output name>`.
9. **C.** It hides the value in CLI messages, but the docs warn sensitive values are still recorded in state in cleartext.
10. **A.** Descriptions are part of the module's interface, so write them for the module's **users**; use comments for maintainers.
11. **B.** OpenTofu normally infers dependencies from the `value` expression, so `depends_on` is a last resort and should come with an explanatory comment.
12. **B.** The docs warn that overuse makes configuration hard to read.
13. **C.** The TODO says to use the AMI found by the data block.
14. **B.** The README marks variables optional because modules (and variables) are covered next term.
15. **C.** Locals are internal and fixed by the module. Variables are inputs that callers can set or override.

</details>

---

## Important Paths to Remember

### Reference paths in HCL

| Reference | Points to |
| --------- | --------- |
| `local.<name>` (e.g. `local.common_tags`) | A **local value** — declared in a `locals` block (plural) |
| `var.<name>` | An **input variable** (optional reading, not on the exam) |
| `module.<module name>.<output name>` (e.g. `module.web_server.instance_ip_addr`) | A **child module's output**, read by the parent |
| `data.aws_ami.debian.id` | The AMI the lab instance should use |
| `aws_instance.web.public_ip`, `.private_ip`, `.id` | The attributes the lab's output must expose |

### Files

| Path | What it is |
| ---- | ---------- |
| `terraform.tfstate` | Where outputs (and `sensitive` values, **in cleartext**) are stored — `tofu output` reads them from here without re-applying |
| `*.tfvars` | Variable files — **gitignored** because they often hold secrets |
| `opentofu/main.tf` | The lab configuration (locals, instance, outputs) |
| `opentofu/short-answers.md` | The lab's short answers |
| `README.md`, `.gitignore` | Required in the submitted Sourcehut repo |

### Docs

| Where | What |
| ----- | ---- |
| [opentofu.org/docs/language/values/locals](https://opentofu.org/docs/language/values/locals/) | Locals reading |
| [opentofu.org/docs/language/values/outputs](https://opentofu.org/docs/language/values/outputs/) | Outputs reading |


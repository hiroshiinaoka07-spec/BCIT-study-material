# Week 5 — Automating AWS with the CLI & Bash

## Learning Objectives

By the end of this week you should be able to:

1. **Install and authenticate AWS CLI v2** in your Linux environment as your IAM user.
2. **Read and write CLI commands** — including `--query` filters and `--output` formats — to find, create, and delete resources.
3. **Write safe, reusable Bash scripts** around AWS CLI commands (strict mode, argument checks, error handling, command substitution, heredocs).
4. **Launch a VPC + EC2 from the CLI** using the GitLab `aws-cli-exercise-start` scripts (`create-vpc`, complete `create-instance`).

> **Midterm (friend intel):** Chapter 5 / IAM theory is **not** on the midterm. The Bash from this week's labs **is** — especially **command substitution**, **heredocs**, and **what every `if` in the lab scripts does**. The exercise even links those two topics: [command substitution](https://www.golinuxcloud.com/bash-command-substitution/) and [heredocs](https://linuxize.com/post/bash-heredoc/).

---

## Key Concepts & Deep Dive

### 1. Why the CLI?

Anything you click in the console, you can do from the terminal. Where the CLI really shines (per `aws-cli.md`) is **scripting common tasks** — importing SSH keys, finding the latest key pair or AMI — so you never have to click through them again. It's your first real step toward Infrastructure as Code.

### 2. Installing — make sure it's version 2

⚠️ v1 and v2 both use the `aws` command. **This course uses v2**, and many distro package repositories (including Debian's) only ship v1 or an old v2.

```bash
curl -fsSL https://awscli.amazonaws.com/v2/install.sh | bash   # installs to ~/.local/bin
aws --version                                                    # confirm it says aws-cli/2.x
```

If `aws` isn't found, add `$HOME/.local/bin` to your `PATH`.

Optional tab completion:

```bash
complete -C aws_completer aws
```

### 3. Authenticating with `aws login`

```bash
aws login            # opens your browser
aws login --remote   # use this inside a VM
```

- Sign in as your **IAM user from Week 2 — never root.**
- When prompted for a region, enter **`us-west-2`**. It's stored in the plain-text file **`~/.aws/config`**.
- You get **short-term credentials**, stored under `~/.aws/` — no long-lived access keys to leak.
- Future sessions: just run `aws login` again; no reconfiguration.

**Profiles** let you keep separate credentials/config for different accounts or projects (e.g. a group ISSP account). For now, the default profile is fine.

### 4. Anatomy of a command

```
aws   ec2          describe-key-pairs   --output text
 │     │                  │                  │
base  top-level        sub-command         options
      (service)        (operation)
```

Sub-commands mirror console language: `create-key-pair`, `import-key-pair`, `delete-key-pair`, `describe-…`.

Help is built in:

```bash
aws help
aws ec2 help
```

### 5. Filtering output with `--query` and `--output`

`--output` controls the format: `json` (default), `yaml`, `text`, `table`.
`--query` uses **JMESPath** to pull out exactly what you need — essential for scripts.

```bash
# Everything about your key pairs, as YAML
aws ec2 describe-key-pairs --output yaml

# Just the ID of the key named "bcit-demo"
aws ec2 describe-key-pairs \
  --key-names "bcit-demo" \
  --query 'KeyPairs[0].KeyPairId' \
  --output text

# All key names
aws ec2 describe-key-pairs --query 'KeyPairs[*].KeyName' --output text

# Name of the MOST RECENT key pair
aws ec2 describe-key-pairs \
  --query 'KeyPairs | sort_by(@, &CreateTime) | [-1].KeyName' \
  --output text
```

JMESPath cheat sheet for these examples:

| Expression | Meaning |
| ---------- | ------- |
| `KeyPairs[0]` | First item in the list |
| `KeyPairs[*].KeyName` | `KeyName` of every item |
| `sort_by(@, &CreateTime)` | Sort the current list (`@`) by `CreateTime` |
| `[-1]` | Last item (after sorting ascending = newest) |
| `\|` | Pipe the result into the next expression |

### 6. `file://` vs `fileb://`

```bash
aws ec2 import-key-pair --key-name "bcit-demo" \
  --public-key-material fileb://~/.ssh/aws.pub
```

- `file://` — reads the file and applies the CLI's normal parameter encoding.
- `fileb://` — reads the file as **raw binary**, with no encoding. Required here for the key material.

### 7. A production-quality Bash script

The key-import script from `aws-cli.md` / `aws-cli-exercise.md` shows the patterns you should reuse in every script:

```bash
#!/usr/bin/env bash

set -euo pipefail

# Function to handle errors
err() {
  local error_message="$*"
  echo -e "\033[1;31m ERROR:\033[0m ${error_message}" >&2
  exit 1
}

key_name="bcitkey"
public_key_file=""

if [[ $# -ne 1 ]]; then
  err "Script requires the path to the public key file you would like to import."
fi

if [[ ! -f "$1" ]]; then
  err "Path to public key for import is incorrect; file does not exist."
else
  public_key_file="$1"
fi

if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null; then
  err "Key pair '$key_name' already exists in AWS. Delete it first or use a different name."
fi

echo "Importing public key into AWS account..."
aws ec2 import-key-pair \
  --key-name "$key_name" \
  --public-key-material fileb://"$public_key_file" > key_data

echo "Key imported successfully. Details saved to 'key_data'."
```

Pattern by pattern:

| Line | Pattern | Why |
| ---- | ------- | --- |
| `#!/usr/bin/env bash` | Portable shebang | Finds `bash` wherever it's installed |
| `set -euo pipefail` | **Strict mode** | `-e` exit on any error; `-u` error on unset variables; `-o pipefail` a pipeline fails if *any* part fails |
| `err() { … >&2; exit 1; }` | Error helper | Red "ERROR" message to **stderr**, then stop |
| `[[ $# -ne 1 ]]` | Argument check | Exactly one argument required |
| `[[ ! -f "$1" ]]` | File check | Fail early with a clear message |
| `if aws … &>/dev/null` | Idempotency guard | Silences all output; uses only the exit code to see if the key already exists |
| `> key_data` | Redirect | Saves AWS's JSON response for later use |

Run it with:

```bash
./script ~/.ssh/aws.pub
```

> Note: `aws-cli.md` shows the example as `./script ~/.ssh/aws`. Since the script imports a **public** key, pass the `.pub` file — never upload your private key.

### 8. Command substitution — put a command's output into a variable

`$( … )` runs the command inside and **replaces itself with that command's stdout**. Trailing newlines are stripped. This is how every lab script captures an AMI ID, instance ID, or public IP.

```bash
debian_ami=$(aws ec2 describe-images \
    --owners 136693071363 \
    --filters \
        "Name=name,Values=debian-13-amd64-*" \
        "Name=architecture,Values=x86_64" \
        "Name=root-device-type,Values=ebs" \
        "Name=free-tier-eligible,Values=true" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
    --output text)
```

| Piece | Why it's there |
| ----- | -------------- |
| `debian_ami=$( … )` | Store stdout in a variable. Spaces around `=` would break the assignment. |
| `--query '…[-1].ImageId'` | One value only — not the `[ImageId,Name,CreationDate]` table in the starter snippet. |
| `--output text` | Plain `ami-0b3c…`, no JSON quotes. Quoted output would break later `--image-id "$debian_ami"`. |

Use it immediately:

```bash
echo "Using AMI: $debian_ami"
aws ec2 run-instances --image-id "$debian_ami" …
```

Rules:

- Course form is **`$( )`**, not backticks `` ` ` ``.
- Capture **stdout**. Messages you `echo` to stderr (`>&2`) do not end up in the variable.
- Quote when you use it: `"$debian_ami"`.
- The GitLab `create-instance` TODOs are the same pattern twice more: `instance_id=$(aws ec2 run-instances …)` and `public_ip=$(aws ec2 describe-instances …)`.

### 9. Heredocs — write a multi-line file, with variables filled in

A heredoc feeds everything between two delimiters into a command as stdin. The labs use it to write `KEY=value` files that a later script can `source`.

```bash
cat > ami_data <<EOF
debian_ami=${debian_ami}
EOF
```

Resulting file:

```
debian_ami=ami-0b3c68efb8f9567ef
```

| Piece | Meaning |
| ----- | ------- |
| `cat > ami_data` | Overwrite (or create) `ami_data`. `>>` would append. |
| `<<EOF` | Read stdin until a line that is exactly `EOF`. The name is arbitrary (`EOF`, `END`, `STOP` all work) but must match. |
| Unquoted `EOF` | **Expand** `$vars` and `$(commands)` in the body. This is what the labs need. |
| `<<'EOF'` (quoted) | Literal text — `${debian_ami}` would be written as those characters, not the AMI ID. Wrong for these labs. |
| Closing `EOF` | Must be at the start of the line (no indent, unless you used `<<-` and tabs). |

`create-vpc` already does this; `create-instance` asks you to do the same:

```bash
cat > infrastructure_data <<EOF
region=$region
availability_zone=$availability_zone
vpc_id=$vpc_id
subnet_id=$subnet_id
igw_id=$igw_id
route_table_id=$route_table_id
EOF
```

```bash
cat > instance_data <<EOF
instance_id=$instance_id
public_ip=$public_ip
security_group_id=$security_group_id
EOF
```

Later: `source ./infrastructure_data` turns those lines into shell variables in the next script. If you quote the delimiter, `source` loads the literal string `$vpc_id` and everything downstream breaks.

### 10. Every `if` in the Week 5 lab scripts

`if` tests a command's **exit status**: `0` = true (run the `then` branch), anything else = false.

`[[ … ]]` is itself a command. Common tests in these labs:

| Test | True when |
| ---- | --------- |
| `$# -ne 1` | Number of arguments is not 1 |
| `-f "$1"` | `$1` is a regular file that exists |
| `! …` | Negate the test |
| `-z "$var"` | `$var` is empty |
| `"$var" == "None"` | AWS `--output text` returned the string `None` (no match) |
| `cmd &>/dev/null` | `cmd` itself exited 0; stdout and stderr discarded |

`[[ ]]` vs `[ ]`: both appear in course scripts. `[[ ]]` is Bash-only and safer with `||` / `&&`. Same idea either way.

#### Import-key script (`aws-cli-exercise.md`)

**1. Wrong number of arguments**

```bash
if [[ $# -ne 1 ]]; then
  err "Script requires the path to the public key file you would like to import."
fi
```

`$#` = how many arguments you passed. `./script` → `$#` is 0 → error. `./script ~/.ssh/aws.pub extra` → `$#` is 2 → error. Only `./script ~/.ssh/aws.pub` continues.

**2. Path is not a file**

```bash
if [[ ! -f "$1" ]]; then
  err "Path to public key for import is incorrect; file does not exist."
else
  public_key_file="$1"
fi
```

`-f` is true if `$1` exists and is a regular file. `!` flips it: missing path, a directory, or a typo → error. Only the `else` assigns `public_key_file`.

**3. Key already in AWS (idempotency)**

```bash
if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null; then
  err "Key pair '$key_name' already exists in AWS. Delete it first or use a different name."
fi
```

Here the `if` condition is the **AWS CLI**, not `[[ ]]`.

- Key `bcitkey` exists → `describe-key-pairs` exits **0** → `then` runs → script stops. No second import.
- Key missing → CLI exits **non-zero** → `if` is false → fall through and import.

`&>/dev/null` throws away the YAML/JSON *and* the "does not exist" error, so you only care about the exit code.

This does **not** trip `set -e`. A failing command used as an `if` condition is allowed to fail; that is how you branch on it.

#### `create-instance` (GitLab)

```bash
if [[ ! -f "infrastructure_data" ]]; then
  echo "ERROR: 'infrastructure_data' file not found. Run the VPC script first."
  exit 1
fi
source ./infrastructure_data
```

No `infrastructure_data` means you have not run `create-vpc` yet, so `$vpc_id` / `$subnet_id` would be empty. Fail early instead of launching into nowhere.

#### `create-vpc` (GitLab)

```bash
if [[ -z "$availability_zone" || "$availability_zone" == "None" ]]; then
  echo "ERROR: Could not find an available Availability Zone."
  exit 1
fi
```

`-z` = empty string (CLI printed nothing). `== "None"` = JMESPath found no AZ (`--output text` prints `None`). Either way, do not call `create-subnet` with a garbage AZ.

Trace: `./import-key-pair` with no args hits **if 1** and never reaches the file check. `./import-key-pair /no/such/key.pub` passes if 1, fails **if 2**. A second successful run with a real `.pub` file passes 1 and 2, then **if 3** stops you.

### 11. GitLab in-class lab: `aws-cli-exercise-start`

Repo: [gitlab.com/cit_3640/aws-cli-exercise-start](https://gitlab.com/cit_3640/aws-cli-exercise-start)

This lab stitches Weeks 3–5 together: import `bcitkey`, build a public VPC from the CLI, then launch a Debian instance with cloud-init nginx. `create-vpc`, `import-key-pair`, and the delete scripts are complete. **Your job is the three TODOs in `create-instance`.**

**`create-vpc` builds a public subnet the CLI way** (same ideas as Week 4, scripted):

| Step | Command |
| ---- | ------- |
| Pick an AZ | `aws ec2 describe-availability-zones --filters Name=state,Values=available --query 'AvailabilityZones[0].ZoneName'` |
| Create VPC | `aws ec2 create-vpc --cidr-block 10.0.0.0/16 --query 'Vpc.VpcId'` |
| DNS | `aws ec2 modify-vpc-attribute --vpc-id … --enable-dns-support` and `--enable-dns-hostnames` |
| Subnet | `aws ec2 create-subnet` then `modify-subnet-attribute --map-public-ip-on-launch` |
| IGW | `create-internet-gateway` → `attach-internet-gateway` |
| Route | `create-route-table` → `create-route --destination-cidr-block 0.0.0.0/0 --gateway-id …` → `associate-route-table` |
| Persist IDs | heredoc to `infrastructure_data` (`vpc_id`, `subnet_id`, `igw_id`, …) |

**`create-instance` TODOs** — fill in `run-instances`, `describe-instances`, and a heredoc. Completed shape:

```bash
instance_id=$(aws ec2 run-instances \
  --image-id "$debian_ami" \
  --instance-type t3.micro \
  --key-name "$key_name" \
  --subnet-id "$subnet_id" \
  --security-group-ids "$security_group_id" \
  --user-data file://cloud-init.yaml \
  --query 'Instances[0].InstanceId' \
  --output text \
  --region "$region")

aws ec2 wait instance-running --instance-ids "$instance_id" --region "$region"

public_ip=$(aws ec2 describe-instances \
  --instance-ids "$instance_id" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text \
  --region "$region")

cat > instance_data <<EOF
instance_id=$instance_id
public_ip=$public_ip
security_group_id=$security_group_id
EOF
```

Notes that show up again in Week 7:

- Later scripts **`source` the data files** (`infrastructure_data`, `efs_data`) instead of hard-coding IDs.
- `aws ec2 wait instance-running` blocks until the instance is up; then you can query the public IP.
- `--user-data file://cloud-init.yaml` (text `file://`, not `fileb://`) is how you attach cloud-init from the CLI.
- The imported key name **`bcitkey`** is reused by the Week 7 EFS lab. Do not delete it until that lab is done.
- Clean up with `delete-aws-resources` (or delete leftover instances, SGs, VPCs, and EIPs by hand).

### 12. More details from `aws-cli.md`

- **Definition:** the AWS CLI is an **open-source** tool that lets you run commands in your shell with the **same functionality as the browser-based console**. It can **create and discover** resources.
- **Version check:** at the time of the notes the current version was **2.37.4**. **Fedora 44** packages a recent v2; for other distros, install manually.
- **Completion, other method:** instead of `complete -C aws_completer aws`, you can add the `bin/aws_bash_completer` file to a `bash_completion.d` directory (e.g. `/etc/bash_completion.d`).
- **`aws login` flow:** if you're already logged in to the console in your browser it still works (that step is just done). The **upside** is that it's easy, needs no new credentials, and uses your IAM user's permissions. The **downside** is that you have to log in through the web console each session. The notes suggest **keeping the console open** at first to watch resources appear.
- **Later credential options** the notes mention: **long-term credentials** (access keys) or an **IAM Identity Center user**. Week 10 does the long-term key option: a new IAM user, `aws configure`, and `~/.aws/credentials`.
- **The delete-key walkthrough:** `describe-key-pairs --output yaml` shows `KeyName`, `KeyPairId`, `KeyFingerprint`, `KeyType: ed25519`, `CreateTime` and `Tags`. Deleting returns JSON like:

```json
{
    "Return": true,
    "KeyPairId": "key-03ae06856396559ae"
}
```

- `describe-key-pairs` returns **nested data** (a mapping with a `KeyPairs` list), which is why queries start with `KeyPairs[…]`.
- The key-import script writes AWS's response to a **`key_data`** file in the directory you run it from.
- **Online help:** the [AWS CLI Command Reference](https://docs.aws.amazon.com/cli/latest/) has the same information as `aws help`, with examples for each sub-command.

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `aws-cli.md` | v1 vs v2 warning, install, completion, `aws login`, `~/.aws` config, command structure, key pair describe/delete/import, `file://` vs `fileb://`, the import script, getting help |
| `aws-cli-exercise.md` | Exercise: turn the Debian AMI lookup into a script (latest ID only → variable → heredoc file); the key-import script |
| [GitLab: aws-cli-exercise-start](https://gitlab.com/cit_3640/aws-cli-exercise-start) | In-class lab: complete `create-instance` (`run-instances`, public IP, heredoc). `create-vpc` is the CLI version of the Week 4 public-subnet layout |
| `aws-ec2.md` | Where the SSH key you're importing was created (Week 3) |

---

## Practical Takeaways — Why This Matters

- **Repeatability beats memory.** A 20-line script that's been tested is more reliable than remembering a dozen console clicks during an outage.
- **Strict mode prevents silent disasters.** Without `set -e`, a failed command can let the script keep going and create (or delete) the wrong things.
- **Idempotency is a core DevOps idea.** Checking "does this already exist?" before creating it means you can safely run a script twice — the same idea Terraform/OpenTofu is built on.
- **`--query` makes AWS composable.** Pulling out a single ID lets you chain commands: find the AMI → launch an instance → tag it, all in one script.
- **Data files are the glue between scripts.** `create-vpc` writes `infrastructure_data` with a heredoc; `create-instance` sources it. Week 7's EFS lab does the same with `efs_data` / `mount_data`. Keep **`bcitkey`**.
- **The midterm Bash trio:** `$(cmd)` captures stdout; `cat > file <<EOF` writes expanded variables; `if` branches on exit codes (`[[ ]]` tests or a silent `aws` command).

---

## Knowledge Check

**Q1 (Multiple choice).** Why does the course warn against installing the AWS CLI with your distro's package manager?

- A) Package managers can't install command-line tools
- B) The packaged version is often v1 or an outdated v2
- C) The packaged version only works with the root user
- D) It installs the CLI to `~/.aws`

**Q2 (Multiple choice).** You run `aws login` and choose `us-west-2`. Where is that region setting saved?

- A) `~/.ssh/config`
- B) `/etc/aws/region`
- C) `~/.aws/config`
- D) In your IAM user's settings in the AWS console

**Q3 (Code reading).** What exactly does this command print? Explain each part of the query.

```bash
aws ec2 describe-key-pairs \
  --query 'KeyPairs | sort_by(@, &CreateTime) | [-1].KeyName' \
  --output text
```

**Q4 (Fill in the blank).** In the key-import script:
- `set -euo pipefail`: `-e` makes the script ________ when a command fails; `-u` makes using an ________ variable an error; `pipefail` makes a pipeline fail if ________ command in it fails.
- In `if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null`, the `&>/dev/null` discards both ________ and ________, so the `if` only looks at the command's ________.

**Q5 (Scenario).** This is the exercise from `aws-cli-exercise.md`. Starting from the Debian AMI lookup command, write a Bash script that (1) gets **only the most recent** AMI ID, (2) stores it in a variable with command substitution, and (3) writes `debian_ami=<id>` to a file using a heredoc. Which part of the original command do you change, and why?

**Q6 (Code reading).** For each `if` below, say when the `then` branch runs.

```bash
if [[ $# -ne 1 ]]; then err "need one arg"; fi
if [[ ! -f "$1" ]]; then err "not a file"; else public_key_file="$1"; fi
if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null; then err "exists"; fi
if [[ -z "$availability_zone" || "$availability_zone" == "None" ]]; then exit 1; fi
```

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — B).** Many distros (Debian included) only have v1, or an old v2, in their repos. The notes recommend the official install script; Fedora 44 is the exception with a recent package.

**Q2 — C) `~/.aws/config`.** It's a plain-text INI-style file you can edit later. Short-term credentials are also stored under `~/.aws/`.

**Q3** — It prints the **name of the most recently created key pair** as plain text.
- `KeyPairs` — take the list of key pairs
- `| sort_by(@, &CreateTime)` — sort that list (`@`) by creation time, oldest → newest
- `| [-1]` — take the last element (the newest)
- `.KeyName` — return only its name
- `--output text` — no JSON quotes, so it's easy to use in a script

**Q4** — **exit**; **unset** (undefined); **any**. Then: **stdout**; **stderr**; **exit code** (success means the key exists, which triggers the error).

**Q5** — Change the **`--query`** so it sorts by date and takes only the last element's ID, instead of returning every `[ImageId,Name,CreationDate]` row:

```bash
#!/usr/bin/env bash

set -euo pipefail

debian_ami=$(aws ec2 describe-images \
    --owners 136693071363 \
    --filters \
        "Name=name,Values=debian-13-amd64-*" \
        "Name=architecture,Values=x86_64" \
        "Name=root-device-type,Values=ebs" \
        "Name=free-tier-eligible,Values=true" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
    --output text)

cat > ami_data <<EOF
debian_ami=${debian_ami}
EOF
```

- `sort_by(Images, &CreationDate)` sorts oldest → newest, and `[-1].ImageId` picks just the newest ID.
- `$( … )` is command substitution: it captures the output into `debian_ami`.
- `cat > ami_data <<EOF … EOF` is the heredoc; `${debian_ami}` is expanded because the `EOF` delimiter isn't quoted.
- `--owners 136693071363` stays: it's Debian's official account ID, which the notes say to verify by hand on the Debian wiki.

**Q6**
1. `then` when you did not pass exactly one argument.
2. `then` when `$1` is missing or not a regular file; `else` (assign `public_key_file`) only when the file exists.
3. `then` when `describe-key-pairs` **succeeds** — the key already exists. Missing key → non-zero exit → skip `then` and import. `&>/dev/null` hides output so only the exit code matters.
4. `then` when the AZ variable is empty **or** AWS returned the text `None`.

</details>

---

## Multiple-Choice Quiz (15 Questions)

One correct answer per question. Try all 15 before opening the key.

**1.** Which list contains only valid values for the `--output` option?

- A) `json`, `yaml`, `text`, `table`
- B) `json`, `xml`, `csv`, `text`
- C) `json`, `yaml`, `html`, `table`
- D) `json`, `text`, `csv`, `table`

**2.** What query language does the `--query` option use?

- A) SQL
- B) jq
- C) XPath
- D) JMESPath

**3.** Which command prints the name of **every** key pair in your account as plain text?

- A) `aws ec2 describe-key-pairs --query 'KeyPairs[0].KeyName' --output text`
- B) `aws ec2 describe-key-pairs --query 'KeyPairs[*].KeyName' --output text`
- C) `aws ec2 list-key-pairs --output text`
- D) `aws ec2 describe-key-pairs --key-names '*' --output text`

**4.** In the command below, what role does `ec2` play?

```bash
aws ec2 describe-key-pairs --output text
```

- A) Base command
- B) Sub-command (the operation)
- C) Top-level command (the service)
- D) Option

**5.** Why does `import-key-pair` use `fileb://` instead of `file://` for `--public-key-material`?

- A) `fileb://` reads the file as raw binary with no encoding, which the key material requires
- B) `fileb://` uploads the file to an S3 bucket first
- C) `fileb://` encrypts the file before sending it to AWS
- D) `file://` only works for files in the current directory

**6.** The variable `region` is never set anywhere. What happens when you run this script?

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "start"
echo "Region: $region"
echo "done"
```

- A) It prints `start`, `Region: ` and `done`
- B) It prints `start`, then stops with an error about the unset variable `region`; `done` is never printed
- C) Bash refuses to run the script at all, so nothing is printed
- D) It prints `start`, `Region: us-west-2` and `done`, using the region in `~/.aws/config`

**7.** You run the key-import script from this guide with **no arguments**: `./script`. What happens?

- A) It imports `~/.ssh/aws.pub` by default
- B) It prints "Path to public key for import is incorrect; file does not exist."
- C) It prints "Script requires the path to the public key file you would like to import." to stderr and exits with status 1
- D) The AWS CLI prints an error about a missing `--public-key-material` value

**8.** What does the file `settings` contain after this runs?

```bash
latest="bcit-demo"
cat > settings <<EOF
latest_key=${latest}
EOF
```

- A) `latest_key=${latest}`
- B) `latest_key=bcit-demo`
- C) `latest_key=`
- D) Nothing; the text is printed to the terminal instead

**9.** What does this command print?

```bash
aws ec2 describe-key-pairs \
  --query 'KeyPairs | sort_by(@, &CreateTime) | [0].KeyName' \
  --output text
```

- A) The name of the newest key pair
- B) Every key pair name, sorted from oldest to newest
- C) The key pair name that comes first alphabetically
- D) The name of the oldest key pair

**10.** You're working inside a Linux VM and need to authenticate the AWS CLI. Which command does the guide recommend?

- A) `aws login --remote`
- B) `aws login --profile remote`
- C) `aws --version`
- D) `aws help login`

**11.** You installed the CLI with the official install script, but typing `aws` gives `command not found`. What's the fix?

- A) Reinstall it with your distro's package manager
- B) Run `aws login` first
- C) Run `complete -C aws_completer aws`
- D) Add `$HOME/.local/bin` to your `PATH`

**12.** You run the key-import script successfully, then run it a **second time** with the same public key. What happens on the second run?

- A) AWS creates a second key pair named `bcitkey`
- B) The existing `bcitkey` is overwritten with the new material
- C) The script prints that key pair `bcitkey` already exists and exits before trying to import
- D) `set -e` makes the script crash with a raw AWS error from `describe-key-pairs`

**13.** A classmate runs the import script as `./script ~/.ssh/aws`. What is wrong?

- A) Nothing; the script accepts either key file
- B) `~/.ssh/aws` is the private key; the script imports a public key, so pass `~/.ssh/aws.pub`
- C) The path must start with `fileb://` on the command line
- D) The script needs two arguments: the key name and the path

**14.** A classmate suggests running `aws login` as the **root user**, "because the CLI needs full permissions." What does the guide say?

- A) Sign in as your IAM user from Week 2, never root; `aws login` gives you short-term credentials
- B) Use root, because IAM users can't use the CLI
- C) Use root, but only together with `aws login --remote`
- D) Create long-lived access keys for root and paste them into `~/.aws/config`

**15.** In the `err()` function, what does `>&2` do?

```bash
echo -e "\033[1;31m ERROR:\033[0m ${error_message}" >&2
```

- A) Writes the message to a file named `2`
- B) Exits the script with status 2
- C) Sends the message to stderr instead of stdout
- D) Runs `echo` in the background

**16.** What does `instance_data` contain after this, if `instance_id=i-abc`?

```bash
cat > instance_data <<'EOF'
instance_id=$instance_id
EOF
```

- A) `instance_id=i-abc`
- B) `instance_id=$instance_id`
- C) An empty file
- D) The script errors because `EOF` is quoted

**17.** Why does the AMI-lookup exercise insist on `--output text` inside `debian_ami=$(aws …)`?

- A) JSON is not allowed in Bash variables
- B) So the variable holds a bare AMI ID, not a quoted JSON string that would break `--image-id`
- C) `--output text` is required for `--query` to work
- D) It writes the value to `ami_data` automatically

**18.** `key_name=bcitkey` is already in AWS. What does this `if` do?

```bash
if aws ec2 describe-key-pairs --key-names "$key_name" &>/dev/null; then
  err "already exists"
fi
echo "importing"
```

- A) Prints `importing` because a successful describe is ignored under `set -e`
- B) Runs `err` and never prints `importing`, because a 0 exit from `describe-key-pairs` makes `if` true
- C) Crashes with a raw AWS error; `set -e` fires before `if` can run
- D) Prints `importing` because `&>/dev/null` makes the command always look like a failure

<details>
<summary><strong>Multiple-Choice Answer Key (click to expand)</strong></summary>

1. **A.** The guide lists `json` (the default), `yaml`, `text` and `table`. XML, CSV and HTML aren't output formats.
2. **D.** `--query` uses **JMESPath**. `jq` is a separate command-line JSON tool, not what the CLI uses for `--query`.
3. **B.** `KeyPairs[*].KeyName` takes the `KeyName` of every item. `KeyPairs[0]` returns only the first item, and the CLI uses `describe-…` sub-commands, not `list-key-pairs`.
4. **C.** `aws` is the base command, `ec2` is the top-level command (the service), `describe-key-pairs` is the sub-command, and `--output text` is an option.
5. **A.** `fileb://` reads the file as **raw binary** without the CLI's normal parameter encoding, which the key material needs. `file://` reads the file too, but applies that encoding.
6. **B.** `set -u` makes using an unset variable an error, and `-e` stops the script. `start` has already printed, but `done` never runs. Bash variables don't read from `~/.aws/config`.
7. **C.** The `[[ $# -ne 1 ]]` check fails first, so `err` prints that message to stderr and calls `exit 1`. The "file does not exist" check is never reached.
8. **B.** The heredoc **expands variables** because the `EOF` delimiter isn't quoted, so `${latest}` becomes `bcit-demo`.
9. **D.** `sort_by(@, &CreateTime)` sorts oldest to newest, so `[0]` is the **oldest** key. The newest would be `[-1]`, as in the guide's example.
10. **A.** `aws login` opens a browser; the guide says to use `aws login --remote` inside a VM. `--profile` selects a set of credentials and config; it doesn't change how the login works.
11. **D.** The install script puts `aws` in `~/.local/bin`, so that directory has to be on your `PATH`. Reinstalling from the distro repo would likely give you v1 or an old v2.
12. **C.** The idempotency guard runs `describe-key-pairs` first. If the key exists, the command succeeds and `err` stops the script before `import-key-pair` runs. Commands used as an `if` condition don't trigger `set -e`, so option D doesn't happen.
13. **B.** The script imports a **public** key, so pass the `.pub` file and never upload your private key. `fileb://` is already added inside the script.
14. **A.** The guide says to sign in as your **IAM user, never root**. `aws login` gives **short-term credentials**, so there are no long-lived access keys to leak.
15. **C.** `>&2` redirects the output to **stderr**, which is where error messages belong. `exit 1` on the next line is what sets the exit status.
16. **B.** Quoted `'EOF'` disables expansion, so the dollar-sign text is written as-is. Unquoted `<<EOF` is what the labs need so `source` can load a real ID.
17. **B.** `--query` still works with JSON; `text` is so command substitution captures `ami-…` with no quotes or brackets.
18. **B.** `if cmd` is true when `cmd` exits 0. An existing key makes describe succeed, so `err` runs. `set -e` does not abort a command used as an `if` condition. `&>/dev/null` only hides output.

</details>

---

## Important Paths to Remember

### Where the AWS CLI lives and stores its settings

| Path | What it is |
| ---- | ---------- |
| `~/.local/bin` (`$HOME/.local/bin`) | Where the v2 install script puts `aws`. Must be on your **`PATH`** |
| `~/.aws/` | The CLI's config and credentials directory (INI format, supports **profiles**) |
| `~/.aws/config` | Plain-text config — holds the **region** (`us-west-2`) you entered during `aws login` |
| `~/.aws/` (credential files) | **Short-term credentials** created by `aws login` — you don't edit them by hand |
| `/etc/bash_completion.d` or `/usr/local/etc/bash_completion.d` | Alternative place for the `aws_bash_completer` file (instead of `complete -C aws_completer aws`) |

### Paths the scripts use

| Path | What it is |
| ---- | ---------- |
| `~/.ssh/aws.pub` | The **public** key passed to `import-key-pair` — never the private `~/.ssh/aws` |
| `fileb://~/.ssh/aws.pub` | `fileb://` = read the file as **raw binary** (needed for key material) |
| `file://cloud-init.yaml` | `file://` = read as **text** (used for `--user-data`) |
| `key_data` | AWS's response from the key-import script, written in the **directory you run it from** |
| `ami_data` | Heredoc output holding the newest Debian AMI ID |
| `infrastructure_data` | Written by `create-vpc` (`vpc_id`, `subnet_id`, `igw_id`, …); **`source`d** by `create-instance` |
| `instance_data` | IDs/IPs of the launched instance |
| `/dev/null` | The "black hole" — `&>/dev/null` discards stdout **and** stderr so only the exit code matters |
| `/usr/bin/env bash` | The portable shebang (`#!/usr/bin/env bash`) — finds `bash` wherever it's installed |

### Identifiers

| Value | What it is |
| ----- | ---------- |
| `136693071363` | AWS account that publishes the official **Debian** AMIs (owner filter in the AMI lookup) |
| `bcitkey` | The key pair name created by the import script and reused in Weeks 7 and 9 |


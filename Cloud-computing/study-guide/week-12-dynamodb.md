# Week 12 — Amazon DynamoDB (with OpenTofu and the AWS CLI)

> **Flipped material (`README.md`):** all videos in **Lesson 16, Amazon DynamoDB**, from *AWS Foundations* by Chad Smith (O'Reilly). The videos aren't in this repo, so this guide is built from `dynamodb.md`, the lab, and AWS's DynamoDB docs. Sections marked **(supplementary)** go beyond the course notes. They're standard DynamoDB facts the video is likely to cover, but treat the notes and lab as the priority.
> **Lab resource:** `dynamodb.md`. **Lab:** [GitLab: opentofu-dynamodb](https://gitlab.com/cit_3640/opentofu-dynamodb), a `ComicCollection` table built with OpenTofu and filled and searched with AWS CLI scripts.

## Learning Objectives

By the end of this week you should be able to:

1. **Describe DynamoDB**: serverless, fully managed, distributed **NoSQL**, with single-digit-millisecond performance.
2. **Explain tables, items and attributes**, and why DynamoDB tables are **not** like SQL tables.
3. **Explain the primary key** (partition key, plus an optional sort key) and how the partition key is hashed to choose a partition.
4. **Explain a Global Secondary Index (GSI)** and when you need one.
5. **Know the data types** (`S`, `N`, `B`, `BOOL`, `NULL`, `SS`, `NS`, `BS`, `L`, `M`) and that OpenTofu `attribute` blocks only use `S`, `N` and `B`.
6. **Choose a billing mode** (`PROVISIONED` vs `PAY_PER_REQUEST`).
7. **Read the lab's OpenTofu table and CLI scripts** (`put-item`, `query`, `scan`).

---

## Key Concepts & Deep Dive

### 1. What DynamoDB is (`dynamodb.md`)

> "… a **serverless, fully managed, distributed NoSQL database** with **single-digit millisecond performance at any scale**."

- Built **by Amazon for Amazon.com** (and still used there) to handle **very large volumes of traffic**.
- **Serverless / managed:** you **don't provision a database server**. You **provision tables**. No instances, patching or OS (compare RDS or a database on EC2).
- In OpenTofu, a table is an **`aws_dynamodb_table`** resource.
- The lab uses **one table**. In real apps you can (and often should) use several tables to organize data.

**SQL vs DynamoDB in one table:**

| | Relational (SQL) | **DynamoDB (NoSQL)** |
| - | ---------------- | -------------------- |
| Schema | Fixed columns for every row | **Only the key attributes are fixed**; each item can have different attributes |
| Scaling | Usually vertical (bigger server) | **Horizontal**, partitions spread across many servers automatically |
| Query style | Flexible SQL, joins | Access by **key** (and indexes); no joins |
| Server | You (or RDS) run a database instance | **Serverless** — you only create tables |

### 2. Use cases (AWS examples in `dynamodb.md`)

| Industry | What DynamoDB does | Why it fits |
| -------- | ------------------ | ----------- |
| **Financial services** | Live trading and routing, loan management, token generation, **transaction ledgers** | **Global tables** serve fast local reads/writes in chosen Regions; **ACID transactions** across one or more tables; strict availability; no manual scaling, versioning or licensing |
| **Gaming** | **Game state, player data, session history, leaderboards** | Scale-out architecture; scales **in and out (to zero, no cold start)** with player load |
| **Streaming / media** | **Metadata index** for content, content management, near-real-time sports stats, **watchlists and bookmarks**, billions of events for **recommendations** | Scalability, performance, resiliency |

> **What DynamoDB is *not* for:** storing big files such as the movies themselves. Items have a size limit (400 KB, supplementary), so large media goes in **S3** (Week 7), with DynamoDB holding the **metadata** (title, S3 key, who watched it).

### 3. Tables, items and attributes

```
Table: People
┌──────────────┬──────────┬───────────┬──────────┬──────────────────────────────┐
│ PersonID (PK)│ LastName │ FirstName │ Phone    │ Address (Map)                │
├──────────────┼──────────┼───────────┼──────────┼──────────────────────────────┤
│ 101          │ Smith    │ Fred      │ 555-4321 │ —                            │
│ 102          │ Jones    │ Mary      │ —        │ {Street, City, State, ZIP}   │
└──────────────┴──────────┴───────────┴──────────┴──────────────────────────────┘
```

| Term | Course definition |
| ---- | ----------------- |
| **Table** | A **collection of items**. Don't compare it to a SQL table |
| **Item** | A **collection of attributes** (one "thing", e.g. one person) |
| **Attribute** | A **key-value pair**, e.g. `"PersonID": 101` |

From the notes' People example:

- Fred has a `Phone`; Mary doesn't but has an `Address`. **Items in the same table can have different attributes.**
- Mary's `Address` is a **nested map** (Street, City, State, ZIPCode). Attributes can be nested.
- In the lab, `siktc2.json` has an extra **`Importance`** attribute that no other comic has, and it inserts fine.

### 4. The primary key

- **Required.** It **uniquely identifies each item** in the table.
- Made of:
  1. **Partition key** (required), a.k.a. **hash key**.
  2. **Sort key** (optional), a.k.a. **range key**.
- DynamoDB feeds the **partition key value into an internal hash function**. The **output decides which partition** (physical storage inside DynamoDB) stores the item.
- With **only a partition key**, **no two items can have the same partition key value**.

| Primary key type | Uniqueness rule | Example |
| ---------------- | --------------- | ------- |
| **Simple** (partition key only) | Each partition key value is unique | `ComicID` (a UUID) in the lab |
| **Composite** (partition + sort) | The **combination** must be unique; many items can share a partition key | `PlayerID` + `GameDate` for a player's session history |

**Choosing a partition key:** pick an attribute with **many distinct values** that spreads requests **evenly** (user IDs, UUIDs). A low-variety key (like `Publisher` with three values) sends most traffic to a few partitions (a **hot partition**). Add a **sort key** when you want to store several related items under one partition key and **query them in order or by range** (e.g. all orders for one customer, sorted by date).

> **Lab connection:** the lab uses `ComicID`, generated with **`uuidgen`**, as the partition key. Every comic gets a unique, evenly-hashed key, even two issues of the same series.

### 5. Global Secondary Index (GSI)

- Lets you **query a table using an attribute other than its primary key**.
- **Automatically maintained** by DynamoDB as you add, update or delete items.
- Course example: a students table keyed on student ID. To find a student **by name** without **scanning the entire table**, add a GSI on the name, then **query** by name.

Lab GSI:

| Index name | Partition key | Sort key | Projection |
| ---------- | ------------- | -------- | ---------- |
| `SeriesIndex` | `Series` | None | **`ALL`** (returns the full item) |

**Projection** decides which attributes are copied into the index. `ALL` means a query on the index returns **every attribute** of the matching items.

**Supplementary index facts:**

| | **GSI** | **LSI** (Local Secondary Index) |
| - | ------- | ------------------------------- |
| Partition key | **Different** from the table's | **Same** as the table's |
| Sort key | Any attribute (optional) | A **different** sort key (required) |
| When created | **Any time** | **Only at table creation** |
| Consistency | Eventually consistent reads only | Eventual or strong |

### 6. Query vs Scan

| | **Query** | **Scan** |
| - | --------- | -------- |
| How | Uses a **key condition** on the partition key (of the table **or an index**) | Reads **every item** in the table |
| Speed and cost | Fast, reads only matching items | Slow and expensive on big tables |
| Lab script | `search_comic` (query on `SeriesIndex`) | `list_all_comics` |

This is exactly why the GSI exists: without `SeriesIndex`, finding comics by series would need a **scan**.

### 7. Data types

| Type | Meaning | Example |
| ---- | ------- | ------- |
| `S` | String | `"user123"` |
| `N` | Number | `2500` |
| `B` | Binary | Binary data |
| `BOOL` | Boolean | `true` / `false` |
| `NULL` | Null | `null` |
| `SS` | String set | `["red", "blue"]` |
| `NS` | Number set | `[1, 2, 3]` |
| `BS` | Binary set | Binary values |
| `L` | List | `["Chess", 2500]` |
| `M` | Map | `{"level": 5}` |

> ⚠️ **OpenTofu / Terraform note:** the table's **`attribute` blocks only support `S`, `N` and `B`**. You only declare attributes used in **keys** (the table key and index keys). Other attributes and other types (like `BOOL` for `Graded`) are written with the items, not declared in the table.

**Low-level JSON format.** The AWS CLI sends items in **DynamoDB JSON**, where every value is wrapped in its type:

```json
{
  "ComicID": { "S": "3f1c…" },
  "Series":  { "S": "Radiant Black" },
  "Graded":  { "BOOL": false }
}
```

Numbers are sent **as strings** inside `N`: `{"N": "2500"}`.

### 8. Billing mode

| Mode | AWS recommends it for | Capacity |
| ---- | --------------------- | -------- |
| **`PROVISIONED`** | **Predictable** workloads | You set read/write capacity (read and write capacity units) |
| **`PAY_PER_REQUEST`** (on-demand) | **Unpredictable** workloads | Pay per request; scales automatically. **The lab uses this** |

The billing mode **can be changed later**.

**Supplementary capacity facts:** 1 **RCU** (read capacity unit) = one strongly consistent read per second of up to **4 KB** (or two eventually consistent reads). 1 **WCU** (write capacity unit) = one write per second of up to **1 KB**. Reads are **eventually consistent by default**; you can ask for **strongly consistent** reads on the table (not on a GSI).

### 9. Other DynamoDB features (supplementary)

| Feature | What it does |
| ------- | ------------ |
| **Global tables** | Multi-Region, multi-active replication (mentioned in the notes' financial use case) |
| **Transactions** | ACID all-or-nothing across items/tables (mentioned in the notes) |
| **TTL** (time to live) | Automatically deletes items after a timestamp, e.g. old sessions |
| **Streams** | An ordered log of item changes that can trigger **Lambda** |
| **DAX** | In-memory cache for microsecond reads |
| **Backups / PITR** | On-demand backups and point-in-time recovery |
| **Encryption at rest** | Always on, with KMS keys (Week 2 listed DynamoDB among KMS-encrypted services) |

### 10. The lab table in OpenTofu (`opentofu-dynamodb`)

Table design from the lab README:

| Attribute | Data type | Key type |
| --------- | --------- | -------- |
| `ComicID` | String (UUID) | **Partition key** |
| `Series` | String | **GSI partition key** |
| `DatePurchased`, `Volume`, `IssueNumber`, `Publisher`, `PublicationDate`, `CGC` | String | Regular |
| `Graded` | Boolean | Regular |

The starter resource and what each piece means:

```hcl
resource "aws_dynamodb_table" "comic_collection" {
  name         = "ComicCollection"
  billing_mode = "PAY_PER_REQUEST"

  hash_key = #TODO, the partition key

  # TODO: an attribute { name = ..., type = ... } for the partition key
  # TODO: an attribute { ... } for the GSI partition key

  global_secondary_index {
    name            = "SeriesIndex"
    projection_type = "ALL"

    key_schema {
      attribute_name = #TODO, the GSI partition key
      key_type       = "HASH"
    }
  }

  # lifecycle {
  #   prevent_destroy = true
  # }

  # TODO: tags Name / Environment / ManagedBy
}
```

| Piece | Meaning |
| ----- | ------- |
| `hash_key` | The table's **partition key** attribute name (`range_key` would be the sort key) |
| `attribute { name, type }` | Declares a **key attribute** and its type (`S`, `N` or `B`). Only the attributes used as table or index keys |
| `global_secondary_index` | The GSI: its **name**, **projection** and **key schema** |
| `key_type = "HASH"` | HASH = **partition key**; RANGE = **sort key** |
| `lifecycle { prevent_destroy = true }` | Commented out in the lab. In production it stops OpenTofu from **destroying** the table (and all its data) because of a config change |
| TODO tags | `Name = "ComicCollection"`, `Environment = "Testing"`, `ManagedBy = "OpenTofu"` (a `ManagedBy` tag tells people not to edit the resource by hand) |

> ⚠️ Declaring an `attribute` that isn't used as any key or index key causes an error. Declare **only** key attributes.

The lab's outputs show the table **ARN** and the index name, with a TODO to add the **table name** (Week 11 outputs).

### 11. The lab scripts (AWS CLI + `jq`)

All scripts use `set -euo pipefail`, `TABLE_NAME="ComicCollection"` and `REGION="us-west-2"`, and need **`jq`** (`sudo apt install jq`). They use the same credentials as OpenTofu (Week 10 `aws configure`).

**`add_comic <comic.json>`** — adds one comic:

```bash
COMIC_ID=$(uuidgen)                        # unique partition key

ITEM=$(jq -c --arg id "$COMIC_ID" '
  { ComicID: {S: $id} } +
  with_entries(
    .value |= (
      if type == "string" then {S: .}
      elif type == "boolean" then {BOOL: .}
      elif type == "number" then {N: tostring}
      elif . == null then {NULL: true}
      else error("Unsupported JSON attribute type")
      end
    )
  )
' "$JSON_FILE")

aws dynamodb put-item --table-name "$TABLE_NAME" --region "$REGION" --item "$ITEM"
```

- Checks that there is **exactly one argument** and that it's a **file** (same `if` patterns as Week 5).
- `jq` converts plain JSON (`"Graded": false`) into **DynamoDB JSON** (`"Graded": {"BOOL": false}`), and numbers become `{"N": "…"}` strings.
- **`put-item`** writes the item.

**`search_comic <Series>`** — query the GSI:

```bash
aws dynamodb query \
  --table-name "$TABLE_NAME" \
  --index-name "$INDEX_NAME" \
  --key-condition-expression "#series = :series" \
  --expression-attribute-names '{"#series":"Series"}' \
  --expression-attribute-values "$(jq -n --arg series "$SERIES" '{":series": {S: $series}}')"
```

| Piece | Meaning |
| ----- | ------- |
| `--index-name SeriesIndex` | Query the **GSI** instead of the table's primary key |
| `--key-condition-expression "#series = :series"` | The key condition: GSI partition key **equals** a value |
| `#series` | An **attribute-name placeholder** (protects against names that are **reserved words**) |
| `:series` | An **attribute-value placeholder**, typed as `{S: …}` |
| Comment in the script | **Queries are case sensitive**: `"radiant black"` won't match `"Radiant Black"` |

**`list_all_comics`** — `aws dynamodb scan` reads every item, and `jq` prints each one's attributes or `No comics found.`

**Demo:** run `add_comic` and `search_comic`. **Submit** a Sourcehut repo with the given `README.md` text, `.gitignore`, `short-answers.md`, `opentofu/main.tf`, and the `scripts/` folder (all scripts and JSON files).

The short answers ask you to explain **primary keys** (2–3 paragraphs), **GSIs**, **attributes** (and whether all of them must be declared when you create the table), **choosing a partition key and when to use a sort key**, and which **streaming-app features** fit DynamoDB (watch-later list, storing movies, recommendations from metadata). Sections 2–5 and 7 above cover everything you need.

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/dynamodb.md` | Definition, "provision tables, not a database", use cases, table/item/attribute, primary key and hashing, GSI, data types, OpenTofu `attribute` note, billing modes |
| `3640-f26/assets/dynamodb.png` | Diagram of a table with items and attributes |
| [GitLab: opentofu-dynamodb](https://gitlab.com/cit_3640/opentofu-dynamodb) `main.tf` | `aws_dynamodb_table`, `hash_key`, `attribute`, `global_secondary_index` + `key_schema`, `prevent_destroy` |
| `opentofu-dynamodb/scripts/` | `add_comic` (`uuidgen`, `jq`, `put-item`), `search_comic` (`query` on the GSI), `list_all_comics` (`scan`), four comic JSON files |

---

## Practical Takeaways — Why This Matters

- **Design for your queries.** In DynamoDB you choose keys and indexes based on **how you'll look data up**. If you'll search by series, you need a key or index on `Series`, or you're stuck scanning.
- **Serverless databases change operations.** No servers to patch or resize; `PAY_PER_REQUEST` scales from zero to huge. Compare that with running your own database on EC2.
- **Put big blobs in S3, metadata in DynamoDB.** That's how streaming services and many web apps are built.
- **`prevent_destroy` protects data.** A careless `tofu apply` that replaces a table would delete every item in it. Production tables should be protected.
- **Weeks 5, 10 and 12 come together.** OpenTofu builds the table, Bash + AWS CLI + `jq` read and write it, and the patterns (`$( )`, argument `if`s, `set -euo pipefail`) are the same ones from the midterm.

---

## Knowledge Check

**Q1 (Multiple choice).** What do you provision when you use DynamoDB?

- A) A database server on EC2
- B) A database cluster with a chosen instance size
- C) Tables
- D) An EBS volume for the data

**Q2 (Multiple choice).** A table has **only a partition key**. What must be true?

- A) Two items can share a partition key value if their other attributes differ
- B) No two items can have the same partition key value
- C) Every item must have exactly the same attributes
- D) The partition key must be a number

**Q3 (Fill in the blank).** DynamoDB feeds the ________ key's value into an internal ________ function, and the result decides which ________ stores the item. In OpenTofu, the table's partition key is set with the ________ argument.

**Q4 (Code reading).** In `search_comic`, what do `#series` and `:series` stand for, and why does the script search `SeriesIndex` instead of the table itself? What happens if you search for `radiant black`?

**Q5 (Scenario).** You're designing a streaming service. Which of these belong in DynamoDB and which don't, and where would the others go? (a) each user's watch-later list, (b) the movie files, (c) metadata used to generate recommendations.

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — C) Tables.** DynamoDB is serverless and fully managed, so you don't provision a database. Options A, B and D describe self-managed or RDS-style databases.

**Q2 — B).** With a simple primary key (partition key only), each partition key value must be unique. Items **can** have different attributes, so C is wrong, and the key can be `S`, `N` or `B`.

**Q3** — **partition**; **hash**; **partition** (physical storage); **`hash_key`**.

**Q4** — `#series` is an **attribute-name placeholder** for `Series`, and `:series` is an **attribute-value placeholder** for the value you typed (as `{S: …}`). The table's primary key is `ComicID`, so you can't query by series on the table itself; the **GSI `SeriesIndex`** uses `Series` as its partition key, which allows a fast **query** instead of a full **scan**. Searching `radiant black` returns **no comics**, because queries are **case sensitive** and the stored value is `Radiant Black`.

**Q5** — (a) **Yes**: watchlists and bookmarks are an AWS-listed streaming use case. (b) **No**: large files go in **S3** (DynamoDB items are small), and DynamoDB can store the S3 key and other metadata. (c) **Yes**: the notes list DynamoDB as a **metadata index** and as processing billions of daily events for **recommendations**.

</details>

---

## Multiple-Choice Quiz (15 Questions)

One correct answer per question. Try all 15 before opening the key.

**1.** How does the course describe DynamoDB?

- A) A managed relational database for SQL workloads
- B) A serverless, fully managed, distributed NoSQL database with single-digit millisecond performance
- C) An object storage service for large files
- D) A data warehouse for analytics

**2.** In DynamoDB, what is an **item**?

- A) A collection of attributes
- B) A collection of tables
- C) A single key-value pair
- D) An index on a table

**3.** In DynamoDB, what is an **attribute**?

- A) A whole row of a SQL table
- B) A physical partition
- C) A key-value pair, such as `"PersonID": 101`
- D) A billing setting

**4.** What makes up the primary key of a DynamoDB table?

- A) A partition key and a required sort key
- B) Any two attributes you choose
- C) Only a sort key
- D) A partition key and an optional sort key

**5.** What does a **Global Secondary Index** let you do?

- A) Query the table using an attribute other than its primary key
- B) Replicate the table to other Regions
- C) Encrypt the table
- D) Change the billing mode

**6.** Which statement about GSIs is correct according to the notes?

- A) You must update the GSI by hand whenever you add an item
- B) DynamoDB maintains GSIs automatically when items are added, updated or deleted
- C) A GSI can only use the table's partition key
- D) A GSI makes scans faster

**7.** Which types can you use in an OpenTofu `aws_dynamodb_table` **`attribute`** block?

- A) Any of the ten DynamoDB types
- B) Only `S`
- C) `S`, `N` and `B`
- D) `BOOL`, `L` and `M`

**8.** In the lab, `Graded` is a Boolean. How is it handled?

- A) It must be declared in an `attribute` block with type `BOOL`
- B) It's written as part of each item (`{"BOOL": false}`) and not declared in the table
- C) It must be converted to a number first
- D) Booleans aren't supported in DynamoDB

**9.** Which billing mode does AWS recommend for **unpredictable** workloads?

- A) `PROVISIONED`
- B) `RESERVED`
- C) `SPOT`
- D) `PAY_PER_REQUEST`

**10.** Which statement about the billing mode is true?

- A) It can be changed later
- B) It can never be changed after the table is created
- C) It only applies to GSIs
- D) It must match the EC2 pricing model

**11.** What does `projection_type = "ALL"` mean on the lab's GSI?

- A) The index includes every table in the account
- B) Queries on the index return the full item
- C) The index is replicated to all Regions
- D) All attributes must be declared in `attribute` blocks

**12.** In the lab's `global_secondary_index`, what does `key_type = "HASH"` mean?

- A) The attribute is encrypted
- B) The attribute is the index's sort key
- C) The attribute is the index's partition key
- D) The attribute is ignored

**13.** Which CLI command does `list_all_comics` use, and why is it the slower option on a large table?

- A) `query`, because it reads the whole index
- B) `get-item`, because it reads one item at a time
- C) `put-item`, because it rewrites every item
- D) `scan`, because it reads every item in the table

**14.** What does `lifecycle { prevent_destroy = true }` do on the table resource?

- A) Prevents OpenTofu from destroying the table, protecting its data
- B) Deletes items older than a set time
- C) Stops other users from reading the table
- D) Makes the table read-only

**15.** Why does `add_comic` run `uuidgen`?

- A) To encrypt the comic data
- B) To create the GSI
- C) To generate a unique `ComicID` partition key for each comic
- D) To convert JSON to DynamoDB JSON

<details>
<summary><strong>Multiple-Choice Answer Key (click to expand)</strong></summary>

1. **B.** That's the AWS description quoted in `dynamodb.md`. RDS is the managed relational option, and S3 is object storage.
2. **A.** An item is a collection of attributes (for example, one person).
3. **C.** An attribute is a key-value pair. `PersonID` is the notes' example.
4. **D.** Partition key (required) plus an optional sort key.
5. **A.** A GSI lets you query by another attribute, such as a student's name instead of their ID.
6. **B.** The notes say GSIs are **automatically maintained**.
7. **C.** The notes say OpenTofu's `attribute` block only supports `S`, `N` and `B`.
8. **B.** Only key attributes are declared. Other attributes and types are written with each item; `add_comic` turns booleans into `{BOOL: …}`.
9. **D.** AWS recommends `PAY_PER_REQUEST` for unpredictable workloads and `PROVISIONED` for predictable ones.
10. **A.** The notes say the billing mode "can be changed later."
11. **B.** The lab comment: "projection_type all, returns the full item when you search for the GSI."
12. **C.** `HASH` is the partition key; `RANGE` would be the sort key.
13. **D.** `scan` reads every item. `search_comic` uses `query` on the GSI, which only reads matching items.
14. **A.** `prevent_destroy` makes OpenTofu refuse any plan that would destroy the table. The lab notes it as a production safeguard.
15. **C.** The partition key must be unique for each item, and a UUID gives a unique, evenly spread key.

</details>

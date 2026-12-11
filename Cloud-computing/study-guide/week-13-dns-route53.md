# Week 13 — DNS & Amazon Route 53

> **Flipped material (`README.md`):** all videos in **Lesson 8, AWS DNS Solutions**, from *AWS Foundations* by Chad Smith (O'Reilly).
> **Lab resource:** `README.md` links **`dns.md` ("What is DNS")**, but that file **hasn't been published yet** (latest pull: Nov 28). This guide is built from the **Route 53 section of `chpater10`** (Ch 10, *The Core Networking Services*, already in this repo) plus standard DNS fundamentals marked **(supplementary)**. When `dns.md` appears, `git pull` in `3640-f26/` and check it against this guide.
> **Theory-focused version:** command examples have been trimmed. The concepts are all here; the full version is in the git history.
>
> **Exam format (week 10 onward):** same style as the AWS CLI weeks. Expect **“what does this record / policy do?”** or, at most, **fill in the blanks**. You will **not** have to write a configuration that creates a security group or an EC2 instance.

## Learning Objectives

By the end of this week you should be able to:

1. **Explain what DNS does** and walk through **name resolution** (resolver → root → TLD → authoritative).
2. **Read resource records** — name, type, value, TTL — and know the common types: **A, AAAA, CNAME, MX, TXT, NS, SOA**.
3. **Separate domain registration from DNS hosting**, and know Route 53 does both.
4. **Choose between public and private hosted zones.**
5. **Pick the right Route 53 routing policy** (Simple, Weighted, Latency, Failover, Geolocation, Multivalue Answer, Geoproximity) and the right **health check** type.
6. **Explain the Route 53 Resolver** and how DNS works between a VPC and an on-premises network.

---

## Key Concepts & Deep Dive

### 1. What DNS is for (`chpater10`)

**Route 53** is AWS's **global Domain Name System (DNS)** service. DNS's main job is to **translate human-readable domain names** (`example.com`) **into IP addresses**. That translation is **name resolution**.

> The name: DNS runs on **port 53** (UDP, and TCP for large responses) — hence *Route 53*. (supplementary)

#### How a lookup works

The chapter's simplified version: your computer asks its **configured DNS server**, which asks the domain's **authoritative DNS server** (the one in charge of that domain), which answers with the IP.

The full path (supplementary):

```
 Browser: "example.com?"
     │
     ▼
 ① Recursive resolver (your ISP, 8.8.8.8, or the VPC resolver) ── cached? → answer immediately
     │ not cached
     ├──► ② Root name server ─────────── "ask the .com TLD servers"
     ├──► ③ TLD name server (.com) ───── "ask example.com's name servers (NS records)"
     └──► ④ Authoritative name server ── "example.com A 93.184.216.34"   ← e.g. Route 53
     │
     ▼
 Resolver caches the answer for its TTL, then returns it to the browser
```

| Server | Role |
| ------ | ---- |
| **Recursive resolver** | Does the legwork for the client and **caches** answers |
| **Root servers** | Know where each **TLD**'s servers are |
| **TLD servers** (`.com`, `.org`, `.ca`) | Know which **name servers** are authoritative for each domain |
| **Authoritative server** | Holds the domain's actual **records** — this is what a **Route 53 hosted zone** is |

### 2. Resource records

DNS stores more than IPv4 addresses: **IPv6 addresses, mail servers, even arbitrary text**. For example, when you send email, DNS is how mail gets **routed to the right mail server** for the domain.

A **resource record** has several fields; the most important are **name, type and value**. Table 10.1 from the chapter:

| Name | Type | Value |
| ---- | ---- | ----- |
| `benpiper.com` | **A** — IPv4 address | `93.184.216.34` |
| `www.benpiper.com` | **A** — IPv4 address | `93.184.216.34` |
| `benpiper.com` | **MX** — mail exchange | `10 in1-smtp.messagingengine.com` |

In the MX record, `10` is the **priority** (lower is preferred).

**Common record types (supplementary beyond A and MX):**

| Type | Maps a name to | Example use |
| ---- | -------------- | ----------- |
| **A** | An **IPv4** address | `www → 52.89.72.172` |
| **AAAA** | An **IPv6** address | IPv6 version of A |
| **CNAME** | **Another name** (an alias) | `shop.example.com → my-alb-123.us-west-2.elb.amazonaws.com`. Not allowed at the zone apex (`example.com` itself) |
| **MX** | Mail servers, with priority | Email delivery |
| **TXT** | Arbitrary **text** | Domain ownership verification, SPF email rules |
| **NS** | The **name servers** authoritative for the zone | Created automatically in a Route 53 hosted zone |
| **SOA** | Start of authority: zone admin info and timers | Created automatically |
| **Alias** (Route 53 only) | An **AWS resource** (ALB, CloudFront, S3 website, another record) | Works **at the zone apex**, free queries for AWS targets, follows the resource's IP changes |

**TTL (time to live)** (supplementary): how many **seconds** resolvers may **cache** a record. Long TTL = fewer queries but slow changes; short TTL = changes spread fast. Lower the TTL before a planned migration.

> **Earlier-week links:**
> - Week 3 `aws-ec2.md`: you can put an **Elastic IP in a DNS record** so your domain points to your instance. The IP doesn't change, so the record stays valid.
> - Week 9: the ALB gives you a **DNS name**, not a fixed IP (ALBs have **no static IP**). Point your domain at it with a **CNAME** or, better, a Route 53 **alias** record.
> - Week 4: the VPC lab turned on **DNS hostnames**, so instances get DNS names inside the VPC.

### 3. Domain registration vs DNS hosting (`chpater10`)

**Registration** — a **public domain name** is one anyone on the internet can resolve. To keep names unique, you **register** it with a **domain registrar**, under a **top-level domain (TLD)** such as `.com`, `.net`, `.org`. **Route 53 is a registrar for hundreds of TLDs.**

- A registration is a **lease** of **1 to 10 years** (yearly increments). You can **renew yearly, indefinitely**.
- You can **transfer** a domain from another registrar to Route 53. A transfer **extends the registration by at least one year**.

**Registration ≠ DNS hosting.** Registering gives you control of the name, including the right to choose **who hosts its DNS**. The registrar and the DNS host **don't have to be the same company** (but often are). **Route 53 is both.**

### 4. Hosted zones

A **hosted zone** is the container for a domain's records.

| | **Public hosted zone** | **Private hosted zone** |
| - | ---------------------- | ----------------------- |
| Who can resolve it | **Anyone on the internet** | **Only resources inside the VPCs you associate** with it |
| Domain | A registered public domain | **Any name you like** (no registrar), e.g. `company.pri` |
| Created automatically? | **Yes**, if you register the domain through Route 53 | No — you create it and pick the VPCs |
| Typical use | Your website | `db.example.com` → the database's private IP, so apps don't hard-code IPs |

- **One private hosted zone can serve multiple VPCs.** For `company.pri` in two VPCs you need **one** zone, associated with both.
- Private zone names **aren't resolvable outside the selected VPCs**.

### 5. Routing policies (`chpater10`)

| Policy | What it does | Health checks? | Pick it when… |
| ------ | ------------ | -------------- | ------------- |
| **Simple** | Maps a name to a **single static value**. **The default** for new records | **No** — doesn't check if the resource is up | One server, nothing fancy |
| **Weighted** | Splits traffic by **ratio** (returns one record) | Yes | Send 10% (or 20%) to a new server; canary tests |
| **Latency** | Sends users to the **Region with the lowest latency** | Yes | Europeans → `eu-west-1`, Americans → `us-east-1`; **performance** |
| **Failover** | Routes to a **primary**, and to a **secondary** only if the primary is unavailable | Yes | Active-passive disaster recovery |
| **Geolocation** | Routes by the user's **continent, country or state** | Yes | Legal or language requirements per location |
| **Multivalue Answer** | Returns **all** healthy records, **sorted in random order** | Yes | Simple spreading across several healthy servers |
| **Geoproximity** | Routes by **how close** users are to a location | Yes | **Only via Traffic Flow** |

Chapter **exam essentials**:

- **All policies except Simple** can use health checks to **route around failures**.
- To send traffic to **any available resource**: **Failover, Weighted or Multivalue Answer**.
- If **performance** matters: **Latency**.
- To direct users by their **specific location**: **Geolocation**.

> **Geolocation vs Geoproximity:** Geolocation uses the user's **political location** (continent/country/state). Geoproximity uses **physical distance** to a resource and is only available through **Traffic Flow**.
>
> **Weighted vs Multivalue:** Weighted returns **a single** record chosen by ratio; Multivalue returns **all** records in **random order**.

### 6. Health checks (`chpater10`)

Health checks run every **10 or 30 seconds**. There are three kinds:

| Type | What it monitors |
| ---- | ---------------- |
| **Endpoint** | Connects to the endpoint over **HTTP, HTTPS or TCP**. Route 53 has health checkers in several Regions, so you can confirm it's reachable from around the world |
| **CloudWatch alarm** | The state of a **CloudWatch alarm**, e.g. treat a resource as unhealthy if latency or connection counts are high |
| **Calculated** | The status of **other health checks**, e.g. combine an endpoint check and a CloudWatch alarm check |

### 7. Traffic Flow and traffic policies

For complex public-zone routing, managing many records with different policies becomes an "administrative nightmare". **Traffic Flow** gives you a **visual editor** to diagram the routing.

- The diagram is a **traffic policy**; you attach it to a domain name with a **policy record**.
- Route 53 hides the routing behind that single policy record (it doesn't create individual records).
- Cost: **$50 USD per month per policy record**.
- Supports all the normal policies **plus Geoproximity**.

### 8. DNS lookup tools (supplementary)

**`dig`** and **`nslookup`** are the standard Linux tools for querying DNS. They can ask for a specific record type (A, AAAA, MX, NS), ask a specific resolver instead of your default one, or **trace** a lookup through root → TLD → authoritative servers. In their answers, the number shown next to each record is the **remaining TTL** in seconds — a quick way to see caching in action.

### 9. Route 53 Resolver (supplementary)

Every VPC has a built-in **Route 53 Resolver** at the **VPC base address + 2** (e.g. `10.0.0.2` in the Week 4 lab VPC — one of the five addresses AWS reserves in each subnet). It answers private hosted zone, internal EC2 and public DNS queries for instances. **Resolver endpoints** (inbound/outbound) and **forwarding rules** let DNS work between a VPC and an **on-premises** network over **VPN or Direct Connect** (Week 4), which is the hybrid-cloud case from Week 1.

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/README.md` | Week 13 flipped videos (Chad Smith, Lesson 8) and the `dns.md` link (not yet published) |
| `chpater10` (Route 53 section) | Name resolution, resource records (Table 10.1), registration vs hosting, public/private hosted zones, the six routing policies, health checks, Traffic Flow, exam essentials, and the Route 53 review questions |
| `3640-f26/aws-ec2.md` | Elastic IP in a DNS record (Week 3) |
| `3640-f26/load-balancing.md` | The ALB's DNS name (Week 9) |

---

## Practical Takeaways — Why This Matters

- **DNS is the front door.** Every user request starts with a DNS lookup, so a DNS mistake takes the whole site down even when every server is healthy.
- **Names beat IPs.** Point apps at `db.internal.example.com` (private zone) instead of `10.0.2.15`. When the server changes, you update one record, not every config file.
- **Routing policies are cheap global load balancing.** Latency and Failover policies give you multi-Region performance and disaster recovery without extra servers.
- **Mind the TTL.** Cached answers outlive your changes. Lower the TTL before a migration, then raise it again.
- **Use alias records for AWS targets.** They work at the zone apex and follow ALB/CloudFront IP changes automatically.

---

## Knowledge Check

**Q1 (Multiple choice).** You want to route **20%** of traffic to one EC2 instance and **80%** to another. Which routing policy do you use?

- A) Simple
- B) Failover
- C) Weighted
- D) Multivalue Answer

**Q2 (Multiple choice).** Resources in a VPC need to resolve internal names, and **nobody outside the VPC** should be able to resolve them. What do you create?

- A) A public hosted zone
- B) A private hosted zone
- C) A new domain registration
- D) A health check

**Q3 (Fill in the blank).** Registering a domain with Route 53 is a lease of ________ to ________ years, and Route 53 automatically creates a ________ hosted zone for it. Health checks run every ________ or ________ seconds.

**Q4 (Record reading).** What does each record do?

| Name | Type | Value |
| ---- | ---- | ----- |
| `example.com` | A | `52.89.72.172` |
| `www.example.com` | CNAME | `example.com` |
| `example.com` | MX | `10 mail.example.com` |
| `example.com` | TXT | an SPF rule listing which servers may send mail for the domain |

**Q5 (Scenario).** Your app runs in `us-west-2` (primary) and `eu-west-1` (standby). You want users sent to `us-west-2` normally, and to `eu-west-1` **only** if `us-west-2` fails. Which routing policy and which health check type would you use? Why wouldn't Simple routing work?

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — C) Weighted.** Weighted routing distributes traffic by ratio. This is the chapter's own review question.

**Q2 — B) A private hosted zone.** It resolves only from the associated VPCs. A public zone is resolvable by anyone on the internet.

**Q3** — **1**; **10**; **public**; **10**; **30**.

**Q4** —
- **A**: `example.com` resolves to the IPv4 address `52.89.72.172`.
- **CNAME**: `www.example.com` is an alias for `example.com`, so it resolves to the same IP.
- **MX**: mail for `@example.com` goes to `mail.example.com`, with priority 10.
- **TXT**: free text, here an SPF rule saying which servers may send mail for the domain.

**Q5** — A **Failover** routing policy with `us-west-2` as **primary** and `eu-west-1` as **secondary**, plus an **endpoint health check** (HTTP/HTTPS/TCP) on the primary. When the health check fails, Route 53 answers with the secondary. **Simple** routing **doesn't use health checks**, so it would keep sending users to the failed Region.

</details>

---

## Multiple-Choice Quiz (15 Questions)

One correct answer per question. Try all 15 before opening the key.

**1.** What is the **primary purpose** of DNS?

- A) Encrypting traffic between browsers and servers
- B) Translating human-readable domain names into IP addresses
- C) Assigning private IP addresses inside a VPC
- D) Caching web pages at edge locations

**2.** Which record type maps a name to an **IPv4** address?

- A) A
- B) AAAA
- C) MX
- D) NS

**3.** Which record type tells the internet where to deliver **email** for a domain?

- A) TXT
- B) CNAME
- C) MX
- D) SOA

**4.** Which statement about domain registration and DNS hosting is correct?

- A) The registrar must always host the DNS for the domain
- B) They're separate functions; the registrar and DNS host can be different companies, and Route 53 can be both
- C) Route 53 can host DNS but can't register domains
- D) DNS hosting is only needed for private domains

**5.** Which Route 53 routing policy is the **default** for new records?

- A) Weighted
- B) Latency
- C) Failover
- D) Simple

**6.** Which routing policy **does not** use health checks?

- A) Simple
- B) Latency
- C) Multivalue Answer
- D) Geolocation

**7.** Which routing policy can return a **set of records in random order**?

- A) Weighted
- B) Multivalue Answer
- C) Simple
- D) Latency

**8.** You want European users sent to `eu-west-1` and North American users to `us-east-1`, **for the best performance**. Which policy fits best?

- A) Simple
- B) Weighted
- C) Latency
- D) Failover

**9.** A company must show a different site to users **in Quebec** for legal reasons. Which policy fits?

- A) Geolocation
- B) Latency
- C) Weighted
- D) Multivalue Answer

**10.** Which Route 53 health check works by connecting to a resource over **HTTP, HTTPS or TCP**?

- A) CloudWatch alarm
- B) Calculated
- C) Endpoint
- D) Simple

**11.** Which health check monitors the status of **other health checks**?

- A) Endpoint
- B) Calculated
- C) CloudWatch alarm
- D) Geoproximity

**12.** You need private name resolution for **two VPCs** using the domain `company.pri`. How many private hosted zones do you need?

- A) 1
- B) 2
- C) 3
- D) 4

**13.** Which routing policy is **only** available through Route 53 **Traffic Flow**?

- A) Geolocation
- B) Weighted
- C) Failover
- D) Geoproximity

**14.** Why can you pick **any** domain name for a private hosted zone?

- A) Route 53 registers it for free
- B) Private names aren't reachable from the internet, so there's no registrar involved
- C) Private zones only support `.local` names
- D) Private zones use IP addresses instead of names

**15.** In the Week 9 lab, the ALB had a DNS name but no static IP. How should you point `shop.example.com` at it in Route 53?

- A) An A record with one of the ALB's current IPs
- B) An MX record
- C) A TXT record containing the ALB's name
- D) A CNAME record, or a Route 53 alias record, pointing to the ALB's DNS name

<details>
<summary><strong>Multiple-Choice Answer Key (click to expand)</strong></summary>

1. **B.** The chapter: the primary purpose of DNS is to translate domain names into IP addresses (name resolution).
2. **A.** **A** = IPv4. **AAAA** = IPv6.
3. **C.** **MX** (mail exchange) records route email. Table 10.1 includes one for `benpiper.com`.
4. **B.** The chapter stresses that registration and DNS hosting are different functions, and that Route 53 does both.
5. **D.** **Simple** is the default and maps a name to a single static value.
6. **A.** All policies **except Simple** can use health checks.
7. **B.** Multivalue Answer returns all records in random order. Weighted returns a single record.
8. **C.** Latency sends users to the Region closest to them in network latency; the chapter uses this exact Europe/US example.
9. **A.** Geolocation routes on continent, country **or state/province**.
10. **C.** Endpoint health checks connect via HTTP, HTTPS or TCP.
11. **B.** A **Calculated** health check combines other health checks.
12. **A.** One private hosted zone can provide resolution for a domain within **multiple VPCs**.
13. **D.** Geoproximity is the extra policy Traffic Flow adds.
14. **B.** Private domain names aren't accessible from the internet, so there are no registrars and any name works.
15. **D.** ALB IPs change, so never hard-code them. A CNAME works for a subdomain, and a Route 53 alias (also at the apex) is the AWS-preferred option.

</details>

---

## Important Paths to Remember

### The resolution path

**Browser → recursive resolver → root server → TLD server (`.com`) → authoritative server (the Route 53 hosted zone)** → answer cached by the resolver for the record's **TTL**.

### AWS console paths *(supplementary — standard Route 53 console layout)*

| Console path | What you do there |
| ------------ | ----------------- |
| Route 53 → **Registered domains → Register domain** / **Transfer** | Register (1–10 years) or transfer a domain (adds ≥ 1 year) |
| Route 53 → **Hosted zones → Create hosted zone** | Choose **Public** or **Private**; for private, **associate the VPCs** |
| Hosted zone → **Create record** | Name, **type** (A, AAAA, CNAME, MX, TXT, alias), value, **TTL**, **routing policy** |
| Route 53 → **Health checks → Create health check** | Endpoint, CloudWatch alarm, or calculated |
| Route 53 → **Traffic policies** | **Traffic Flow** visual editor ($50/month per policy record); the only place for **Geoproximity** |
| Route 53 → **Resolver → Inbound / Outbound endpoints, Rules** | Hybrid DNS between a VPC and on-premises |
| VPC → Actions → **Edit VPC settings** | **DNS hostnames** / DNS resolution — needed for private hosted zones (Week 4) |

### Addresses and files

| Path | What it is |
| ---- | ---------- |
| Port **53** (UDP, TCP for large responses) | DNS — hence "Route 53" |
| VPC base address **+ 2** (e.g. `10.0.0.2` in the Week 4 lab VPC) | The VPC's built-in **Route 53 Resolver** |
| Records created automatically in each hosted zone | **NS** and **SOA** |
| `/etc/resolv.conf` | Where Linux keeps its **configured DNS server** (the resolver it asks first) *(supplementary)* |
| `chpater10` (Route 53 section) | The main source this week; `3640-f26/dns.md` when it's published |


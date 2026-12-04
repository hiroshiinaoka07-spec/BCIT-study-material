# Week 9 — Scalability, Load Balancing & Auto Scaling

> **Flipped reading (`README.md`):** AWS *What is Load Balancing*, *What is an Application Load Balancer*, *What is a Network Load Balancer*, *What is Amazon EC2 Auto Scaling*.
> **Lab resources:** `cloud-scalability.md` (launch template + Auto Scaling group) and `load-balancing.md` (ALB vs NLB, the two-instance ALB lab).

## Learning Objectives

By the end of this week you should be able to:

1. **Compare horizontal and vertical scaling** and say which one gives fault tolerance and which one is limited by hardware.
2. **Explain how a load balancer works**: listeners, rules, target groups, health checks, and the common balancing algorithms.
3. **Choose between an ALB and an NLB** using OSI layer, protocol, routing style, static IP and performance.
4. **Build an Auto Scaling group** from a launch template and explain minimum, desired and maximum capacity and target tracking.
5. **Build the course ALB lab** (two nginx instances, a target group, an ALB) and clean it up in the right order.

---

## Key Concepts & Deep Dive

### 1. Scalability — horizontal vs vertical (`cloud-scalability.md`)

**Scalability** is a system's ability to handle more (or less) work by adjusting its computing resources.

| Feature | **Horizontal scaling (scale out)** | **Vertical scaling (scale up)** |
| ------- | ---------------------------------- | ------------------------------- |
| Approach | **Add more servers** / VMs | **Upgrade the existing server** (more CPU, RAM, storage) |
| Capacity | Increased by **distributing** workloads | Increased through **better hardware** |
| Reliability | **Higher fault tolerance** | Potential **single point of failure** |
| Complexity | More complex — needs **load balancing** and extra config | Generally simpler |
| Limitation | Application and infrastructure complexity | **Hardware capacity limits**; may need **downtime** to upgrade |
| Course example | An online store adds servers during peak shopping | A business adds RAM/CPU to its database server |

> **Memory hook:** *Out = more boxes. Up = bigger box.* Auto Scaling groups scale **out/in**. Changing an instance type (e.g. `t3.micro` → `t3.large`) is scaling **up**.

The title of `cloud-scalability.md` is **"Building resilient architecture"**. Horizontal scaling across **multiple AZs** (Week 1) is what makes an application survive the loss of a server or a data center.

### 2. What a load balancer does (AWS reading)

A **load balancer** sits between users and a group of servers (a **server farm**) and spreads traffic across them so no single server gets overwhelmed. The AWS reading compares it to a **restaurant manager** assigning customers to waiters so nobody is overloaded while others stand idle.

**Four benefits** (AWS *What is Load Balancing*):

| Benefit | How |
| ------- | --- |
| **Availability** | Detects failed servers and redirects traffic; lets you do **maintenance with no downtime**; runs **health checks** |
| **Scalability** | Prevents bottlenecks on one server; adds redundancy so you can add or remove servers |
| **Security** | Helps absorb **DDoS** attacks, blocks malicious content, routes through firewalls |
| **Performance** | Spreads load evenly; can send users to a geographically closer server to **reduce latency** |

#### Load balancing algorithms

| Category | Algorithm | How it picks a server |
| -------- | --------- | --------------------- |
| **Static** (fixed rules, ignores server state) | **Round robin** | Each server in turn. (The reading describes DNS round robin: the name server hands out IPs in turn.) |
| | **Weighted round robin** | Higher-weight (bigger) servers get more traffic |
| | **IP hash** | Hashes the **client IP** into a number that maps to a server, so a client keeps hitting the same server |
| **Dynamic** (checks current server state) | **Least connection** | Server with the **fewest active connections** |
| | **Weighted least connection** | Fewest connections **relative to capacity** |
| | **Least response time** | Combines response time and active connections |
| | **Resource-based** | An **agent** on each server reports CPU/memory, and traffic goes to servers with free resources |

#### Types of load balancing

- **Application load balancing** — looks at request **content** (HTTP headers, SSL session IDs). The e-commerce example sends product-browsing requests to one server farm and shopping-cart requests to another.
- **Network load balancing** — looks at **IP addresses and network information**; can give several servers one **static IP**.
- **Global server load balancing** — across geographically distributed data centers; sends users to the closest healthy site.
- **DNS load balancing** — the domain routes requests across a pool of resources (this ties into Week 13).

**Hardware vs software load balancers:** hardware appliances need upfront investment and maintenance and are often under-used outside peak times. **Software load balancers** (like AWS ELB) scale up and down easily, fit cloud environments, and cost less over time.

### 3. Elastic Load Balancing (ELB) on AWS

ELB is a **fully managed** service that distributes traffic to targets — **EC2 instances, containers, IP addresses** (and for ALB, **Lambda functions**) — in **one or more AZs**. It **health-checks** targets and sends traffic **only to healthy targets**, and it scales itself automatically.

ELB has **four** load balancer types:

| Type | Routes | Notes |
| ---- | ------ | ----- |
| **Application Load Balancer (ALB)** | HTTP/HTTPS (layer 7) | Content-based routing |
| **Network Load Balancer (NLB)** | TCP/UDP/TLS (layer 4) | Ultra-fast, static IP |
| **Gateway Load Balancer** | Traffic to **third-party virtual appliances** (e.g. firewalls) | Not covered in the lab |
| **Classic Load Balancer** | Legacy EC2-Classic | Older generation; ALB/NLB replace it |

#### The building blocks (ALB and NLB docs)

```
            ┌──────────────────── Load balancer (single point of contact) ───────────────────┐
 Clients ─► │ Listener (protocol + port, e.g. HTTP:80)                                        │
            │   Rule: priority + condition(s) + action(s)   ── default rule is required ──►  │
            └────────────────────────────────────────────────┬───────────────────────────────┘
                                                             ▼
                                              Target group (protocol + port, health checks)
                                               ├─ EC2 instance A (us-west-2a)
                                               └─ EC2 instance B (us-west-2b)
```

- **Listener** — checks for client connections on a **protocol and port** you configure.
- **Rules** (ALB) — each rule has a **priority**, **conditions** and **actions**. Every listener **must have a default rule**.
- **Target group** — routes requests to registered targets on a protocol and port. **Health checks are configured per target group.** A target can belong to **more than one** target group.
- **ALB routing algorithm** — default is **round robin**; you can switch a target group to **least outstanding requests**.

#### ALB-only features (from the ALB doc)

- **Path-based routing** (`/api/*` → one target group, `/images/*` → another).
- **Host-based routing** (route several domains through one ALB).
- Routing on **HTTP headers, methods, query strings, source IP**.
- **Redirects**, **custom HTTP responses**, **Lambda targets**, and **user authentication** before routing.

#### NLB-only facts (from the NLB doc)

- Works at **layer 4** and handles **millions of requests per second**.
- **Static IP per AZ**; you can attach **one Elastic IP per subnet**.
- Picks a target with a **flow hash** (protocol, source/destination IP and port, TCP sequence number), so each TCP connection stays on one target for its lifetime.
- Each AZ you enable gets a **load balancer node**. **Cross-zone load balancing** spreads traffic across targets in all enabled AZs instead of only the node's own AZ.
- Supports **TCP, UDP, TCP_UDP, TLS, QUIC**.

### 4. ALB vs NLB — the course table (`load-balancing.md`)

| Feature | **ALB** | **NLB** |
| ------- | ------- | ------- |
| OSI layer | **Layer 7** (application) | **Layer 4** (transport) |
| Traffic | HTTP, HTTPS, gRPC | TCP, UDP, TLS |
| Routing | **Content-based** | **IP and port-based** |
| Performance | High | **Very high** |
| Static IP | **No** | **Yes** |
| SSL/TLS termination | Yes | Yes |
| Best suited for | **Web apps and APIs** (an online store) | **Gaming, IoT, low-latency** services, app-to-app, streaming |

The notes also say **both can be used together** in the same application.

> **Decision shortcut:** If the question mentions **URLs, paths, hostnames, HTTP headers or cookies**, pick **ALB**. If it mentions **UDP, a static IP, millions of connections or ultra-low latency**, pick **NLB**.

### 5. EC2 Auto Scaling

Auto Scaling keeps the **right number of EC2 instances** running for the load. Instances are grouped into an **Auto Scaling group (ASG)**.

| Setting | Meaning |
| ------- | ------- |
| **Minimum capacity** | The group **never goes below** this |
| **Maximum capacity** | The group **never goes above** this |
| **Desired capacity** | How many instances the group tries to have **right now**. It must sit between min and max |
| **Scaling policy** | Rules that move desired capacity up or down with demand (e.g. **target tracking** on average CPU) |

The AWS doc's example: **min 4, desired 6, max 12**.

**Key features** (AWS doc):

- **Health monitoring** — replaces **terminated or impaired** instances to keep desired capacity (this is what you test in the lab).
- **Balancing across AZs** — spreads instances evenly across the AZs you select.
- **Multiple instance types and purchase options** — mix **On-Demand and Spot** (Week 3) in one group; Reserved/Savings Plans discounts apply to the On-Demand part.
- **Load balancer integration** — new instances are **registered** with the load balancer automatically and terminated ones are **deregistered**.
- **Instance refresh** — rolling replacement after you change the AMI or launch template (with an optional **canary** test on a few instances).
- **Lifecycle hooks** — run custom actions when instances launch or before they terminate.
- **No extra charge** for Auto Scaling itself — you pay for the instances, EBS volumes and CloudWatch alarms it uses.

### 6. Lab part 1 — launch template + ASG (`cloud-scalability.md`)

**Launch template** (EC2 console → *Instances* → *Launch Templates* → **Create launch template**). It is a template for the instances the ASG will launch; creating one is like launching an instance.

| Section (8 total) | Lab value |
| ----------------- | --------- |
| Name and description | `bcit-demo-template` |
| AMI | Any Quick Start AMI (the instructor picked **SUSE** for its lizard logo) |
| Instance type | **`t3.micro`** |
| Key pair | **`bcitkey`** |
| Network settings → Advanced | **Auto-assign public IP: Enable**, **Delete on termination: Yes**, **default security group** |
| Storage, Resource tags, Advanced details | Defaults |

**Auto Scaling group** (*Auto Scaling* → *Auto Scaling Groups* → **Create Auto Scaling group**), 7 steps:

| Step | Lab value |
| ---- | --------- |
| 1. Launch template | Name `bcit-demo-scaling`, select `bcit-demo-template` |
| 2. Instance launch options | **Default VPC**, **select all AZs**, *Balanced best effort* |
| 3. Integrate with other services | Defaults — **no load balancer** in this part |
| 4. Group size and scaling | **Desired 2, Min 2, Max 3**, **Target tracking scaling policy** (defaults; the instructor would raise the CPU target to about **75%** in practice) |
| 5. Notifications | Default |
| 6. Tags | Default |
| 7. Review | **Create Auto Scaling group** |

**Test it:** terminate one of the ASG's instances. Because the group's desired capacity is 2, Auto Scaling **launches a replacement** shortly after.

**Clean up:** delete the **ASG first** (*Actions → Delete*), which **terminates the instances it launched**, then delete the **launch template**.

> ⚠️ If you terminate the instances by hand **without** deleting the ASG, it keeps launching new ones, because it's doing its job.

### 7. Lab part 2 — the ALB (`load-balancing.md`)

**Step 1 — two EC2 instances** (set *Number of instances* to **2**): **Debian**, **`t3.micro`**, **`bcitkey`**, **new security group with "Allow HTTP traffic from the internet"**, and this cloud-init in *Advanced details → User data*:

```yaml
#cloud-config

package_update: true
package_upgrade: false

packages:
  - nginx
  - curl

write_files:
  - path: /usr/local/bin/create-instance-page.sh
    owner: root:root
    permissions: '0755'
    content: |
      #!/bin/bash
      set -e

      # Retrieve an IMDSv2 token
      TOKEN=$(curl -sS -X PUT \
        "http://169.254.169.254/latest/api/token" \
        -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")

      # Retrieve the EC2 instance's private IP
      PRIVATE_IP=$(curl -sS \
        -H "X-aws-ec2-metadata-token: $TOKEN" \
        "http://169.254.169.254/latest/meta-data/local-ipv4")

      # Create the default Nginx HTML page
      cat > /var/www/html/index.html <<EOF
      ... HTML that shows ${PRIVATE_IP} ...
      EOF

runcmd:
  - /usr/local/bin/create-instance-page.sh
  - systemctl enable nginx
  - systemctl restart nginx
```

How this file reuses earlier weeks:

| Piece | What it does | Earlier week |
| ----- | ------------ | ------------ |
| `package_update: true` | Runs `apt update` before installing | Week 3 cloud-init |
| `write_files` with `permissions: '0755'` | Writes an **executable** script (the Week 3 page was `0644`, not executable) | Week 3 |
| `TOKEN=$(curl -X PUT …/api/token …)` | Gets an **IMDSv2 session token** (valid 21,600 s = 6 h) from the **instance metadata service** at the link-local address **`169.254.169.254`** | Week 4: `169.254.0.0/16` is link-local, which is why you can't use it as a VPC CIDR |
| `PRIVATE_IP=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" …/local-ipv4)` | Uses the token to read the instance's **private IP** | Week 5 command substitution |
| `cat > index.html <<EOF … ${PRIVATE_IP} … EOF` | Writes the page with the IP **filled in**, because `EOF` is **unquoted** | Week 5 heredoc |
| `runcmd` | Runs the script, then enables and restarts nginx | Week 3 |

Each server's page shows **its own private IP**, so you can see which server answered.

**Step 2 — target group** (*Load Balancing → Target Groups*): name `bcit-demo-target-group`, defaults, **Next**. Select both instances → **Include as pending below** → **Create target group**.

**Step 3 — ALB** (*Load Balancers → Create load balancer → Application Load Balancer*): name `bcit-demo-alb`, **select all AZs**, choose the **`launch-wizard` security group** created with the instances, and under **Listeners and routing** pick the target group. Create it, wait a few minutes until it's **Active**, then paste its **DNS name** into a browser.

- The page is **HTTP**, so your browser may need to allow HTTP.
- Hard-refresh with **Ctrl+Shift+R** and the page alternates between **two private IPs**. That's the ALB's default **round robin** routing.

**Step 4 — clean up, in this order:**

1. Delete the **load balancer**.
2. Delete the **target group**.
3. **Terminate** both EC2 instances.
4. Delete the **`launch-wizard` security group**.

> The SG goes last because AWS won't delete a security group while instances or a load balancer still use it.

---

## Repository Tour

| File | What to look for |
| ---- | ---------------- |
| `3640-f26/README.md` | Week 9 flipped readings (4 AWS pages) and lab resources |
| `3640-f26/cloud-scalability.md` | Horizontal vs vertical table, the 8 launch template sections, the 7 ASG steps, min/desired/max 2/2/3, clean-up order |
| `3640-f26/load-balancing.md` | ALB vs NLB table, the IMDSv2 cloud-init file, target group and ALB steps, Ctrl+Shift+R test, clean-up order, OSI model reference |
| AWS docs (flipped) | Load balancing benefits and algorithms; ALB listeners/rules/target groups; NLB static IPs and flow hash; ASG features |

---

## Practical Takeaways — Why This Matters

- **Horizontal + multi-AZ is the standard production pattern.** An ALB in front of an Auto Scaling group spread across AZs survives server failures and traffic spikes with no human involved.
- **Health checks are the real magic.** The ALB stops sending traffic to an unhealthy target, and the ASG replaces it. Together they self-heal.
- **Auto Scaling saves money too.** Scaling **in** at night is as important as scaling out at peak.
- **Clean-up order matters.** Delete ASGs before their instances and load balancers before security groups, or resources keep coming back or refuse to delete, and keep billing you.
- **Instance metadata (IMDSv2) is everywhere.** Scripts on EC2 use `169.254.169.254` to find their own IP, instance ID or region, and IMDSv2's token requirement protects it from SSRF attacks.

---

## Knowledge Check

**Q1 (Multiple choice).** Your company upgrades its database server from 16 GB to 64 GB of RAM. Which kind of scaling is this, and what is its main weakness?

- A) Horizontal; it needs a load balancer
- B) Vertical; it's limited by hardware capacity and may need downtime
- C) Horizontal; it increases fault tolerance
- D) Vertical; it removes the single point of failure

**Q2 (Multiple choice).** A multiplayer game sends millions of **UDP** packets per second and its clients need a **fixed IP address** to connect to. Which load balancer fits?

- A) Application Load Balancer
- B) Classic Load Balancer
- C) Network Load Balancer
- D) Gateway Load Balancer

**Q3 (Fill in the blank).** An Auto Scaling group has min ________ , desired ________ and max ________ in the course lab. After you terminate one of its instances, the group ________.

**Q4 (Code reading).** In the ALB lab's cloud-init, why does the heredoc write the actual IP into `index.html` instead of the literal text `${PRIVATE_IP}`? What address is `169.254.169.254`, and why is the first `curl` a `PUT`?

**Q5 (Scenario).** You finish the ALB lab and try to delete the `launch-wizard` security group first. AWS refuses. Explain why and give the correct clean-up order.

<details>
<summary><strong>Answer Key (click to expand)</strong></summary>

**Q1 — B).** Adding RAM to one server is **vertical scaling (scaling up)**. It's simple, but it's limited by the largest server available, it often needs downtime, and the server is still a single point of failure.

**Q2 — C) NLB.** NLB works at layer 4, supports **UDP**, handles **millions of requests per second**, and gives a **static IP** per AZ (or an Elastic IP per subnet). An ALB is for HTTP/HTTPS and has no static IP.

**Q3** — **2**, **2**, **3**. The group **launches a replacement instance** to get back to its desired capacity of 2.

**Q4** — The delimiter `EOF` is **unquoted**, so Bash **expands variables** in the heredoc body (Week 5). `169.254.169.254` is the **instance metadata service (IMDS)**, a **link-local** address reachable only from inside the instance. The first `curl` is a `PUT` because **IMDSv2** requires a session **token**, requested with `PUT /latest/api/token` and a TTL header (21,600 s). That token is then sent in the `X-aws-ec2-metadata-token` header to read `local-ipv4`.

**Q5** — The security group is still **in use** by the two instances and the load balancer, so AWS won't delete it. The correct order is **load balancer → target group → terminate instances → security group**.

</details>

---

## Multiple-Choice Quiz (15 Questions)

One correct answer per question. Try all 15 before opening the key.

**1.** Which statement describes **horizontal scaling**?

- A) Adding CPU and RAM to an existing server
- B) Adding more servers and spreading the workload across them
- C) Moving a server to a bigger Availability Zone
- D) Switching from On-Demand to Reserved pricing

**2.** At which OSI layer does an **Application Load Balancer** operate?

- A) Layer 7
- B) Layer 4
- C) Layer 3
- D) Layer 2

**3.** Which feature does the course table say an **NLB has but an ALB does not**?

- A) SSL/TLS termination
- B) Content-based routing
- C) A static IP address
- D) Support for HTTPS

**4.** Which load balancing algorithm is **dynamic**, meaning it looks at current server state?

- A) Round robin
- B) Weighted round robin
- C) IP hash
- D) Least connection

**5.** What is a **target group**?

- A) A set of IAM users allowed to manage the load balancer
- B) A group of targets (like EC2 instances) that the load balancer routes to, with its own protocol, port and health checks
- C) The list of Availability Zones the load balancer is enabled in
- D) A group of security group rules

**6.** In an ALB, what must **every listener** have?

- A) A default rule
- B) At least three target groups
- C) An Elastic IP
- D) A Lambda target

**7.** An Auto Scaling group has min 2, desired 2, max 3. One instance is terminated by hand. What happens?

- A) Nothing; desired capacity drops to 1
- B) The whole group is deleted
- C) Auto Scaling launches a replacement to get back to 2 instances
- D) Auto Scaling launches 2 new instances, giving 3

**8.** What must you create **before** you can create an Auto Scaling group in the course lab?

- A) An Application Load Balancer
- B) A target group
- C) An Elastic IP
- D) A launch template

**9.** An online store wants `/cart/*` requests sent to one set of servers and `/images/*` requests to another. What should it use?

- A) An NLB with a static IP
- B) An ALB with path-based listener rules
- C) A larger instance type (vertical scaling)
- D) DNS round robin

**10.** In the ALB lab, what is the purpose of hard-refreshing the page with **Ctrl+Shift+R**?

- A) To see the page served by both instances, shown by two different private IPs
- B) To clear the ALB's cache of target groups
- C) To switch the browser from HTTP to HTTPS
- D) To restart nginx on the instances

**11.** Which pair of statements about Auto Scaling cost is correct?

- A) Auto Scaling has a per-group monthly fee; instances are free
- B) Auto Scaling itself has no extra charge; you pay for the instances and other resources it uses
- C) Auto Scaling is only free with Spot instances
- D) Auto Scaling charges per scaling event

**12.** You delete the instances an ASG launched, but **leave the ASG**. What happens next?

- A) The ASG deletes itself
- B) The ASG launches new instances to meet its desired capacity
- C) The launch template is deleted
- D) The load balancer stops working permanently

**13.** In the ALB lab's cloud-init script, what does this line retrieve?

```bash
curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" \
  "http://169.254.169.254/latest/meta-data/local-ipv4"
```

- A) The instance's public IP from the internet gateway
- B) The DNS name of the load balancer
- C) The instance's private IP from the instance metadata service
- D) The ID of the launch template

**14.** Which of these is the correct **clean-up order** for the ALB lab?

- A) Security group → instances → target group → load balancer
- B) Instances → security group → load balancer → target group
- C) Target group → load balancer → security group → instances
- D) Load balancer → target group → instances → security group

**15.** Which ELB type is designed to route traffic to **third-party virtual appliances** such as firewalls?

- A) Gateway Load Balancer
- B) Classic Load Balancer
- C) Application Load Balancer
- D) Network Load Balancer

<details>
<summary><strong>Multiple-Choice Answer Key (click to expand)</strong></summary>

1. **B.** Horizontal scaling (scaling out) adds servers. Option A is vertical scaling (scaling up).
2. **A.** ALB is a **layer 7** (application) load balancer; NLB is layer 4.
3. **C.** The course table lists **Static IP: ALB No, NLB Yes**. Both do SSL/TLS termination, and content-based routing is an ALB feature.
4. **D.** Least connection checks how many active connections each server has. Round robin, weighted round robin and IP hash are **static** algorithms.
5. **B.** A target group routes requests to registered targets on a protocol and port, and health checks are configured **per target group**.
6. **A.** The ALB doc says you **must define a default rule for each listener**; other rules are optional.
7. **C.** Health monitoring replaces terminated instances to keep **desired capacity** (2). It won't exceed desired just because max is 3.
8. **D.** The ASG uses a **launch template** as the configuration for the instances it launches. The course ASG has no load balancer.
9. **B.** Path-based routing is an **ALB** feature (content-based, layer 7). An NLB routes on IP and port only.
10. **A.** Each instance's page shows its own private IP. Refreshing shows the ALB alternating (round robin) between them.
11. **B.** The AWS doc says there are **no additional fees** for Auto Scaling; you pay for EC2, EBS, CloudWatch alarms and so on.
12. **B.** The ASG keeps replacing instances to meet desired capacity. Delete the **ASG** to stop it — that terminates its instances for you.
13. **C.** `169.254.169.254` is the **instance metadata service**; `local-ipv4` is the **private** IP. The token header is IMDSv2.
14. **D.** Load balancer, then target group, then instances, then the security group. Things in use can't be deleted.
15. **A.** **Gateway Load Balancer** routes to third-party virtual appliances like network firewalls.

</details>

---

## Important Paths to Remember

### AWS console paths

| Console path | What you do there |
| ------------ | ----------------- |
| EC2 → Instances → **Launch Templates → Create launch template** | `bcit-demo-template` (8 sections). **Network settings → Advanced**: auto-assign public IP, delete on termination, default SG |
| EC2 → Auto Scaling → **Auto Scaling Groups → Create Auto Scaling group** | `bcit-demo-scaling` (7 steps): desired 2 / min 2 / max 3, target tracking |
| Auto Scaling group → **Actions → Delete** | Deletes the ASG **and terminates its instances** (do this first) |
| EC2 → **Launch instances → Advanced details → User data** | Paste the ALB lab cloud-init (set *Number of instances* to 2) |
| EC2 → Load Balancing → **Target Groups → Create target group** | `bcit-demo-target-group`; select instances → **Include as pending below** |
| EC2 → Load Balancing → **Load Balancers → Create load balancer → Application Load Balancer** | `bcit-demo-alb`, all AZs, the `launch-wizard` SG, **Listeners and routing** → the target group |
| The ALB's **DNS name** | Paste into a browser; **Ctrl+Shift+R** shows the IPs alternating |

Clean-up order: **load balancer → target group → instances → `launch-wizard` security group**.

### On the instances (ALB lab cloud-init)

| Path | What it is |
| ---- | ---------- |
| `/usr/local/bin/create-instance-page.sh` | Script written by `write_files` (owner `root:root`, permissions **`0755`** = executable); run by `runcmd` |
| `/var/www/html/index.html` | The nginx page, rewritten to show the instance's **private IP** |

### Instance metadata service (IMDSv2)

| Path | What it does |
| ---- | ------------ |
| `169.254.169.254` | IMDS — **link-local**, reachable only from inside the instance |
| `http://169.254.169.254/latest/api/token` | `PUT` here to get a **session token** (TTL header: 21,600 s = 6 h) |
| `http://169.254.169.254/latest/meta-data/local-ipv4` | Returns the instance's **private IP** (send the token in the `X-aws-ec2-metadata-token` header) |


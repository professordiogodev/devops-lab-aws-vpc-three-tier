<p align="center"><img src="assets/banner.svg" alt="AWS VPC: The Network the Auditor Approves" width="100%"></p>

| | |
|-|-|
| **Time** | 90-105 min |
| **Cost** | about five cents an hour for the NAT Gateway (delete it the same day) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2 configured for it, Python 3 and a terminal |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** you build a private network (a VPC) for an app with three layers, web, app and database, so that each layer can be reached only by the layer in front of it. Then you prove every rule.

| You start with | You finish with |
|----------------|-----------------|
| nothing: you build the whole network yourself (this lab needs no servers) | a VPC with six subnets, a NAT Gateway, one security group per tier and a locked database subnet, checked and then torn down |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=9d6b420b" width="300" alt="Traffic reaches the web tier from the internet but is blocked before the data tier"></p>

This is the last round of a job interview, and an auditor is sitting in. You build Clippy's network for real, in the console, and the auditor checks four rules:

1. The **web tier** may be public.
2. The **app tier** may reach the internet **only through a NAT**, and nothing on the internet may start a connection to it.
3. The **data tier** has **no route to the internet**, and accepts PostgreSQL **only from the app tier**, blocked at two layers.
4. Everything survives the loss of one availability zone: two subnets of each tier.

> [!IMPORTANT]
> **Your mission**
> - Plan the CIDR blocks on paper first
> - Build the VPC, six subnets, route tables, an internet gateway and a NAT Gateway
> - Build one security group per tier, each trusting only the tier in front of it
> - Build a network ACL that locks the data subnets a second time
> - Prove every claim the auditor will test, then tear it all down (a NAT Gateway bills every hour)

**Time:** 90-105 min | **Cost:** about five cents an hour for the NAT Gateway (delete it the same day) | **You need:** an AWS administrator user, the AWS CLI v2 configured for it, Python 3 and a terminal.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **VPC** | your own private network inside AWS |
| **subnet** | a slice of the VPC's address range, living in one availability zone |
| **CIDR** (`10.0.0.0/16`) | how an address range is written: the number after `/` says how big it is (`/16` about 65,000 addresses, `/24` about 250) |
| **route table** | the signposts of a subnet: "traffic for X goes through Y" |
| **internet gateway** | the VPC's door to the internet |
| **NAT gateway** | lets private servers go **out** to the internet without letting anyone **in** |
| **security group** | a firewall on a server: stateful, allow rules only |
| **network ACL** | a second firewall on a whole subnet: stateless, allow and deny rules |
| **tier** | one layer of the app: web (what users reach), app (the logic), data (the database) |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Round 1 - The plan, on paper

<p align="center"><img src="assets/gifs/recon.gif?v=bfbfcd8c" width="640" alt="Terminal recording: verify.sh on the empty account failing because no three-tier VPC exists yet"></p>

Before you click anything write this down in `notes.md` (it is the first thing a reviewer asks for):

- The VPC range: a `/16` from private space. Choose one that does not collide with a network you might peer with later (the staging VPCs of the other labs use `10.1.0.0/16` and `10.2.0.0/16`).
- Six subnets, **two per tier, in two availability zones**, each `/24`. Name them `web-a`, `web-b`, `app-a`, `app-b`, `data-a`, `data-b`, and tag each with `Tier = web`, `Tier = app` or `Tier = data`.
- Which subnets are public. How many usable addresses does AWS give you in a `/24`? (It is not 256.)

<details>
<summary>Show a way to lay out the addresses</summary>

Pick the second number yourself (for example `10.30.0.0/16`) and keep one pattern for the third number, so you can read a subnet's tier from its address: web `10.30.1.0/24` and `10.30.2.0/24`, app `10.30.11.0/24` and `10.30.12.0/24`, data `10.30.21.0/24` and `10.30.22.0/24`. AWS keeps 5 addresses of every subnet for itself, so a `/24` gives **251** usable ones (256 minus 5).

</details>

> [!NOTE]
> **Think** Why `/24` for three tiers when the VPC is a `/16`? What would you regret in two years if each subnet were a `/28`?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Round 2 - Build the VPC

Everyone on the course shares one AWS account, so you tag **everything** with your **handle** (your IAM user name, shortened) next to the lab tag. Print it once:

```bash
bash .lab/handle.sh
```

In the console (VPC → *Create VPC* → *VPC only*) and then each piece separately, so you see every object. This is the longest console lab of the week: about twenty-five objects to create, so allow yourself the full time and keep `notes.md` open. Tag **everything** with `lab = aws-vpc-three-tier` **and** `student = <that handle>`. Never touch a resource that carries someone else's.

1. The VPC and an **internet gateway** attached to it.

<details>
<summary>Show where to click (steps 1 to 4)</summary>

Everything is under the **VPC** service. **1:** *Your VPCs → Create VPC → VPC only* (name, IPv4 CIDR, leave the rest), then *Internet gateways → Create internet gateway* and *Actions → Attach to VPC*. **2:** *Subnets → Create subnet*: pick your VPC, then add all six subnets in one go with *Add new subnet* (name, zone, CIDR each, alternating two zones). For auto-assign: select a web subnet, *Actions → Edit subnet settings → Enable auto-assign public IPv4*. **3:** *Elastic IPs → Allocate Elastic IP address*, then *NAT gateways → Create NAT gateway*: change *Availability mode* to **Zonal**, choose a **web** subnet, *Public* connectivity, and your Elastic IP. It takes one to two minutes to become *Available*: carry on with the route tables meanwhile, but you cannot add the NAT route until it is. **4:** *Route tables → Create route table*, then *Routes → Edit routes* and *Subnet associations → Edit subnet associations*. The VPC also created a *main* route table: leave it alone.

</details>

2. The six subnets. Turn on **auto-assign public IPv4** on the **web** subnets only.
3. An **Elastic IP** and a **NAT Gateway** in a **web** subnet (a NAT Gateway must live in a public subnet). The console preselects **Availability mode: Regional**: change it to **Zonal**: a *Regional* NAT Gateway is not placed in a subnet, so it does not match this design (or the checker).
4. Three **route tables**, one per tier:

| Route table | Associated with | Default route (`0.0.0.0/0`) |
|-------------|-----------------|------------------------------|
| web | both web subnets | internet gateway |
| app | both app subnets | NAT Gateway |
| data | both data subnets | **none** (only the automatic `local` route) |

> [!NOTE]
> **Think** The data route table has no route to `0.0.0.0/0`. A database in it cannot download an update. How do you patch it anyway? (Think: VPC endpoints, a bastion, a managed service.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Round 3 - One security group per tier

Create `clippy-web`, `clippy-app` and `clippy-data` in the VPC (*VPC → Security groups → Create security group*; for the second and third, pick *Custom* as the source and start typing the group's name), tagged `lab = aws-vpc-three-tier` and `student = <handle>`:

> [!WARNING]
> **Warning** The form preselects the **default VPC**. Change **VPC** to yours for each of the three groups, or `verify.sh` will not find them.

| Group | Inbound |
|-------|---------|
| `clippy-web` | TCP 80 and 443 from `0.0.0.0/0` |
| `clippy-app` | TCP 8000 **from the group `clippy-web`** |
| `clippy-data` | TCP 5432 **from the group `clippy-app`** |

> [!NOTE]
> **Think** Security groups are *stateful*: you never write a rule for the reply. Say in your own words what that means for the data group, and why there is no inbound rule for the web tier anywhere in it.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Round 4 - The second lock: a network ACL

A network ACL works on the whole **subnet**, is **stateless** and is checked before the security group. Create a custom ACL `clippy-data` (*VPC → Network ACLs → Create network ACL*, then *Inbound rules*, *Outbound rules* and *Subnet associations → Edit*) and associate it with **both data subnets**. A new ACL denies everything until you add rules, and rule numbers decide the order (use 100 and 110). It must allow:

- **inbound** TCP 5432 from each of the two **app subnet CIDRs**;
- **outbound** TCP 1024-65535 (the ephemeral ports of the replies) to the two app subnet CIDRs.

Nothing else: every other packet falls through to the final implicit `deny`.

> [!NOTE]
> **Think** Because the ACL is stateless, the replies from the database need their own outbound rule. Why do the replies use ports 1024-65535 and not 5432? What happens to an `apt` download in the data tier now?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Round 5 - Be the auditor

Answer these without running `verify.sh`, using the CLI:

```bash
aws ec2 describe-route-tables --filters "Name=tag:student,Values=$(bash .lab/handle.sh)" --query 'RouteTables[].[Tags[?Key==`Name`]|[0].Value,Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]]'
aws ec2 describe-network-acls --filters "Name=tag:student,Values=$(bash .lab/handle.sh)"
```

"Can a host in the data subnets reach the internet?" Find **two independent ways** to prove the answer is no. (Optional: the console's **Reachability Analyzer** can trace a path between two network interfaces. It costs about ten cents per analysis, and needs resources to point at, so it is for a real environment.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Round 6 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=aedf5cf0" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 20 of 20 for the three-tier VPC with security groups and network ACLs"></p>

```bash
./verify.sh
```

It runs the auditor's checks on the real VPC: the six subnets and their tags, the routes of each tier (including that the data tier has **no** default route), the NAT Gateway, the three security groups, and the ACL entries. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**. Then **tear down the same day**.

> [!TIP]
> **Stuck?** `InvalidSubnet.Conflict`: two subnets overlap. The NAT Gateway fails to create: it needs an Elastic IP and a **public** subnet. Replacing the ACL association: in the console, edit the subnet's network ACL; in the CLI, find the association id with `describe-network-acls --filters Name=association.subnet-id,Values=<subnet>` and use `replace-network-acl-association`.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=36f2b095" width="640" alt="Terminal recording: teardown.sh deleting the NAT Gateway, Elastic IP and VPC, then verify-teardown.sh ending with TEARDOWN VERIFIED 4 of 4"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It deletes the NAT Gateway, the Elastic IP, the subnets, route tables, gateways, security groups and the VPC. Then run `./verify-teardown.sh`.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `notes.md` with your CIDR plan and the commands you used (optional)

**Questions to answer**

1. Show the route table of each tier (`aws ec2 describe-route-tables`). Which one has the internet gateway, which has the NAT, which has neither, and what does that mean for the data tier?
2. Paste the security groups and the network ACL of the data tier. Why do you need both? Which one is stateful and what does that mean for the return traffic?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->

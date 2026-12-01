# Module 1, Lesson 4 — VPC: Draw the Map Before You Build the City

## Evidence Checklist

| Item | File | Done? |
|------|------|-------|
| Bahga section 2.6 | — | Yes |
| `RFC_1918_Explanation.md` | — | Yes |
| Maarek SAA Section 27 | `screenshots/Maarek_Section27_quiz.jpg` | Yes |
| Subnet Mask - Explained video | — | Yes |
| Professor Messer Network+ 1.6 and 1.7 | — | Yes |
| Network architecture | `network_architecture_JonathanAustin.txt` | Yes |
| Class EC2 lab in my VPC: port 80, one per public subnet | `screenshots/public_subnet_a.jpg`, `public_subnet_b.jpg`, `public_subnet_c.jpg` | Yes |
| EC2 instance table (Section 5.4) | in this README | Yes |
| Notes: how I put each EC2 in a different subnet | `lesson4_notes.md` | Yes |
| Cisco Binary Game | `screenshots/binary_game_high_score.jpg` | Yes |
| Subnetting practice (20 questions) | `subnetting_practice_JonathanAustin.txt` | Yes |

- **My binary game high score:** 
- **Subnetting practice: how many I got right on the first try (out of 20), and the one that took me longest:** 
- **My VPC CIDR and region:** `10.177.0.0/16` in `us-east-1`
- **The hardest part of the design, in 2–3 sentences:** 

---

## EC2 Instance Evidence (Section 5.4)

| Instance | Date (local) | Time zone | AZ | Public subnet (from my design) | Private IPv4 | VPC ID | Instance ID | Public IPv4 DNS | Screenshot | Terminated? |
|----------|--------------|-----------|----|--------------------------------|--------------|--------|-------------|-----------------|------------|-------------|
| A | 2026-12-01 | America/New_York | us-east-1a | 10.177.1.0/24 | 10.177.1.61  | vpc-091a4dad276a201d8 | i-073bb539ec9c0e5d0   | ec2-32-196-231-99.compute-1.amazonaws.com | screenhots/public_subnet_a.jpg | Yes |
| B | 2026-12-01 | America/New_York | us-east-1b | 10.177.2.0/24 | 10.177.2.254 | vpc-091a4dad276a201d8 | i-0e5110f11294c5922   | ec2-3-86-188-23.compute-1.amazonaws.com | screenshots/public_subnet_b.jpg | Yes |
| C | 2026-12-01 | America/New_York | us-east-1c | 10.177.3.0/24 | 10.177.3.64  | vpc-091a4dad276a201d8 | i-0b5367faa576c1618   | ec2-3-90-209-99.compute-1.amazonaws.com | screenshots/public_subnet_c.jpg | Yes |




## How I put each EC2 in a different public subnet

During the EC2 launch wizard for each of the three instances, I clicked **Edit** under **Network settings**, changed the VPC from the default VPC to **`jonathan-vpc`** (`10.177.0.0/16`), and manually selected a different public subnet for each launch: **`jonathan-public-a`** (`us-east-1a`) for the first instance, **`jonathan-public-b`** (`us-east-1b`) for the second, and **`jonathan-public-c`** (`us-east-1c`) for the third. To ensure each instance received a public IPv4 address, I explicitly set **Auto-assign public IP** to **Enable** in the network settings before launching. Before the port 80 class web page would load at each instance's Public IPv4 DNS name, I enabled **DNS hostnames** on `jonathan-vpc`, attached my Internet Gateway (`jonathan-igw`), added a `0.0.0.0/0` route pointing to `jonathan-igw` on **`jonathan-public-rt`** (associated with all three public subnets), pasted `seir_ec2_userdata.sh` into **User data**, and created a custom security group (`jonathan-web-sg`) allowing inbound **HTTP (port 80)** from **My IP**. Along the way, my AWS Console session timed out while creating the Internet Gateway (requiring a page refresh and re-attaching `jonathan-igw` to `jonathan-vpc`), I hit an IPv6 CIDR validation error in the security group until I deleted the old rule row and added a fresh IPv4 HTTP rule, and I accidentally launched an extra instance into `us-east-1c` before launching a dedicated instance into `us-east-1b`. After capturing all three browser screenshots showing the matching private IPs, Availability Zones, and single VPC ID (`vpc-091a4dad276a201d8`), I terminated all running instances, verified there were no leftover Volumes or Elastic IPs, and deleted `jonathan-vpc`.
# Module 1, Lesson 4A Notes — Terraform (Week 9)
**Author:** Jonathan Austin  
**Region:** `eu-west-1` (Ireland)  
**Provider:** `hashicorp/aws` v5.100.0

---

## 1. What Terraform Did
Instead of clicking through the AWS console over and over to build a VPC, subnets, gateways, and route tables, Terraform let me write the entire setup once in plain `.tf` files and let it handle the API calls. Running `terraform init` got the folder ready by pulling down the AWS provider plugin and writing the `.terraform.lock.hcl` file so the version stayed locked. From there, `terraform plan` gave me a dry run showing exactly what would be added, changed, or destroyed before anything touched my account, which saved me from guessing. When I finally ran `terraform apply`, Terraform built the network in the right dependency order, and when I ran `terraform destroy`, it tore everything back down in reverse order so I wasn't left paying for idle resources. Having all of this defined in code made it easy to repeat, troubleshoot, and verify every step.

---

## 2. Remote State and the Network
Keeping `terraform.tfstate` only on my laptop works for quick solo testing, but it's risky and doesn't work for a team. To fix that, I bootstrapped a dedicated, private, versioned, and AES-256 encrypted S3 bucket in its own separate `bootstrap_state/` folder first. Keeping the bucket in its own root module meant I could destroy all 18 network resources in `class5/` without accidentally wiping out my state bucket or its version history. After adding `A-backend.tf` with `use_lockfile = true`, I ran `terraform init -migrate-state` to move the local state file up into S3 and confirmed it landed there with `aws s3api head-object` (`EXIT_CODE=0`) and `terraform plan -detailed-exitcode` (`PLAN_EXIT=0`).

Building out the full 18-resource network (`1-VPC.tf` through `5-Route.tf`) in `eu-west-1` also taught me how AWS Provider v5 differs from v4. On the first try, the inline `route = [ { ... } ]` list syntax in `5-Route.tf` failed because v5 requires `core_network_arn` and rejects empty strings like `ipv6_cidr_block = ""`, while `vpc = true` on `aws_eip` threw a deprecation warning in favor of `domain = "vpc"`. Since the VPC, 6 subnets, Internet Gateway, Elastic IP, and NAT Gateway (10 resources) were already created before `5-Route.tf` failed, I saw firsthand that Terraform doesn't roll back on a partial apply—it saves what succeeded in state. Fixing `5-Route.tf` to use clean nested `route { ... }` blocks and running `terraform apply` again picked up right where it left off, adding the remaining 8 route table and association resources to reach 18 total.

Regarding the **single NAT Gateway** design in this lab: putting one NAT Gateway in a single public subnet (`eu-west-1a`) keeps lab costs down while letting all three private subnets reach the internet for updates. The trade-off is that it creates a single point of failure—if `eu-west-1a` has an outage, private subnets in `eu-west-1b` and `eu-west-1c` lose outbound internet access too, and cross-AZ data transfer adds latency and cost. In a real production setup where uptime matters, you would deploy one NAT Gateway per Availability Zone so each zone stays independent.

---

## 3. 21 Runs
To build muscle memory with the full plan-apply-verify-destroy loop, I ran the 18-resource network stack 21 separate times inside `class5_21runs/`, spread across multiple days (`run01`–`run07` on Dec 12, `run08`–`run14` on Dec 13, and `run15`–`run21` on Dec 15). Each run used its own unique VPC name and `/16` CIDR block, starting at `10.177.0.0/16` (`run01`) and stepping sequentially up to `10.197.0.0/16` (`run21`). Before applying any run, I saved the execution plan as a readable text file (`tfplan-<timestamp>.txt`) to double-check that Terraform was creating 18 new resources cleanly. After each apply finished, I refreshed the AWS VPC Console in `eu-west-1`, verified the Resource Map showed all 6 subnets, 3 route tables, the IGW, and the NAT Gateway, and saved the screenshot as `runNN_resource_map.jpg`. Right after capturing the screenshot, I ran `terraform destroy` and checked that `terraform state list` came back empty so no NAT Gateways or Elastic IPs were left behind burning money. By the end of run 21, the entire cycle—swapping CIDRs, reading plans, applying, checking the console, and tearing down—felt completely routine.
EOFcd ~/Documents/"Seir Foundations Homework"/module1/lesson4a_terraform

cat << 'EOF' > lesson4a_notes.md
# Module 1, Lesson 4A Notes — Terraform (Week 9)
**Author:** Jonathan Austin  
**Region:** `eu-west-1` (Ireland)  
**Provider:** `hashicorp/aws` v5.100.0

---

## 1. What Terraform Did
Instead of clicking through the AWS console over and over to build a VPC, subnets, gateways, and route tables, Terraform let me write the entire setup once in plain `.tf` files and let it handle the API calls. Running `terraform init` got the folder ready by pulling down the AWS provider plugin and writing the `.terraform.lock.hcl` file so the version stayed locked. From there, `terraform plan` gave me a dry run showing exactly what would be added, changed, or destroyed before anything touched my account, which saved me from guessing. When I finally ran `terraform apply`, Terraform built the network in the right dependency order, and when I ran `terraform destroy`, it tore everything back down in reverse order so I wasn't left paying for idle resources. Having all of this defined in code made it easy to repeat, troubleshoot, and verify every step.

---

## 2. Remote State and the Network
Keeping `terraform.tfstate` only on my laptop works for quick solo testing, but it's risky and doesn't work for a team. To fix that, I bootstrapped a dedicated, private, versioned, and AES-256 encrypted S3 bucket in its own separate `bootstrap_state/` folder first. Keeping the bucket in its own root module meant I could destroy all 18 network resources in `class5/` without accidentally wiping out my state bucket or its version history. After adding `A-backend.tf` with `use_lockfile = true`, I ran `terraform init -migrate-state` to move the local state file up into S3 and confirmed it landed there with `aws s3api head-object` (`EXIT_CODE=0`) and `terraform plan -detailed-exitcode` (`PLAN_EXIT=0`).

Building out the full 18-resource network (`1-VPC.tf` through `5-Route.tf`) in `eu-west-1` also taught me how AWS Provider v5 differs from v4. On the first try, the inline `route = [ { ... } ]` list syntax in `5-Route.tf` failed because v5 requires `core_network_arn` and rejects empty strings like `ipv6_cidr_block = ""`, while `vpc = true` on `aws_eip` threw a deprecation warning in favor of `domain = "vpc"`. Since the VPC, 6 subnets, Internet Gateway, Elastic IP, and NAT Gateway (10 resources) were already created before `5-Route.tf` failed, I saw firsthand that Terraform doesn't roll back on a partial apply—it saves what succeeded in state. Fixing `5-Route.tf` to use clean nested `route { ... }` blocks and running `terraform apply` again picked up right where it left off, adding the remaining 8 route table and association resources to reach 18 total.

Regarding the **single NAT Gateway** design in this lab: putting one NAT Gateway in a single public subnet (`eu-west-1a`) keeps lab costs down while letting all three private subnets reach the internet for updates. The trade-off is that it creates a single point of failure—if `eu-west-1a` has an outage, private subnets in `eu-west-1b` and `eu-west-1c` lose outbound internet access too, and cross-AZ data transfer adds latency and cost. In a real production setup where uptime matters, you would deploy one NAT Gateway per Availability Zone so each zone stays independent.

---

## 3. 21 Runs
To build muscle memory with the full plan-apply-verify-destroy loop, I ran the 18-resource network stack 21 separate times inside `class5_21runs/`, spread across multiple days (`run01`–`run07` on Dec 12, `run08`–`run14` on Dec 13, and `run15`–`run21` on Dec 15). Each run used its own unique VPC name and `/16` CIDR block, starting at `10.177.0.0/16` (`run01`) and stepping sequentially up to `10.197.0.0/16` (`run21`). Before applying any run, I saved the execution plan as a readable text file (`tfplan-<timestamp>.txt`) to double-check that Terraform was creating 18 new resources cleanly. After each apply finished, I refreshed the AWS VPC Console in `eu-west-1`, verified the Resource Map showed all 6 subnets, 3 route tables, the IGW, and the NAT Gateway, and saved the screenshot as `runNN_resource_map.jpg`. Right after capturing the screenshot, I ran `terraform destroy` and checked that `terraform state list` came back empty so no NAT Gateways or Elastic IPs were left behind burning money. By the end of run 21, the entire cycle—swapping CIDRs, reading plans, applying, checking the console, and tearing down—felt completely routine.

---

## BAM Extra Credit

### BAM_9.1 — Rename a Resource Without Destroying It
If `aws_vpc.mine` had 17 resources inside it (like the class network), the Step 2 plan without a `moved` block would have planned to destroy and recreate all of them because their dependencies reference the VPC ID—causing a complete outage in production. This connects directly to quiz question 6: a resource's Terraform address (`aws_vpc.mine`) is its identity in the state file, so renaming it without a `moved` block makes Terraform treat it as a brand-new resource instead of a rename.

### BAM_9.6 — Variables & Validation
Replacing hardcoded VPC names and CIDRs with variables (`variables.tf` + `terraform.tfvars`) lets the same configuration be reused safely across environments. Adding a `validation` block on `vpc_cidr` using `can(cidrnetmask(var.vpc_cidr))` caught an invalid value (`"not-a-cidr"`) before any AWS API calls ran. Changing a valid CIDR (`10.178.0.0/16` → `10.179.0.0/16`) showed `# forces replacement` (`1 to add, 0 to change, 1 to destroy`) because AWS does not allow modifying a VPC's primary CIDR block in place.

### BAM_9.2 — One NAT Gateway per AZ (Multi-AZ Fault Tolerance)
Replaced the single shared NAT Gateway and single private route table from `class5` with three Elastic IPs, three NAT Gateways (`nat-gw-eu-west-1a/b/c`), and three separate private route tables (`private-rt-eu-west-1a/b/c`) using `for_each`. Each private subnet now routes `0.0.0.0/0` through the NAT Gateway in its own Availability Zone, eliminating the single point of failure (and reducing cross-AZ data transfer costs) before destroying all 24 resources.

### BAM_9.7 — Refactor into a Module
Moved the network resources (`1-VPC.tf` through `5-Route.tf` plus `outputs.tf`) into a reusable local module at `./modules/network/` and called it via `module "network" { source = "./modules/network" }` in `main.tf`. Running `terraform init` and `terraform plan` cleanly mapped all 18 resources under the `module.network.*` address space (`module.network.aws_vpc.app1`, etc.) with `18 to add, 0 to change, 0 to destroy`.

### BAM_9.3 — Automated Terraform Runs (Bash Script)
Created `run_3x.sh` in `bam9_3_auto/` to automate three consecutive `terraform init`, `terraform validate`, and `terraform plan` cycles with timestamps logged to `bam9_3_runs.log`. Using `set -e` ensures the script stops immediately if any step fails.

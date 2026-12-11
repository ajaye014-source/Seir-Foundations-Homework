# Module 1, Lesson 4A Notes — Terraform Basics

## What Terraform did
Running `terraform init` initialized the local working directory, generated `.terraform.lock.hcl`, and downloaded the `hashicorp/aws` provider plugin (`v5.100.0`) into the hidden `.terraform/` folder so Terraform can communicate with the AWS EC2 API. Running `terraform fmt` standardized the HCL indentation, `terraform validate` verified that the configuration syntax and block attributes were valid, and `terraform plan` compared my desired configuration against the current state to preview adding 1 resource (`aws_vpc.app1`). When I executed `terraform apply` and confirmed with `yes`, Terraform called AWS to provision `aws_vpc.app1` (`vpc-016c3d698fb9a9d4d`) with CIDR `10.32.0.0/16` in `eu-west-1` and recorded all resource metadata in the local `terraform.tfstate` file inside my `class5` directory. During setup, I ran into two issues: an earlier folder had a cached `hashicorp/aws` provider mismatch against `.terraform.lock.hcl` plus a missing closing quote in `1-VPC.tf`, and `0-Auth.tf` initially referenced a nonexistent `eu-east-1` region until I corrected it to `eu-west-1`.

## Mistakes I made
* Used an invalid AWS region (`eu-east-1`) in `0-Auth.tf` before correcting it to `eu-west-1` (Europe / Ireland).
* Left an unclosed double quote on a tag string in an earlier draft of `1-VPC.tf`, causing `terraform validate` to fail.
* Ran Terraform commands from a parent directory (`12026`) before changing into `class5`, resulting in an empty state list until switching into the right folder.
* Encountered a provider checksum mismatch in an earlier directory's `.terraform/` cache before initializing cleanly in `class5`.

## Commands I now know by heart
* `terraform init` — initializes the working directory, lock file, and required provider plugins.
* `terraform fmt` — formats `.tf` configuration files to canonical HCL style.
* `terraform validate` — checks `.tf` syntax and internal configuration consistency without hitting AWS.
* `terraform plan` — previews what infrastructure Terraform will create, update, or destroy.
* `terraform apply` — provisions or updates real cloud resources and writes the result to `terraform.tfstate`.
* `terraform state list` — lists every resource currently tracked in `terraform.tfstate`.
* `terraform state show aws_vpc.app1` — displays all attributes, IDs, ARNs, and tags of a tracked resource.

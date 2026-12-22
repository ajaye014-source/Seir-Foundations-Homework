# Module 1, Lesson 4A — Terraform (Week 9)
**Student:** Jonathan Austin  
**Region:** `eu-west-1` (Ireland)  
**Prior Week Reference:** [Week 7 — VPC (`../lesson4_vpc/`)](../lesson4_vpc/)

---

## Overview
This folder contains my completed work for the SEIR Foundations Module 1, Lesson 4A Terraform curriculum:
- Bootstrapped a remote S3 backend (`class5/bootstrap_state/`), migrated local state to S3 with native locking (`use_lockfile = true`), deployed the 18-resource VPC network stack, and tore it down while keeping the state bucket intact.
- Completed all **21/21 runs** of the 21-run challenge (`run01`–`run21`, `10.177.0.0/16` through `10.197.0.0/16`), documenting every run with a saved plan text file and an AWS VPC Resource Map screenshot, followed by a clean `terraform destroy`.
- Documented troubleshooting notes, AWS Provider v5 updates (`route {}` blocks and `domain = "vpc"`), and interview responses in plain language.

---

## Lab & Coursework Evidence Checklist
### Core Lab & BAM Screenshots (`screenshots/`)
- [x] `screenshots/tf_prereq_check.jpg` — Tooling & prerequisite verification
- [x] `screenshots/tf_apply.jpg` — Initial VPC apply
- [x] `screenshots/tf_vpc_console.jpg` — Initial VPC console verification
- [x] `screenshots/tf_bootstrap.jpg` — S3 remote state bucket bootstrap
- [x] `screenshots/tf_migrate.jpg` — State migration to S3 (`EXIT_CODE=0`, `PLAN_EXIT=0`, `AES256`)
- [x] `screenshots/tf_network_apply.jpg` — Full 18-resource network apply (`8 added, 1 changed, 0 destroyed`)
- [x] `screenshots/tf_network_console.jpg` — VPC Resource Map (`app1`, 6 subnets, 3 route tables, `app1_IG`, `nat`)
- [x] `screenshots/tf_destroy.jpg` — Clean teardown (`18 destroyed`, `S3_BUCKET_KEPT=0`, account ID blurred)
- [x] `screenshots/BAM_8.1.jpg` — BAM 8.1 verification

### Coursework & Quiz Screenshots (`screenshots/`)
- [x] `screenshots/Maarek_Section12_quiz.jpg` — Maarek Section 12 (Amazon S3 Introduction) quiz
- [x] `screenshots/Maarek_Section13_quiz.jpg` — Maarek Section 13 (Advanced Amazon S3) quiz
- [x] `screenshots/Udemy_TFCert_Sections3-4.jpg` — Terraform Associate 004 Exam Prep (Sections 3–4)
- [x] `screenshots/Udemy_AWSTF_Sections2-3.jpg` — Terraform on AWS with SRE & IaC DevOps (Sections 2–3)

### Written Deliverables
- [x] `terraform_interview_JonathanAustin.txt` — 12 interview questions (3 easy, 6 medium, 3 hard)
- [x] `lesson4a_notes.md` — Notes covering Terraform workflow, remote state/network, and 21 runs
- [x] `README.md` — Evidence checklist and 21-run table

---

## 21-Run Challenge Evidence Table
| Run | VPC CIDR | Resource Map Screenshot | Plan Text File | Destroyed |
| :--- | :--- | :--- | :--- | :--- |
| `run01` | `10.177.0.0/16` | `runs/run01/run01_resource_map.jpg` | `runs/run01/tfplan-*.txt` | Yes |
| `run02` | `10.178.0.0/16` | `runs/run02/run02_resource_map.jpg` | `runs/run02/tfplan-*.txt` | Yes |
| `run03` | `10.179.0.0/16` | `runs/run03/run03_resource_map.jpg` | `runs/run03/tfplan-*.txt` | Yes |
| `run04` | `10.180.0.0/16` | `runs/run04/run04_resource_map.jpg` | `runs/run04/tfplan-*.txt` | Yes |
| `run05` | `10.181.0.0/16` | `runs/run05/run05_resource_map.jpg` | `runs/run05/tfplan-*.txt` | Yes |
| `run06` | `10.182.0.0/16` | `runs/run06/run06_resource_map.jpg` | `runs/run06/tfplan-*.txt` | Yes |
| `run07` | `10.183.0.0/16` | `runs/run07/run07_resource_map.jpg` | `runs/run07/tfplan-*.txt` | Yes |
| `run08` | `10.184.0.0/16` | `runs/run08/run08_resource_map.jpg` | `runs/run08/tfplan-*.txt` | Yes |
| `run09` | `10.185.0.0/16` | `runs/run09/run09_resource_map.jpg` | `runs/run09/tfplan-*.txt` | Yes |
| `run10` | `10.186.0.0/16` | `runs/run10/run10_resource_map.jpg` | `runs/run10/tfplan-*.txt` | Yes |
| `run11` | `10.187.0.0/16` | `runs/run11/run11_resource_map.jpg` | `runs/run11/tfplan-*.txt` | Yes |
| `run12` | `10.188.0.0/16` | `runs/run12/run12_resource_map.jpg` | `runs/run12/tfplan-*.txt` | Yes |
| `run13` | `10.189.0.0/16` | `runs/run13/run13_resource_map.jpg` | `runs/run13/tfplan-*.txt` | Yes |
| `run14` | `10.190.0.0/16` | `runs/run14/run14_resource_map.jpg` | `runs/run14/tfplan-*.txt` | Yes |
| `run15` | `10.191.0.0/16` | `runs/run15/run15_resource_map.jpg` | `runs/run15/tfplan-*.txt` | Yes |
| `run16` | `10.192.0.0/16` | `runs/run16/run16_resource_map.jpg` | `runs/run16/tfplan-*.txt` | Yes |
| `run17` | `10.193.0.0/16` | `runs/run17/run17_resource_map.jpg` | `runs/run17/tfplan-*.txt` | Yes |
| `run18` | `10.194.0.0/16` | `runs/run18/run18_resource_map.jpg` | `runs/run18/tfplan-*.txt` | Yes |
| `run19` | `10.195.0.0/16` | `runs/run19/run19_resource_map.jpg` | `runs/run19/tfplan-*.txt` | Yes |
| `run20` | `10.196.0.0/16` | `runs/run20/run20_resource_map.jpg` | `runs/run20/tfplan-*.txt` | Yes |
| `run21` | `10.197.0.0/16` | `runs/run21/run21_resource_map.jpg` | `runs/run21/tfplan-*.txt` | Yes |

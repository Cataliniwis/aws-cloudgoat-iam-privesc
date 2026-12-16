# ☁️ AWS Pentesting: IAM Privilege Escalation (CloudGoat `iam_privesc_by_attachment`)

[![AWS](https://img.shields.io/badge/AWS-IAM_·_EC2_·_STS-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![CloudGoat](https://img.shields.io/badge/Rhino-CloudGoat-8B0000)](https://github.com/RhinoSecurityLabs/cloudgoat)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

> **Cloud pentesting** lab in a vulnerable environment deployed with **CloudGoat** (Rhino Security Labs). Starting from the credentials of a low-privilege IAM user, I enumerated the account, accessed an EC2 instance and used the **Instance Metadata Service (IMDS)** to obtain temporary credentials for a role with **administrative permissions (`Action: *`, `Resource: *`)**.

---

## 📋 Table of contents

- [Scenario](#-scenario)
- [Attack chain](#️-attack-chain)
- [Tools](#️-tools)
- [Findings](#-findings)
- [Remediation recommendations](#️-remediation-recommendations)
- [Repository structure](#-repository-structure)
- [Lessons learned](#-lessons-learned)
- [Author](#-author)

---

## 🎯 Scenario

`iam_privesc_by_attachment` simulates a common mistake: an IAM user who *looks* limited gains privileged access thanks to an **IAM role attached to an EC2 instance**.

CloudGoat uses **Terraform** to deploy IAM users and roles, policies, a VPC with a subnet and gateway, an EC2 instance, and a Security Group restricted to the attacker's IP (a `/32` whitelist).

---

## ⚔️ Attack chain

```mermaid
flowchart TD
    A[Low-privilege IAM<br/>user credentials] --> B[IAM enumeration<br/>roles · instance profiles · policies]
    B --> C[EC2 enumeration<br/>instance · public IP · Security Group]
    C --> D[SSH access to the instance]
    D --> E[IMDS: 169.254.169.254<br/>role name + STS credentials]
    E --> F['pwned' profile in AWS CLI<br/>sts get-caller-identity = assumed-role]
    F --> G[Role policy:<br/>Action * · Resource *<br/>= full account control]
```

| Phase | Action | Result |
|---|---|---|
| 1. Setup | `cloudgoat config` + `cloudgoat create iam_privesc_by_attachment` | Infrastructure deployed with Terraform |
| 2. Initial access | AWS CLI profile with the vulnerable user's credentials | `sts get-caller-identity` confirms the identity |
| 3. IAM enumeration | `list-roles`, `list-instance-profiles`, `list-attached-user-policies` | A "weak" role and a "powerful" one identified |
| 4. EC2 enumeration | `describe-instances`, `describe-security-groups` | Active instance, SSH allowed only from the attacker's IP, egress `0.0.0.0/0` |
| 5. Instance access | `ssh -i <key>.pem ubuntu@<IP>` | Shell on Ubuntu 22.04 |
| 6. Credential theft | `curl` to IMDS (`/latest/meta-data/iam/security-credentials/`) | `AccessKeyId`, `SecretAccessKey`, `Token` |
| 7. Escalation | `pwned` profile + `sts get-caller-identity` | Operating as `assumed-role/...` |
| 8. Impact | `list-attached-role-policies` + `get-policy-version` | Policy with **`"Action": "*"`, `"Resource": "*"`** |
| 9. Cleanup | `cloudgoat destroy` | Resources removed, no residual costs |

📄 Step-by-step commands, with generic values, are in [`docs/comandos.md`](./docs/comandos.md).

---

## 🛠️ Tools

| Tool | Use |
|---|---|
| **CloudGoat** | Deployment of the vulnerable scenario |
| **Terraform** | Infrastructure as code (used by CloudGoat) |
| **AWS CLI v2** | Enumeration and exploitation |
| **Poetry / Docker** | CloudGoat dependencies |
| **Kali Linux** | Attacker machine |

---

## 🚨 Findings

| # | Finding | Severity | Impact |
|---|---|---|---|
| 1 | EC2 instance role with a **`*:*`** policy | 🔴 Critical | Anyone who accesses the instance controls the whole account |
| 2 | **IMDSv1** accessible without a session token | 🟠 High | Role credentials obtainable with a simple `curl` from the instance |
| 3 | IAM user with permissions that allow pivoting to the privileged role | 🟠 High | Privilege escalation from a "limited" identity |
| 4 | Security Group with **egress `0.0.0.0/0`** | 🟡 Medium | Facilitates exfiltration and reverse shells |

---

## 🛡️ Remediation recommendations

- **Least privilege:** forbid `Action: "*"` / `Resource: "*"` policies on instance roles and grant only the actions the workload needs.
- **Require IMDSv2:**
  ```bash
  aws ec2 modify-instance-metadata-options --instance-id <ID> \
      --http-tokens required --http-put-response-hop-limit 1
  ```
- **Restrict** `iam:PassRole`, `iam:AddRoleToInstanceProfile` and `iam:RemoveRoleFromInstanceProfile` with conditions on the resource ARN.
- **Detection:** CloudTrail + GuardDuty (the `InstanceCredentialExfiltration` alert fires when instance credentials are used outside AWS).
- **Periodic review with IAM Access Analyzer** and limiting Security Group egress traffic.

---

## 📁 Repository structure

```
.
├── README.md
├── LICENSE
└── docs/
    ├── comandos.md                     # Step-by-step with AWS CLI (generic values)
    └── politica-minimo-privilegio.json # Example scoped policy for the role
```

---

## 💡 Lessons learned

- ✅ In the cloud, **identity is the new perimeter**: a misconfigured role is worth more than an open port.
- ✅ **IMDS is a key target** after compromising an instance. IMDSv2 greatly reduces that risk.
- ✅ **Enumerate before exploiting:** roles, *instance profiles* and policies tell the whole story.
- ✅ **Always clean up the lab** (`cloudgoat destroy`) to leave no vulnerable resources or costs.

---

## 👩‍💻 Author

**Catalina Rebolledo Rojas** · [@Cataliniwis](https://github.com/Cataliniwis)

*Red Team Diploma* · 2025

---

## 📄 License

This project is distributed under the MIT License. See [LICENSE](./LICENSE).

---

> ⚠️ **Disclaimer:** academic lab in my own AWS account, with an intentionally vulnerable scenario. Account IDs, access keys, tokens, IP addresses and resource identifiers were removed. **Do not use these techniques on infrastructure without explicit authorization.**

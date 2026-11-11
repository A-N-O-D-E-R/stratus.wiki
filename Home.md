# Stratus

A self-hosted cloud on **Proxmox VE** that speaks the **AWS API**. Point `aws --endpoint-url`, the AWS SDKs or the
Terraform AWS provider (custom endpoints) at Stratus and keep your tooling.

- [[User Guide|User-Guide]]: run Stratus, prepare Proxmox, use it with the AWS CLI and Terraform
- [[Supported APIs|Supported-APIs]]: what each service implements today
- [[Architecture]]: how a request becomes a VM
- [[Security model|Security]]: authentication, authorization, what is not protected yet
- [[Development]]: build, tests, the Proxmox lab
- Roadmap: [plan/ROADMAP.md](https://github.com/A-N-O-D-E-R/stratus/blob/main/plan/ROADMAP.md); missing parts are
  [issues](https://github.com/A-N-O-D-E-R/stratus/issues)

**Scope**: EC2, ECS, EBS, VPC, S3, IAM, Route 53, ELB, ACM, CloudWatch, Bedrock, Lambda, API Gateway, built in
phases (0, A, A', B, C). Phase A (IAM, EC2, EBS, VPC, S3) is functional and verified on a real Proxmox node.

Stratus is not affiliated with Amazon Web Services; it implements AWS-compatible wire protocols.

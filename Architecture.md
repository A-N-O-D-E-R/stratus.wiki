# Architecture

```
AWS CLI / SDK / Terraform
        │  SigV4-signed HTTP (query, ec2, rest-xml protocols)
        ▼
┌──────────────────── Stratus control plane (Spring Boot, Java 25) ───────────────────┐
│ api      SigV4 verification (keys and session credentials from IAM), protocol      │
│          (de)serialization driven by the botocore service models                   │
│ iam/sts  accounts, users, groups, roles, keys, policies, evaluation, AssumeRole    │
│ ec2      instances, images, key pairs, VPCs, subnets, security groups, EIPs, EBS   │
│ s3       gateway in front of Garage / Ceph RGW (auth, ownership, policies)         │
│ jobs     Postgres job queue: every mutation returns the AWS transitional state     │
│          (pending, attaching, ...) and a job drives the real work, idempotently    │
│ scheduler  node registry and capacity reservations                                 │
└────────────────────────────────────────────────────────────────────────────────────┘
        │ virtualization SDK (io.virtualization.sdk)            │ S3 (SigV4, re-signed)
        ▼                                                        ▼
   Proxmox VE API (clone, config, firewall, storage)         Garage / Ceph RGW
```

## Key decisions

- **Wire protocol, not look-alike**: requests and responses follow the AWS protocol of each service, including
  error codes, XML namespaces, request ids, pagination tokens and id formats (`i-`, `vol-`, `AKIA`...). Shapes
  come from botocore's `service-2.json` (Apache-2.0), loaded at runtime: no generated classes.
- **Everything authenticated**: every AWS route verifies SigV4 against IAM. Operator routes live under `/internal/**`.
- **Async semantics**: mutating calls return immediately with the AWS transitional state; a Postgres job does the
  hypervisor work and retries with backoff. Jobs check state first, so a retry never duplicates a VM or a volume.
- **The hypervisor behind an SDK**: the control plane never calls Proxmox directly; missing capabilities are added
  to the [virtualization SDK](https://github.com/A-N-O-D-E-R/JoePenShip).

## How things map onto Proxmox

| AWS | Proxmox |
|---|---|
| AMI | VM template (VMID = `templateRef`) |
| Instance | Full clone, cores/memory from the instance type, cloud-init (SSH key, private IP, DNS) |
| Security group | VM firewall: `firewall=1` on NICs, DROP policies, ACCEPT rules; group references expanded to member IPs |
| EBS volume | Standalone disk owned by VMID 999999999 (never deleted on detach or VM destroy), hot-plugged as `scsi1..21` |
| Root volume | The clone's boot disk (deleted with the instance) |
| VPC / subnet | Bookkeeping + subnet router on the node bridge (one flat bridge until SDN) |
| Elastic IP | Bookkeeping from an operator pool (no NAT yet) |
| S3 | Garage / Ceph RGW behind the gateway |

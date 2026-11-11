# Stratus user guide

Stratus is a self-hosted cloud on Proxmox VE that speaks the AWS API. You keep your tools:
`aws --endpoint-url`, the AWS SDKs, and the Terraform AWS provider with custom endpoints.

> Status: early. Phase A (IAM, EC2, EBS, VPC, S3) works and is verified on a real Proxmox node;
> see [plan/ROADMAP.md](https://github.com/A-N-O-D-E-R/stratus/blob/main/plan/ROADMAP.md) and the open issues for what is missing.
> **The operator API (`/internal/**`) has no authentication yet: never expose it beyond a trusted network.**

## 1. What you need

| Component | Why |
|---|---|
| Postgres 15+ | Stratus state (schema migrated automatically by Liquibase) |
| A Proxmox VE 8/9 node or cluster + an API token | Instances, volumes, firewall |
| A cloud-init VM template on Proxmox (e.g. Debian 13 genericcloud) | Becomes an AMI |
| Garage or Ceph RGW (optional) | S3 backend; Stratus fronts it |

## 2. Run Stratus

### Docker (released images)

```bash
docker run -d --name stratus -p 8080:8080 \
  -e DB_HOST=db.example -e DB_PORT=5432 -e DB_NAME=stratus -e DB_USER=stratus -e DB_PASSWORD=... \
  -e STRATUS_MASTER_KEY="$(openssl rand -base64 32)" \
  -e STRATUS_ACCOUNT_ID=123456789012 \
  -e STRATUS_ROOT_ACCESS_KEY_ID=AKIAEXAMPLEROOT00001 \
  -e STRATUS_ROOT_SECRET_ACCESS_KEY="$(openssl rand -hex 20)" \
  -e STRATUS_REGION=lab-1 -e STRATUS_ENDPOINT_HOST=stratus.example:8080 \
  -e VIRTUALIZATION_PROVIDERS_LAB_TYPE=proxmox \
  -e VIRTUALIZATION_PROVIDERS_LAB_ENDPOINT=https://pve1.example:8006 \
  -e VIRTUALIZATION_PROVIDERS_LAB_TOKENID='stratus@pve!control-plane' \
  -e VIRTUALIZATION_PROVIDERS_LAB_TOKENSECRET=... \
  ghcr.io/a-n-o-d-e-r/stratus:latest
curl http://localhost:8080/internal/health   # {"status":"UP"}
```

**Keep `STRATUS_MASTER_KEY`.** Access-key secrets and session credentials are encrypted with it; losing it
loses them.

### From source

JDK 25 and Docker. The virtualization SDK is built from source first:

```bash
git clone -b feat/proxmox-volumes https://github.com/A-N-O-D-E-R/JoePenShip.git virtualization-sdk
(cd virtualization-sdk && ./mvnw -q -DskipTests -pl virtualization-spring-boot-starter -am install)
docker compose up -d                       # dev Postgres on :5433
cd backend && ./mvnw spring-boot:run       # same environment variables as above
```

## 3. Configuration

| Variable | Default | Meaning |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | `localhost`, `5433`, `stratus`, `stratus`, `stratus` | Postgres |
| `STRATUS_MASTER_KEY` | **required** | AES-256 key (base64, 32 bytes) for stored secrets |
| `STRATUS_ACCOUNT_ID` | `000000000000` | First account, created at start |
| `STRATUS_ROOT_ACCESS_KEY_ID`, `STRATUS_ROOT_SECRET_ACCESS_KEY` | unset | Root access key of that account (unset = none created) |
| `STRATUS_REGION` | `lab-1` | The single region; AZ is `<region>a` |
| `STRATUS_ENDPOINT_HOST` | `localhost:8080` | Host clients use (endpoints in responses) |
| `VIRTUALIZATION_PROVIDERS_<NAME>_TYPE`, `_ENDPOINT`, `_TOKENID`, `_TOKENSECRET`, `_VERIFYSSL` | none | A Proxmox cluster (`type=proxmox`); `<NAME>` (lower-cased) is the cluster name used when registering nodes. Spring drops dashes in environment variable names: `token-id` → `TOKENID` |
| `STRATUS_PUBLIC_IP_POOLS` | unset | CIDRs for Elastic IPs, comma-separated |
| `STRATUS_GUEST_NAMESERVERS` | unset | DNS servers given to instances (cloud-init) |
| `STRATUS_VOLUME_POOL` | `local` | Proxmox storage for EBS volumes (use shared storage in a cluster) |
| `STRATUS_S3_BACKEND_ENDPOINT`, `..._ACCESS_KEY_ID`, `..._SECRET_ACCESS_KEY` | unset | S3 backend; unset = S3 disabled. Its S3 region must equal `STRATUS_REGION` |
| `STRATUS_S3_MAX_BODY_BYTES` | 64 MiB | Request bodies are buffered in memory |

## 4. Prepare Proxmox

1. **API token**: `pveum user token add root@pam stratus --privsep 0` (or a dedicated user with VM, datastore and
   SDN privileges).
2. **Datacenter firewall on** (security groups are enforced per VM, which needs it):
   `/etc/pve/firewall/cluster.fw` with `[OPTIONS] enable: 1`. Keep `policy_in: ACCEPT` at datacenter level
   unless you have host rules for SSH/8006.
3. **Template**: a cloud-init image as a template, e.g.
   ```bash
   qm create 9000 --name debian-13 --memory 512 --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci
   qm set 9000 --scsi0 local:0,import-from=/root/debian-13-genericcloud-amd64.qcow2
   qm set 9000 --ide2 local:cloudinit --boot order=scsi0 --serial0 socket --vga serial0
   qm template 9000
   ```
4. **Network**: until SDN support lands, every VPC shares the template's bridge. The bridge must carry the
   subnet routers (`base + 1` of each subnet; the default VPC subnet is `172.31.0.0/20`, router `172.31.0.1`)
   and NAT outbound traffic.

## 5. Register the node and the AMI (operator API)

```bash
curl -X POST localhost:8080/internal/nodes -H 'Content-Type: application/json' -d '{
  "name": "pve1", "cluster": "lab", "apiUrl": "https://pve1.example:8006",
  "status": "ONLINE", "enabled": true, "totalVcpus": 32, "totalMemoryMb": 131072, "totalDiskGb": 2000, "totalGpus": 0}'
curl -X POST localhost:8080/internal/images -H 'Content-Type: application/json' -d '{
  "name": "debian-13", "templateRef": "9000", "rootDiskGb": 20}'          # -> {"imageId": "ami-..."}
```

`name` must be the Proxmox node name, `cluster` the provider name from the configuration.

## 6. Use it

```bash
export AWS_ACCESS_KEY_ID=AKIAEXAMPLEROOT00001 AWS_SECRET_ACCESS_KEY=... AWS_REGION=lab-1
E=http://stratus.example:8080

aws --endpoint-url $E sts get-caller-identity
aws --endpoint-url $E ec2 import-key-pair --key-name me --public-key-material fileb://~/.ssh/id_ed25519.pub
aws --endpoint-url $E ec2 run-instances --image-id ami-... --instance-type t3.micro --key-name me
aws --endpoint-url $E ec2 describe-instances
aws --endpoint-url $E iam create-user --user-name ci
aws configure set default.s3.addressing_style path   # Stratus serves path-style S3 only
aws --endpoint-url $E s3 mb s3://my-bucket
```

### Terraform

```hcl
provider "aws" {
  region                      = "lab-1"
  skip_region_validation      = true
  skip_metadata_api_check     = true
  s3_use_path_style           = true
  endpoints {
    ec2       = "http://stratus.example:8080"
    sts       = "http://stratus.example:8080"
    iam       = "http://stratus.example:8080"
    s3        = "http://stratus.example:8080"
    s3control = "http://stratus.example:8080"
  }
}
```

The provider signs every service for `us-east-1` once a custom S3 endpoint is set; Stratus accepts that
(`stratus.accepted-signing-regions`). S3 Control calls go to `<account-id>.<endpoint-host>`: give the endpoint host
a wildcard DNS record. A complete stack that Stratus applies and destroys in its tests:
[`backend/src/test/resources/terraform/main.tf`](https://github.com/A-N-O-D-E-R/stratus/blob/main/backend/src/test/resources/terraform/main.tf).

## 7. What works

See the [wiki](Supported-APIs) for the operation list. In short:
IAM users, groups, roles, access keys, managed/inline policies with evaluation and conditions; STS
GetCallerIdentity and AssumeRole; EC2 instances, key pairs, tags, VPCs, subnets, security groups (enforced in the
Proxmox firewall), Elastic IPs, EBS volumes; S3 buckets and objects through Garage/Ceph RGW, bucket policies.

Known limits: one region; all VPCs share one bridge (no isolation yet); no EBS snapshots; no instance profiles;
no presigned S3 URLs. Each is tracked as an issue.

# Development

```bash
# The virtualization SDK (until it is published)
git clone -b feat/proxmox-volumes https://github.com/A-N-O-D-E-R/JoePenShip.git ../virtualization-sdk
(cd ../virtualization-sdk && ./mvnw -q -DskipTests -pl virtualization-spring-boot-starter -am install)

cd backend
./mvnw test          # Postgres and Garage run as Testcontainers (needs Docker)
```

JDK 25 is required (`sdk env` reads `.sdkmanrc`). A change is done when `./mvnw test` passes. Conventions are in
[AGENTS.md](https://github.com/A-N-O-D-E-R/stratus/blob/main/AGENTS.md): botocore models instead of hand-written
shapes, Liquibase changesets for the schema, a real-SDK test for each new operation.

## Opt-in tests

| Test | Needs | Run |
|---|---|---|
| `TerraformTest` | OpenTofu or Terraform | `./mvnw test -Dtest=TerraformTest -Dstratus.tofu=/path/to/tofu` |
| `ProxmoxLabTest` | A Proxmox node + token | `PROXMOX_LAB_TOKEN='user@realm!id=secret' ./mvnw test -Dtest=ProxmoxLabTest -Dstratus.lab=https://host:8006 [-Dstratus.lab.ssh=./ssh-to-node]` |

`ProxmoxLabTest` launches a real instance through the AWS SDK, checks its configuration and firewall, attaches an
EBS volume, and (with `stratus.lab.ssh`) checks real traffic: SSH reachable while the security group allows it,
dropped after the revoke.

## A single-node Proxmox lab without a spare machine

Proxmox VE 9 can run nested in a VM on a laptop with KVM (4 GB RAM is enough for small tests):
Debian 13 genericcloud image + cloud-init, then `apt install proxmox-ve` from the `pve-no-subscription`
repository. Things that bite: set the GRUB install device (`grub-pc/install_devices`), create `/run/network`
before `ifup` on cloud images, give the bridge the subnet router addresses and NAT, enable the datacenter firewall.

## Releases

Push a tag `vX.Y.Z`: GitHub Actions runs the tests and publishes `ghcr.io/a-n-o-d-e-r/stratus:X.Y.Z` (and `latest`).

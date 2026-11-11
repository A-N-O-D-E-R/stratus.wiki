# Security model

- **Authentication**: every AWS route requires a valid SigV4 signature (header form; presigned URLs are not
  supported yet). Keys: account root keys, IAM user keys, STS session credentials (token checked, expiry enforced).
  Secrets are stored encrypted (AES-256-GCM, `STRATUS_MASTER_KEY`); session tokens only as hashes.
- **Authorization**: IAM identity policies, role trust policies and S3 bucket policies, evaluated as AWS does.
  Whatever Stratus cannot evaluate (unknown condition keys, unresolved resources) fails closed: an Allow does not
  apply, a Deny does.
- **Tenancy**: accounts are the isolation boundary; resources are always scoped by account. S3 objects are stored
  under one backend key, so Stratus checks bucket ownership and policies (including copy sources) itself.
- **Network**: security groups are enforced per VM in the Proxmox firewall (stateful, default deny both ways).

## Known gaps (do not deploy beyond a lab before they are closed)

- `/internal/**` (node and image registration) has **no authentication**.
- All VPCs share one bridge: instances of different VPCs are not network-isolated.
- `aws:SourceIp` is the TCP peer: behind a reverse proxy it is the proxy's address.

Report security issues privately to the maintainer rather than in public issues.

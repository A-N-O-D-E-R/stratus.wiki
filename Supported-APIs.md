# Supported APIs

Everything listed is tested through the real AWS SDK for Java v2; most of it also through Terraform.

## IAM
Users, groups (membership), roles (trust policies), access keys (2 per user, `AKIA…`), tags; managed policies with
versions (AWS-managed: `AdministratorAccess`), inline policies on users, groups and roles.
Evaluation: explicit Deny > Allow > implicit deny; `Action`/`NotAction`, `Resource`/`NotResource`, wildcards,
conditions (String*, Arn*, Numeric*, Date*, Bool, IpAddress, Null, IfExists, ForAllValues/ForAnyValue) and `${…}`
variables. Unknown condition keys fail closed.

## STS
`GetCallerIdentity`, `AssumeRole` (session policies, chaining capped at 1 h, `ExternalId` conditions). Session
credentials (`ASIA…` + token) are verified on every request and revoked with the role.

## EC2
- Instances: `RunInstances` (ClientToken, MinCount/MaxCount, key pair, subnet, groups, private IP, inline primary
  ENI), `DescribeInstances`, `Start/Stop/Reboot/TerminateInstances`, `DescribeInstanceAttribute`,
  `DescribeInstanceTypes`, `DescribeImages`, `DescribeRegions`, `DescribeAvailabilityZones`
- Key pairs: `ImportKeyPair` (rsa, ed25519), `CreateKeyPair` (rsa), `Describe/DeleteKeyPair`
- Tags: `CreateTags`, `DeleteTags`, `DescribeTags`, `TagSpecifications`
- VPC: `Create/Describe/DeleteVpc`, `Describe/ModifyVpcAttribute`, `Create/Describe/DeleteSubnet`,
  `ModifySubnetAttribute`, `DescribeRouteTables` and `DescribeNetworkAcls` (read-only main/default),
  `DescribeNetworkInterfaces` (primary ENIs)
- Security groups: `Create/Describe/DeleteSecurityGroup`, `Authorize/RevokeSecurityGroupIngress/Egress`
  (enforced in the Proxmox firewall)
- Elastic IPs: `Allocate/Associate/Disassociate/ReleaseAddress`, `DescribeAddresses`, `DescribeAddressesAttribute`
- EBS: `Create/Describe/DeleteVolume`, `Attach/DetachVolume`, `ModifyVolume` (grow, attached volumes),
  `DescribeVolumesModifications`, `DescribeVolumeAttribute`; root volumes in `BlockDeviceMappings`

## S3 (path-style)
Buckets and objects through Garage/Ceph RGW: all upload encodings (aws-chunked, signed chunks, trailers), bucket
ownership per account, `ListBuckets`, bucket tags (also via S3 Control), bucket policies (cross-account access),
per-request IAM actions and resources, copy sources checked.

## Not yet
EBS snapshots, instance profiles / metadata service, SDN isolation between VPCs, presigned S3 URLs, virtual-hosted
S3, and the Phase B/C services (Route 53, ELB, ACM, CloudWatch, Bedrock, Lambda, API Gateway, ECS). See the issues.

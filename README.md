# Multi-Cloud Terraform Modules

Reusable, opinionated **Terraform modules** for provisioning consistent foundations across
**AWS, Microsoft Azure, and GCP** — the building blocks I use for hybrid / multi-cloud
landing zones and migration programs.

> Reference modules. Inputs use safe defaults; wire your own backends and identities.

## Goals
- **One interface, three clouds** — consistent variable names and tagging across providers.
- **Secure by default** — private networking, encryption at rest, no public buckets.
- **Composable** — small modules you assemble into environment stacks.

## Modules

| Module | AWS | Azure | GCP |
|--------|-----|-------|-----|
| `network` | VPC + subnets + NAT | VNet + subnets + NAT GW | VPC + subnets + Cloud NAT |
| `object-store` | S3 (KMS, block-public) | Storage Account (private) | GCS (CMEK, uniform access) |
| `kubernetes` | EKS | AKS | GKE |
| `tags` | normalized label/tag map for all three |

```
modules/
├── aws/network/
├── azure/network/
├── gcp/network/
├── aws/object-store/
└── common/tags/
```

## Example — consistent tagging across clouds

```hcl
module "tags" {
  source      = "./modules/common/tags"
  environment = "prod"
  cost_center = "platform-engineering"
  owner       = "cloud-architecture"
}

module "network_aws" {
  source     = "./modules/aws/network"
  cidr_block = "10.10.0.0/16"
  tags       = module.tags.tags
}
```

## Conventions
- Backends: remote state per cloud (S3+DynamoDB / Azure Storage / GCS).
- Naming: `${env}-${workload}-${cloud}-${resource}`.
- Every module emits outputs for IDs, ARNs/resource-IDs, and endpoints.

---
Maintained by **Rajiv Das Gupta** — Cloud & Platform Architecture Leader ·
[linkedin.com/in/rajiv-dg-cloud](https://www.linkedin.com/in/rajiv-dg-cloud/)

# GCP Landing Zones

Central index of the landing zone designs in this repository.

## Catalogue

| Landing zone | Use case | Main services | Environments | Status |
| --- | --- | --- | --- | --- |
| [Confluent Cloud to BigQuery](landing-zones/gcp-confluent-landing-zone/GCP Landing Zone: Confluent Cloud to BigQuery via Dataflow.md)  | Stream Kafka events, run ETL, load to BigQuery | Private Service Connect, Dataflow, BigQuery, Secret Manager | dev, uat, prod | Draft design |

## Common standards

The designs listed here are expected to follow these, unless their own README says otherwise.

- **Hierarchy:** Organization → Folder → Project → Service.
- **Environments:** separate dev, uat and prod folders, plus a common folder for shared services.
- **Access:** least-privilege IAM through groups and service accounts.
- **Network:** private connectivity and no public IPs on workloads.
- **Secrets:** stored in Secret Manager, never in the repository.
- **Deployment:** infrastructure as code with Terraform.
- **Cost:** budgets, alerts and resource labels.

## Repository layout

```text
.
├── README.md
└── landing-zones/
    └── gcp-confluent-landing-zone/
        ├── README.md
        ├── images/
        └── diagrams/
```

## Adding a landing zone

1. Create `landing-zones/<name>/` with its own `README.md`, `images/` and `diagrams/`.
2. In that README, cover assumptions, architecture, environments, network, IAM, security, billing and operations.
3. Add a row to the catalogue table above.
4. Open a pull request for review.

Status values: Draft design, Approved, Deployed.

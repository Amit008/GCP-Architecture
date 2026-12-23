# GCP Landing Zone: Confluent Cloud to BigQuery via Dataflow

Reference architecture for streaming events from Confluent Cloud into BigQuery over private networking.

**Contents:** [Assumptions](#assumptions) · [Architecture](#architecture) · [Environments](#environments) · [Network](#network) · [Pipeline](#pipeline) · [BigQuery](#bigquery) · [IAM](#iam) · [Security](#security) · [Billing](#billing) · [Operations](#operations) · [Build order](#build-order) · [Open decisions](#open-decisions)

## Assumptions

- Confluent Cloud, Dataflow and BigQuery are all in `europe-west4`.
- Each environment has its own Dedicated, multi-zone Kafka cluster on a Private Service Connect (PSC) network.
- Events are Avro with Confluent Schema Registry. Latency of seconds is acceptable.

## Architecture

![Architecture](../images/gcp_confluent_landing_zone.png)

Names are shown without the environment suffix. Arrows show data flow; Dataflow workers open the connection to Kafka.

## Environments

![Dev, UAT and prod](../images/gcp_three_environments.png)

| Folder | Project | Contents |
| --- | --- | --- |
| dev, uat, prod | `prj-net-host-<env>` | Shared VPC, PSC endpoints, DNS, firewall, Cloud NAT |
| dev, uat, prod | `prj-security-<env>` | Secret Manager, Cloud KMS |
| dev, uat, prod | `prj-data-ingest-<env>` | Dataflow, staging and temp buckets |
| dev, uat, prod | `prj-data-bq-<env>` | BigQuery datasets |
| dev, uat, prod | `prj-ops-<env>` | Environment logs and monitoring |
| common | `prj-seed-cicd` | Terraform state, Cloud Build, Artifact Registry |
| common | `prj-logging` | Organization log sinks |
| common | `prj-billing-export` | BigQuery billing export |

## Network

- Private worker subnet (for example `10.10.0.0/22`) and a PSC endpoint subnet (for example `10.10.8.0/27`).
- One PSC endpoint per Kafka zone. Register the project ID that owns the endpoints in Confluent first.
- Cloud DNS private zone with the records Confluent specifies.
- Cluster, endpoints and workers in the same region.
- Workers without public IPs, with Private Google Access.
- Allow worker egress to PSC endpoints on TCP 443 and 9092, and worker-to-worker TCP 12345-12346.
- Confirm how Schema Registry is reached. If it is only public, allow HTTPS egress through Cloud NAT.

## Pipeline

1. Read from Kafka with a dedicated consumer group.
2. Decode Avro using Schema Registry.
3. Validate, cleanse, mask personal data and enrich.
4. Deduplicate on a business event ID where needed.
5. Write to BigQuery with the Storage Write API.
6. Send failed records to a dead-letter table with error, topic, partition and offset.

Use Google's Kafka to BigQuery Flex Template for simple mapping, or a custom Apache Beam Flex Template for joins, windowing and complex rules. Enable Streaming Engine and autoscaling. Default to exactly-once mode.

## BigQuery

| Dataset | Purpose | Design |
| --- | --- | --- |
| `raw` | Replay and audit | Partition by ingestion date, set expiry |
| `curated` | Typed business tables | Partition by event date, cluster on filter keys |
| `errors` | Dead-letter records | Alert on growth |
| `mart` | Reporting | Authorized or materialized views |

## IAM

Grant roles to groups and service accounts, at the lowest level that works.

| Principal | Level | Roles (`roles/` prefix omitted) |
| --- | --- | --- |
| Org admin group | Organization | `resourcemanager.organizationAdmin`, `orgpolicy.policyAdmin` |
| Network admin group | Network folder or organization | `compute.networkAdmin`, `compute.securityAdmin`, `compute.xpnAdmin`, `dns.admin` |
| Security admin group | Security projects | `secretmanager.admin`, `cloudkms.admin` |
| Ops group | Logging and monitored projects | `logging.viewer`, `monitoring.viewer` |
| Deployer service account | Target projects | `dataflow.developer`, `iam.serviceAccountUser` on the worker account, plus what Terraform manages |
| Dataflow worker service account | Ingest project | `dataflow.worker` |
| Dataflow worker service account | Secrets, datasets, bucket, subnet | `secretmanager.secretAccessor`, `bigquery.dataEditor`, `storage.objectAdmin`, `compute.networkUser` |
| Dataflow service agent | Worker subnet | `compute.networkUser` |
| Analyst group | `mart` dataset and data project | `bigquery.dataViewer`, `bigquery.jobUser` |

## Security

| Area | Controls |
| --- | --- |
| Identity and governance | IAM, Organization Policy (no external IPs or service account keys, restricted locations) |
| Network | VPC Service Controls (start in dry run), PSC, firewall rules, Private Google Access, Cloud NAT |
| Data | Secret Manager, Cloud KMS (CMEK), BigQuery policy tags, masking in Dataflow |
| Monitoring | Cloud Logging, Cloud Monitoring |
| Confluent | TLS, SASL API keys, ACLs on topics and consumer group |

Recommended additions: Security Command Center, Sensitive Data Protection, and Data Access audit logs for Secret Manager and Cloud KMS.

## Billing

- Link every project to the Cloud Billing account through Terraform.
- Set budgets with alerts (for example 50%, 90%, 100%). Budgets do not cap spending.
- Export billing data to BigQuery in `prj-billing-export`.
- Label resources (env, application, cost centre) and cap Dataflow maximum workers.
- Billing roles: `billing.admin` (small finance group), `billing.user` (deployer), `billing.viewer` (finance).
- Track Confluent charges separately unless bought through Google Cloud Marketplace.

## Operations

- Deploy with Terraform (Cloud Foundation Toolkit or Fabric FAST).
- Alert on consumer lag, system lag, data freshness, dead-letter rows, worker errors and PSC status.
- Release with Dataflow update or drain, and test schema compatibility in CI.
- Recover by replaying from Kafka retention or the `raw` dataset.

## Build order

1. Organization, folders, projects, IAM, policies and billing.
2. Shared VPC, subnets, firewall and logging.
3. Confluent network, PSC and DNS; test connectivity from a VM.
4. Secrets, service accounts, datasets and buckets.
5. Pipeline in dev, then UAT with load tests, then prod.

## Open decisions

- Peak events per second and average event size.
- Data residency, retention and personal data rules.
- Recovery time and recovery point targets, and whether a second region is needed.

## Regenerating the diagrams

Requires Graphviz and `pip install diagrams`.

```bash
cd diagrams
python architecture.py
python environments.py
```

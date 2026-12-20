# Kubernetes GitOps & Deployment Platform

A completed delivery platform that turns application commits into tested container images, reviewed deployment changes and automatically reconciled Kubernetes workloads. This is the portfolio entry point; component READMEs cover application usage, deployment configuration and bootstrap. Submodules pin the documentation snapshots listed below.

**Demonstrated:** immutable image promotion, separate dev/prod environments, trusted PR policy, Git-based rollback, restricted workloads and integrated metrics/logs. Historical acceptance covered six healthy Argo CD Applications and four workload/environment deployments.

**Problem solved:** replace manual deployment steps with tested images, reviewable configuration, a release record in Git and repeatable rollback.

**Deployment status:** last verified **retired on 2026-12-13** after temporary HomeLab acceptance. Screenshots and results below are historical evidence. Shared infrastructure remains available; a subsequent end-to-end redeployment has not been verified.

[![Historical DeployLab production runtime showing prod environment, release SHA, passing liveness and readiness probes and an HTTP 200 response](docs/images/portfolio/deploylab-prod.png)](docs/images/portfolio/deploylab-prod.png)

*Historical acceptance capture before retirement on 2026-12-13: DeployLab production served an HTTP 200 response with healthy/ready probes. This single capture does not establish continuous availability or both replicas.* [View full-resolution original](docs/images/portfolio/deploylab-prod.png).

## Architecture

```mermaid
flowchart LR
    Source[Application commit] --> CI[GitHub Actions]
    CI --> Gates[Tests / smoke test / Trivy / SBOM]
    Gates --> GHCR[GHCR immutable image digest]
    GHCR --> PR[Config PR and trusted policy]
    PR --> Main[Reviewed config main]
    Main --> Argo[Argo CD]
    Bootstrap[Ansible on supplied k3s] --> Argo
    Argo --> Helm[Helm desired state]
    Helm --> Dev[Dev: GitOps + DeployLab]
    Helm --> Prod[Prod: GitOps + DeployLab]
    Dev --> Alloy[Native Alloy]
    Prod --> Alloy
    Argo --> Alloy
    Alloy --> Metrics[Prometheus / Grafana]
    Alloy --> Logs[Loki / Grafana]
```

CI has no Kubernetes credentials. Argo CD pulls reviewed desired state; Ansible bootstraps Argo CD against an existing cluster. The reference service uses Node.js/Fastify, structured Pino logs and Prometheus metrics. DeployLab exercises the same Helm delivery platform as a separate workload.

## Repositories and release snapshot

| Submodule | Responsibility | Published main snapshot |
|---|---|---|
| [gitops-platform-app](gitops-platform-app/README.md) | Reference service, container and release CI | [`593439a`](https://github.com/SwapnajXD/gitops-platform-app/commit/593439a1c668843f38a0aaec06eb087bd7c66dd3) |
| [gitops-platform-config](gitops-platform-config/README.md) | Helm, Argo CD, environments, promotion policy and observability | [`b3e0396`](https://github.com/SwapnajXD/gitops-platform-config/commit/b3e03963ddd827ef1ac527071495c8fb5bfd1cb1) |
| [gitops-platform-infra](gitops-platform-infra/README.md) | Ansible existing-cluster bootstrap | [`513e1e3`](https://github.com/SwapnajXD/gitops-platform-infra/commit/513e1e3c48f58a1a998731a85d288f75646a22bc) |

Submodules use the existing GitHub SSH URLs and fixed commits, without tracking a moving branch. The documentation snapshot commits differ from the application/image revisions exercised during acceptance; exact runtime sources and digests are in the [acceptance record](gitops-platform-config/docs/acceptance.md).

## CI/CD and GitOps promotion

1. Application PRs run lint, coverage and promotion-helper checks. CI builds one image, smoke-tests it, scans it with Trivy and generates an SPDX SBOM. The scan gate rejects fixable HIGH/CRITICAL findings.
2. A successful main push publishes the validated image to GHCR without rebuilding. Full-SHA tags provide traceability; the digest identifies the deployable artifact.
3. CI checks source freshness and opens separate dev/prod configuration PRs. It cannot approve or merge them. Production promotes the same tested digest after development review.
4. A trusted validator from the config PR's base commit checks proposed Git data, approved source/image mappings and registry digests, then reports `gitops/promotion-policy` for the exact PR head.
5. Reviewed config merges drive Argo CD reconciliation with pruning and self-heal while the project Applications are registered.

[Policy and trust boundaries](gitops-platform-config/docs/promotion-policy.md) document solo-maintainer governance and best-effort cross-repository freshness. GitHub status attribution and SBOMs do not establish complete signed provenance.

[![Successful historical GitHub Actions release B run with test, image, publish and promote jobs and 13 passing tests](docs/images/portfolio/github-actions-pipeline.png)](docs/images/portfolio/github-actions-pipeline.png)

*Historical release B run #23 completed the four delivery jobs successfully. The displayed CI duration is not commit-to-ready deployment time.* [View full-resolution original](docs/images/portfolio/github-actions-pipeline.png).

<details>
<summary>Supporting evidence: trusted promotion policy</summary>

[![Historical merged config PR 27 with four passing checks including gitops/promotion-policy and no independent reviews](docs/images/portfolio/trusted-promotion-policy.png)](docs/images/portfolio/trusted-promotion-policy.png)

*Config PR #27 records a successful trusted promotion-policy check and merge. The sidebar shows no reviews, consistent with the documented solo-maintainer governance limitation; this was a NodePort configuration PR, not the rollback demonstration.* [View full-resolution original](docs/images/portfolio/trusted-promotion-policy.png).

</details>

## Rollback and acceptance evidence

The accepted development sequence was **A → B → rollback A → restore B**, using reviewed configuration PRs and immutable image references. Production remained on A. Rollback policy accepts an exact historical tag/digest pair from the same environment's first-parent history; restoration uses normal promotion. [PR history and exact release digests](gitops-platform-config/docs/acceptance.md#rollback-evidence) support the demonstration; [operations](gitops-platform-config/docs/operations.md) explains durable Git-based recovery.

| Historical result | Recorded evidence |
|---|---|
| Six Argo Applications Synced/Healthy | Root, observer RBAC and four workload/environment Applications |
| GitOps dev/prod and DeployLab dev/prod | 1/2 replicas per app; NodePorts 30080–30083; browser access verified |
| Trusted promotion | Config PR #27 merged with four passing checks |
| Observability | 14/14 targets up; 12 healthy inactive rules; fresh structured logs from both DeployLab production replicas |
| Controlled retirement | Project workloads and integrations removed; shared infrastructure retained |

These are recorded operator acceptance results, not new measurements. A screenshot does not establish continuous availability. The [complete acceptance record](gitops-platform-config/docs/acceptance.md) preserves evidence attribution and limitations.

<details>
<summary>Supporting evidence: historical development and production environments</summary>

[![Historical GitOps reference service showing dev environment, version and release B source SHA](docs/images/portfolio/gitops-dev.png)](docs/images/portfolio/gitops-dev.png)

*The reference service displayed the dev environment and release B source SHA during acceptance.* [View full-resolution original](docs/images/portfolio/gitops-dev.png).

[![Historical reference service page showing version 0.1.0 and release A source SHA](docs/images/portfolio/gitops-prod.png)](docs/images/portfolio/gitops-prod.png)

*Operator-supplied production capture showing release A. The page itself does not display an environment label; production attribution comes from the acceptance record.* [View full-resolution original](docs/images/portfolio/gitops-prod.png).

[![Historical DeployLab development runtime with dev environment, release SHA, healthy and ready probes and experiments disabled](docs/images/portfolio/deploylab-dev.png)](docs/images/portfolio/deploylab-dev.png)

*DeployLab development displayed healthy/ready probes and disabled experiments. The request panel is awaiting a request; this capture does not demonstrate a successful routed response.* [View full-resolution original](docs/images/portfolio/deploylab-dev.png).

</details>

## Security and observability

Workloads run non-root with UID/GID 10001, a read-only root filesystem, dropped capabilities, no privilege escalation and RuntimeDefault seccomp. Application ServiceAccounts disable token automount and have no application RBAC grants. Probes, requests/limits, quotas, LimitRanges and production PDBs control workload behavior. Scoped AppProjects constrain sources, destinations and resource types. CI promotion credentials are separate from Argo's read-only repository credential; Alloy has read-only discovery/log access without Secrets access.

Alloy collects application/Argo Service metrics, DeployLab per-pod metrics and structured Kubernetes logs. Prometheus evaluates rules; Grafana shows availability, request rate, 5xx percentage, P95 latency, process memory and Argo sync/health. Loki supports JSON log exploration. [Collector, dashboards and rules](gitops-platform-config/observability/README.md) document the integration.

<details>
<summary>Supporting evidence: historical observability</summary>

[![Historical Grafana dashboard crop with GitOps dev and prod scrape availability, Argo CD sync data and DeployLab development telemetry](docs/images/portfolio/grafana-gitops-overview.png)](docs/images/portfolio/grafana-gitops-overview.png)

*Historical GitOps dev/prod and DeployLab development telemetry. Several panels are idle or empty, and the crop omits the dashboard title and selected time range. This is not a DeployLab production dashboard or evidence of current availability.* [View full-resolution original](docs/images/portfolio/grafana-gitops-overview.png).

</details>

The [reviewed screenshot gallery](gitops-platform-config/docs/screenshots/README.md) documents all seven captures and their evidence boundaries. README images are unchanged copies owned by this showcase in `docs/images/portfolio/`, so displaying them does not require submodule initialization. The config repository retains the originals; linked component documentation still requires access to its pinned snapshot.

## Deployment lifecycle

The project used an existing cluster and shared monitoring services for temporary acceptance. The infrastructure repository bootstraps Argo CD; it does not provision VMs, install k3s or implement Terraform/EKS.

Retirement removed the project Applications, workloads, access integrations, 11 source-controlled alert rules and project collection. Shared infrastructure, empty namespaces and the interview dashboard were retained. Eight shared targets remained; the final acceptance totals of 14 targets and 12 live rules describe the earlier deployed state. The 11 source rules and 12 live rules have different scopes; the retained evidence does not identify the additional live rule.

## Clone and redeploy

Clone the showcase with `git clone --recurse-submodules <showcase-git-url>`, using its repository URL. For an existing clone:

```sh
git submodule update --init --recursive
git submodule status
```

GitHub SSH access is required; private repositories require authorization. Submodule initialization restores the fixed snapshot, not the latest main branches. These pins include the merged documentation. Pins do not sanitize repository history: cloning a child may also retrieve historical infrastructure metadata and author email. Resolve publication decisions before making the showcase or its children public.

For a future interview deployment, follow the [setup guide](gitops-platform-config/docs/setup.md), [infrastructure prerequisites](gitops-platform-infra/README.md) and [verified teardown/redeployment runbook](gitops-platform-config/docs/teardown-redeployment.md):

1. Supply or reuse a healthy cluster, registry access, DNS/private networking and monitoring. Review capacity, ownership, accepted image availability and target-specific settings.
2. Reuse retained Argo CD where suitable. Restore its private read-only repository credential, three scoped AppProjects and NodePort protection before exposing workloads.
3. Prepare fresh observer access/renewal and required host integration. Register root last among bootstrap manifests; wait for RBAC before activating credential consumers.
4. Restore restricted remote-write reception without resetting the Prometheus volume. Merge the project Alloy fragment into native Docker logging, restore eleven source-controlled rules and verify/reuse the retained dashboard.
5. Verify all six Applications, running digests, replicas, probes, access controls and fresh metrics/logs using the [operations checklist](gitops-platform-config/docs/operations.md). Record new timestamped evidence.

A subsequent end-to-end redeployment remains untested. Record fresh results when deploying again.

## Scope and limitations

Accepted topology was single-node with non-HA Argo CD. NetworkPolicy is disabled; kube-state-metrics is deferred. Full restore/off-host backup integrity, cold-boot behavior, post-deployment LAN rejection, alert delivery, clean-room reproduction and end-to-end redeployment remain unverified. No measured zero-downtime, sustained-load or penetration-test claim is made. Production rollouts should be sequential because shared quotas constrain overlapping surges. Provenance, governance, logging and historical metadata limitations remain in the [acceptance record](gitops-platform-config/docs/acceptance.md#accepted-limitations).

The showcase and all three component repositories are public on GitHub and use `main` as their default branch. Hosted README rendering, live branch protection and credential permissions, and anonymous recursive cloning remain unverified. Local all-refs Gitleaks scans passed with zero findings across the four repositories. Final publication refs must be rescanned after changes or history remediation. Historical metadata decisions, live GitHub protection/credential checks and a clean recursive remote clone remain publication/shareability gates. [Preparation notes](docs/PREPARATION.md) preserve the original local setup record.

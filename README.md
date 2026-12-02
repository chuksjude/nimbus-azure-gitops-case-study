# Nimbus on Azure: container delivery and GitOps rollback

**Portfolio lab.** I built an Azure Kubernetes delivery workflow for a small containerised web application and ran a controlled failure drill. The drill recorded a failed image pull, drift from the configuration in Git and a successful human-controlled recovery.

## Problem

A successful container build says little about whether a release will start in Kubernetes or how an operator will recover it. I wanted a delivery path that separated image publishing from release decisions and made it possible to inspect the workload before, during and after a failure.

## Architecture

Terraform defines the Azure resources, GitHub Actions validates and publishes the container image, and Argo CD tracks the Kubernetes configuration in Git. Prometheus tracks workload health, with Grafana for visualisation and Alertmanager configured for alert routing.

```mermaid
flowchart LR
    TF[Terraform] --> REG[Azure Container Registry]
    TF --> AKS[AKS workload]
    CI[GitHub Actions] -->|Publish image| REG
    REG -->|Pull image| AKS
    GIT[Desired state in Git] --> ARGO[Argo CD]
    ARGO -->|Compare and sync| AKS
    AKS -->|Workload metrics| PROM[Prometheus]
    PROM --> GRAF[Grafana]
    PROM --> ALERT[Alertmanager]
```

## Implementation

- I defined Azure resources in Terraform, packaged the static site with Nginx and configured Kubernetes readiness and liveness probes and resource requests and limits.
- I split the GitHub Actions image build and publish workflow from release management. Pull requests validate the application and container build. The default branch workflow publishes the image to Azure Container Registry. The release image is selected in the GitOps deployment manifest, which Argo CD compares with the live AKS workload.
- I configured application health monitoring and ran a server-side dry run of a proposed Git rollback to a known-good image. I then ran a separate single-replica AKS failure drill and collected workload, GitOps and monitoring records.

## Failure and recovery

1. **Baseline.** Kubernetes reported one available replica out of one. Argo CD showed the application as `Synced` and `Healthy`.
2. **Controlled failure.** I introduced an image-pull failure in the lab workload. Kubernetes reported `ErrImagePull` and `ImagePullBackOff`. The deployment fell to zero available replicas, and Argo CD reported `OutOfSync` and `Progressing`. Registry events included an HTTP 401 response, which leaves the exact registry-side failure mechanism open.
3. **Recovery.** I restored the known-good image and deployment configuration under human control. Kubernetes again reported one available replica, the pod was running, and Argo CD returned to `Synced` and `Healthy`.

## Validation

| Check | Result |
| --- | --- |
| Image delivery | GitHub Actions records show a successful pull-request validation run and a successful image build and push on the default branch. |
| Git rollback rehearsal | The rollback change passed a server-side Kubernetes dry run. The pull request also records a check for the previous image in the registry. |
| Live lab drill | Available replicas moved from `1/1` to `0/1` and back to `1/1`. The recovered image matched the baseline. Argo CD returned to `Synced` and `Healthy`. |
| Observability | The experiment write-up reports a replica mismatch alert and a Grafana availability drop. The retained Prometheus records show the rules inactive after recovery. Firing time and Alertmanager delivery still need a timestamped capture. |
| Timing | The recorded failure and recovery markers were 10 minutes 40 seconds apart. Exact alert detection and recovery completion times remain unmeasured. |

[Reviewed, redacted evidence summary](evidence.md)

## Trade-offs and planned work

One replica made the change in availability easy to observe and left the lab workload unavailable during the drill. Human control kept the recovery decision explicit and left elapsed time dependent on the operator. Kubernetes readiness, image identity and Argo CD health provided a clear recovery signal. A separate HTTP smoke check would give stronger evidence of what a user could reach.

Next I plan to repeat the drill with timestamped alert and recovery captures, an explicit HTTP smoke check and a multi-replica rollout. For the governed agent runtime, the next step is a read-only incident receiver that validates and deduplicates Alertmanager events and tracks incident state. Infrastructure changes remain subject to human approval.

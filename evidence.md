# Nimbus lab evidence

These extracts record the outcomes relevant to the case study. They use generic names and relative times in place of environment details.

| Source record | Reviewed extract |
| --- | --- |
| GitHub Actions pull-request run | Application and Dockerfile validation completed successfully. Image publishing was skipped for the pull request. |
| GitHub Actions default branch run | Validation, registry sign-in and the container image build and push completed successfully. The workflow ends at image publication. |
| GitOps rollback pull request | The deployment image was changed back to the previous tag. The change passed `git diff --check` and a Kubernetes server-side dry run. The pull request recorded the earlier live image at the time of the rehearsal and listed post-merge checks. |
| AKS drill baseline | Deployment `1/1` available. Argo CD `Synced` and `Healthy`. |
| AKS drill failure | Deployment `0/1` available. Kubernetes recorded `ErrImagePull` and `ImagePullBackOff`. Argo CD `OutOfSync` and `Progressing`. A registry 401 response was recorded. |
| AKS drill recovery | Deployment `1/1` available, with one pod `Running`. The recovered image matched the baseline image. Argo CD `Synced` and `Healthy`. |
| Monitoring records | The experiment write-up reports a firing replica mismatch alert and a Grafana availability drop. The retained Alertmanager payload is an empty list. The post-recovery Prometheus records show inactive rules. |
| Experiment markers | Failure at `T+00:00`, recovery marker at `T+10:40` and final verification at `T+21:50`. The markers track this drill and leave exact detection and service recovery times open. |

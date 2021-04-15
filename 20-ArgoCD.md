# Summary
Resources and notes gathered while installing ArgoCD

> NOTE: Arm64 is not yet supported by ArgoCD 2.x

# Resources

* https://documentation.portainer.io/v2.0/deploy/ceinstallk8s/* 

# Procedure
* Create copy of `https://github.com/argoproj/argo-cd/blob/master/manifests/install.yaml`
* Modify:
  * Use `arm64` container
  * Add `LoadBalancer` to `argocd-server` service
* Follow [Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/) to apply manifest

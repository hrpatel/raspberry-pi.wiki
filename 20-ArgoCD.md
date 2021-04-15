# Summary
Resources and notes gathered while installing ArgoCD

> NOTE: Arm64 is not yet supported by ArgoCD 2.x

# Resources
* https://argo-cd.readthedocs.io/en/stable/getting_started/
* https://github.com/argoproj/argo-cd/issues/4211, https://github.com/argoproj/argo-cd/issues/5911 (open ARM issues)
* https://blog.dasrecht.net/2021/03/20/arm64-k3s-the-pitfalls/ (alternate container image)

# Procedure
* Create copy of `https://github.com/argoproj/argo-cd/blob/master/manifests/install.yaml`
* Modify:
  * Use `arm64` container
  * Add `LoadBalancer` to `argocd-server` service
  * Change service port to non-default http/https
  * Fix redis container by running as user `999` (`Error: container has runAsNonRoot and image will run as root`)
* Follow [Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/) to apply manifest
    ```
    kubectl apply -n argocd -f install.yaml
    ```



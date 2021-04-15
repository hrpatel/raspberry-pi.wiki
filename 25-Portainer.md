# Summary
Resources and notes gathered while installing Portainer

# Resources

* https://github.com/argoproj/argo-cd/issues/4211

# Procedure
* Deploy using YAML manifest with support for a `LoadBalancer`
    ```
    kubectl apply -n portainer -f https://raw.githubusercontent.com/portainer/k8s/master/deploy/manifests/portainer/portainer-lb.yaml
    ```
* Enable `local-path` storage
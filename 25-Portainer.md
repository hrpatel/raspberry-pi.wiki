# Summary
Resources and notes gathered while installing Portainer

# Resources
* https://documentation.portainer.io/v2.0/deploy/ceinstallk8s/

# Procedure
* Deploy using YAML manifest with support for a `LoadBalancer`
    ```
    kubectl apply -n portainer -f https://raw.githubusercontent.com/portainer/k8s/master/deploy/manifests/portainer/portainer-lb.yaml
    ```
* Enable `local-path` storage
# Summary
Notes and resources for installing Helm charts

# Resources
* k8s@home
  * https://github.com/k8s-at-home
  * https://github.com/k8s-at-home/charts/tree/master/charts/stable
* Flood
  * https://github.com/jesec/flood/discussions/120
* Sonarr
  * https://smarthomepursuits.com/configure-jackett-with-sonarr/
* Jackett
  * https://smarthomepursuits.com/configure-jackett-with-sonarr/
* Rtorrent/Flood
* Pihole
  * https://subtlepseudonym.medium.com/pi-hole-on-kubernetes-87fc8cdeeb2e
  * https://github.com/MoJo2600/pihole-kubernetes
  * https://discourse.pi-hole.net/t/enabling-https-for-your-pi-hole-web-interface/5771

# Procedure

## Pihole
* Clone `pihole-kubernetes`
* Customize
* Add repo to ArgoCD
* Create ArgoCD App
* Sync
* Customize (`values-sol.yaml`) to customize ports/etc. 

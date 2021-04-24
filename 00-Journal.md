# Summary
Notes, resources and thoughts collected while setting up `sol`

# Log
## 20210423
* Setup argo-cd fork
* Setup branch for pi-hole overlay
* Deploy Jackett
* Deploy Sonarr

## 20210422
* Update pihole deployment to expose DNS and web admin ports

## 20210415
* Clone `pihole-kubernetes` and customize
* Deploy to ArgoCD

## 20210414
* Uninstall portainer
* Deploy ArgoCD
* Take over management of ArgoCD with ArgoCD

## 20210413
* Deploy ArgoCD
  * Arm64 support is broken (See: https://blog.dasrecht.net/2021/03/20/arm64-k3s-the-pitfalls/)
* Deploy Portainer
  * Enable kubernetes support

## 20210405
* Install `k9s`
* Manually edit `coredns` deployment to `1.7.1` tag
  * _success-kid_

## Previously
* Image SD card and SSD
* [Rename](https://github.com/hrpatel/raspberry-pi/wiki/00-Ubuntu-20.04-LTS-Installation) `writable` partition on SD card.
* Boot
  * Upgrade system
  * Set hostname
* Install k3s
  * Error: container support disabled
* [Enable](https://github.com/hrpatel/raspberry-pi/wiki/00-Ubuntu-20.04-LTS-Installation) container support
  * Error: kernel modules missing
* [Rename](https://github.com/hrpatel/raspberry-pi/wiki/00-Ubuntu-20.04-LTS-Installation) `system-boot` partition on SSD.
  * `coredns:1.8.0` broken due to Docker hub [outage](https://github.com/k3s-io/k3s/issues/3145)


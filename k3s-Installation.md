Resources
* https://medium.com/@amadmalik/installing-kubernetes-on-raspberry-pi-k3s-and-docker-on-ubuntu-20-04-ef51e5e56

Procedure
* Enable container support in Ubuntu, add the following to `/boot/firmware/cmdline.txt`
    ```bash
    cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1
    ```
Welcome to the calico-dcos wiki!

Below are instruction to build a Calico package for DC/OS Universe

## Build

Prerequisite: Ubuntu 14.04.  Install Docker - https://docs.docker.com/engine/installation/linux/ubuntulinux/

    git clone https://github.com/projectcalico/calico-dcos.git
    cd calico-dcos
    make
    docker tag calico/calico-dcos <my-docker-acct>/calico-dcos:<version>
    docker push <my-docker-acct>/calico-dcos:<version>

## DockerHub

The Calico Universe package retrieves the Calico container.

GitHub: https://github.com/projectcalico/calico-containers

DockerHub: https://hub.docker.com/r/calico/node/
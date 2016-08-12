Welcome to the calico-dcos wiki!

Below are instruction to build a Calico package for DC/OS Universe

# Build

    git clone https://github.com/projectcalico/calico-dcos.git
    cd calico-dcos
    make
    docker tag calico/calico-dcos <my-docker-acct>/calico-dcos:<version>
    docker push <my-docker-acct>/calico-dcos:<version>
# Introduction
In this document, we'll describe the setup of [Kubernetes](https://kubernetes.io/) on [Hetzner Cloud](https://www.hetzner.de/cloud). The final cluster will have:
* 2 basic Kubernetes clusters up and running 
* [OpenEBS](https://www.openebs.io/) as dynamic storage provider
* [Helm](https://helm.sh/) installed (with RBAC)
* [nginx-ingress-controller](https://github.com/kubernetes/ingress-nginx)
* [CrunchyData](https://www.crunchydata.com/) Postgres /w replicas on OpenEBS
* [Rancher 2.x](https://rancher.com/) Hetzner cluster management
* Loadbalancing and Cert-Manager / Let's Encrypt functionality

## Install and Configure Hetzner Cloud

In a shell from a remote Linux terminal run:
```
$ wget https://github.com/xetys/hetzner-kube/releases/download/0.3.1/hetzner-kube-linux-amd64
$ chmod a+x ./hetzner-kube-linux-amd64
$ sudo mv ./hetzner-kube-linux-amd64 /usr/local/bin/hetzner-kube
```

In [Hetzner Cloud Console](https://console.hetzner.cloud/) create a new project “cooby-kube” and add an API token “cooby-kube”. Copy the token and run:
```
$ hetzner-kube context add cooby-kube
Token: <PASTE TOKEN HERE>
```
And finally, add your SSH key (assuming you already have one in ```~/.ssh/id_rsa.pub```) using:
```
$ hetzner-kube ssh-key add --name cooby-kube
```
And we are ready to go!

## Deploy Cooby Cluster

We'll create a special file called ```cloud-config``` that gets executed while creating the cluster. This file removes iscsi-initiator from the nodes as they are created. We will ```apt-get install open-iscsi``` again on each node later on. This eliminates the iscsi-initiator conflict between Ubuntu, Kubernetes and OpenESB.
```
#cloud-config
runcmd:
 - [ service, iscsid, stop ]
 - [ apt, remove,-y, open-iscsi ]
```  

Deploying a cluster is as easy as:
```
$ hetzner-kube cluster create --name cooby-kube --ssh-key cooby-kube --worker-server-type cx21 --nodes 3 --cloud-init cloud-config
```

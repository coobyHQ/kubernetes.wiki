# Introduction
In this document, we'll describe the setup of [Kubernetes](https://kubernetes.io/) on [Hetzner Cloud](https://www.hetzner.de/cloud). The final cluster will have:
* a basic Kubernetes cluster up and running on 3 nodes
* [OpenEBS](https://www.openebs.io/) as dynamic storage provider
* [Helm](https://helm.sh/) installed (with RBAC)
* [nginx-ingress-controller](https://github.com/kubernetes/ingress-nginx)
* [CrunchyData](https://www.crunchydata.com/) Postgres /w replicas on OpenEBS

** Install and Configure Hetzner Cloud

In a shell run:
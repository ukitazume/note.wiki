## Architecture 

https://github.com/GoogleCloudPlatform/kubernetes/blob/master/docs/design/architecture.md
https://www.digitalocean.com/community/tutorials/an-introduction-to-kubernetes
There are nodes and the control plane

### Nodes

- kubelet
- kube-proxy

### Control Plane

- etcd
- API
- Scheduler
- Controller Manager Server: replication task


## Units

- Pods: involves some containers and shares volumes and IP space 
- Services: is an interface from external services. It is Load balancer and ambassador for other containers
- Replication Controller: makes an actually state to a desired state

## Contents

A Technical Overview of Kubernetes https://www.youtube.com/watch?v=WwBdNXt6wO4


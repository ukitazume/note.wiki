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
- Labels: 


## using it with vagrant

Up the servers

```
$export KUBERNETES_PROVIDER=vagrant
$curl -sS https://get.k8s.io | bash
```

check the servers 
master is `Control Plane` and minion is ??.

```
$vagrant status
☹  vagrant status
Current machine states:

master                    running (virtualbox)
minion-1                  running (virtualbox)
```

check the process on the master.
There is etcd, kube-scheduler, kube-controller-manager, kube-apiserver as docker containers.

```
$vagrant ssh master
[vagrant@kubernetes-master ~]$ sudo docker ps
CONTAINER ID        IMAGE                                                                               COMMAND                CREATED             STATUS              PORTS               NAMES
3fcc347cf6b4        gcr.io/google_containers/kube-apiserver:484b7c9ae6de786a5ac59c8d70e0628d            "/bin/sh -c '/usr/lo   25 minutes ago      Up 25 minutes                           k8s_kube-apiserver.8396f4b1_kube-apiserver-kubernetes-master_default_f4cbbb3090e85d89601372180b70f3ed_320019f8                     
7456264f5ccd        gcr.io/google_containers/etcd:2.0.12                                                "/bin/sh -c '/usr/lo   25 minutes ago      Up 25 minutes                           k8s_etcd-container.fa2ab1d9_etcd-server-kubernetes-master_default_7b64ecafde589b94a342982699601a19_87cf0c4a                        
9dacb108662c        gcr.io/google_containers/kube-scheduler:b49cfdead362f2c3a7cdfc1eb1141847            "/bin/sh -c '/usr/lo   25 minutes ago      Up 25 minutes                           k8s_kube-scheduler.b912c18b_kube-scheduler-kubernetes-master_default_6ba70c8d55387313adcffad21320c859_bd1ab223                     
9a4b47509ee5        gcr.io/google_containers/kube-controller-manager:c91c5440ee3e45f0095caa68851ee025   "/bin/sh -c '/usr/lo   25 minutes ago      Up 25 minutes                           k8s_kube-controller-manager.3006095e_kube-controller-manager-kubernetes-master_default_0f3dffed07660af1a18eca85cf83868c_dcc3b700   
23e1a4c84ae6        gcr.io/google_containers/pause:0.8.0                                                "/pause"               25 minutes ago      Up 25 minutes                           k8s_POD.e4cc795_kube-scheduler-kubernetes-master_default_6ba70c8d55387313adcffad21320c859_5b56a48f                                 
1387a3401454        gcr.io/google_containers/pause:0.8.0                                                "/pause"               25 minutes ago      Up 25 minutes                           k8s_POD.e4cc795_kube-controller-manager-kubernetes-master_default_0f3dffed07660af1a18eca85cf83868c_a6ef265e                        
2ddd5b5fedc2        gcr.io/google_containers/pause:0.8.0                                                "/pause"               25 minutes ago      Up 25 minutes                           k8s_POD.e4cc795_etcd-server-kubernetes-master_default_7b64ecafde589b94a342982699601a19_cc1a494f                                    
298ecd387127        gcr.io/google_containers/pause:0.8
```

Kubelet isn't a docker container, it's a process under systemdq
```
 systemctl status kubelet                                                                                                                                                                                                                                    
● kubelet.service - Kubernetes Kubelet Server
   Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled)
   Active: active (running) since Tue 2015-08-11 01:19:07 UTC; 33min ago
     Docs: https://github.com/GoogleCloudPlatform/kubernetes
 Main PID: 3969 (kubelet)
   CGroup: /system.slice/kubelet.service
           ├─3969 /usr/local/bin/kubelet --enable-debugging-handlers=false --cloud_provider=vagrant --config=/etc/kubernetes/manifests --allow_privileged=False --v=2 --cluster_dns=10.247.0.10 --cluster_domain=cluster.local
           └─3995 journalctl -f
```

```
☺  vagrant ssh  minion-1
Last login: Tue Feb 24 20:32:10 2015 from 10.0.2.2
-bash: warning: setlocale: LC_CTYPE: cannot change locale (UTF-8): No such file or directory
[vagrant@kubernetes-minion-1 ~]$ sudo docker ps
CONTAINER ID        IMAGE                                            COMMAND                CREATED             STATUS              PORTS               NAMES
bdb6e59738d6        gcr.io/google_containers/skydns:2015-03-11-001   "/skydns -machines=h   27 minutes ago      Up 27 minutes                           k8s_skydns.f69a2db0_kube-dns-v8-i1zqz_kube-system_0dd030b4-3fc7-11e5-8bd2-0800279dd272_09d92ba6    
c3880b835fe0        gcr.io/google_containers/kube2sky:1.11           "/kube2sky -domain=c   27 minutes ago      Up 27 minutes                           k8s_kube2sky.6ce6a37_kube-dns-v8-i1zqz_kube-system_0dd030b4-3fc7-11e5-8bd2-0800279dd272_718373f0   
675517b5cca5        gcr.io/google_containers/etcd:2.0.9              "/usr/local/bin/etcd   27 minutes ago      Up 27 minutes                           k8s_etcd.1a18beef_kube-dns-v8-i1zqz_kube-system_0dd030b4-3fc7-11e5-8bd2-0800279dd272_7eb6178b      
606450d4eca0        gcr.io/google_containers/exechealthz:1.0         "/exechealthz '-cmd=   27 minutes ago      Up 27 minutes                           k8s_healthz.303da24d_kube-dns-v8-i1zqz_kube-system_0dd030b4-3fc7-11e5-8bd2-0800279dd272_2b692ef8   
6e0773d531e2        gcr.io/google_containers/kube-ui:v1.1            "/kube-ui"             27 minutes ago      Up 27 minutes                           k8s_kube-ui.f7dc838c_kube-ui-v1-uvaqd_kube-system_0dcaf8c9-3fc7-11e5-8bd2-0800279dd272_d8f7d9df    
09f8dced94bd        gcr.io/google_containers/pause:0.8.0             "/pause"               28 minutes ago      Up 28 minutes                           k8s_POD.2688308a_kube-dns-v8-i1zqz_kube-system_0dd030b4-3fc7-11e5-8bd2-0800279dd272_53ab888b       
c8005d321ec2        gcr.io/google_containers/pause:0.8.0             "/pause"               28 minutes ago      Up 28 minutes                           k8s_POD.3b46e8b9_kube-ui-v1-uvaqd_kube-system_0dcaf8c9-3fc7-11e5-8bd2-0800279dd272_f679a23
```

```
[root@kubernetes-minion-1 vagrant]# systemctl status kubelet
● kubelet.service - Kubernetes Kubelet Server
   Loaded: loaded (/usr/lib/systemd/system/kubelet.service; enabled)
   Active: active (running) since Tue 2015-08-11 01:19:52 UTC; 34min ago
     Docs: https://github.com/GoogleCloudPlatform/kubernetes
 Main PID: 453 (kubelet)
   CGroup: /system.slice/kubelet.service
           ├─ 453 /usr/local/bin/kubelet --api_servers=https://10.245.1.2 --enable-debugging-handlers=true --hostname_override=10.245.1.3 --cloud_provider=vagrant --config=/etc/kubernetes/manifests --allow_privileged=False --v=2 --cluster_dns=10.247.0.10 --cluster_domain=cluster.loc...
           └─2753 journalctl -f
```

create nginx pods

```
☺  ./cluster/kubectl.sh run my-nginx --image=nginx --replicas=3 --port=80
CONTROLLER   CONTAINER(S)   IMAGE(S)   SELECTOR       REPLICAS
my-nginx     my-nginx       nginx      run=my-nginx   3

☺  ./cluster/kubectl.sh get pods
NAME             READY     STATUS    RESTARTS   AGE
my-nginx-4ebg7   0/1       Pending   0          11s
my-nginx-ff8ve   0/1       Pending   0          11s
my-nginx-gpm3z   0/1       Pending   0          11s
```

change the scale

```

☺  ./cluster/kubectl.sh scale rc my-nginx --replicas=2
scaled

☺  ./cluster/kubectl.sh get pods                      
NAME             READY     STATUS    RESTARTS   AGE
my-nginx-4ebg7   1/1       Running   0          3m
my-nginx-ff8ve   1/1       Running   0          3m
```

delete it. When you delete replication controller, the pods will be deleted.
You can also use `get rc` instead of `get replicationcontrollers`

```
☺  ./cluster/kubectl.sh delete replicationcontrollers my-nginx
replicationcontrollers/my-nginx

☺  ./cluster/kubectl.sh get replicationcontrollers            
CONTROLLER     CONTAINER(S)   IMAGE(S)   SELECTOR            REPLICAS
redis-master   master         redis      name=redis-master   1

☺  ./cluster/kubectl.sh get pods                              
NAME                 READY     STATUS    RESTARTS   AGE
redis-master-st8c6   1/1       Running   0          3m
```

### GuestBook

https://github.com/GoogleCloudPlatform/kubernetes/blob/master/examples/guestbook/README.md

Add the controller.

```
☺  ./cluster/kubectl.sh  create -f examples/guestbook/redis-master-controller.yaml
☹  ./cluster/kubectl.sh get rc                    
CONTROLLER     CONTAINER(S)   IMAGE(S)   SELECTOR            REPLICAS
redis-master   master         redis      name=redis-master   1

☺  ./cluster/kubectl.sh get pods
NAME                 READY     STATUS    RESTARTS   AGE
redis-master-st8c6   1/1       Running   0          5m
```

inspect the pod

```
☹   ./cluster/kubectl.sh describe pods/redis-master-st8c6
Name:                           redis-master-st8c6
Namespace:                      default
Image(s):                       redis
Node:                           10.245.1.3/10.245.1.3
Labels:                         name=redis-master
Status:                         Running
Reason:
Message:
IP:                             10.246.1.7
Replication Controllers:        redis-master (1/1 replicas created)
Containers:
  master:
    Image:      redis
    Limits:
      cpu:              100m
    State:              Running
      Started:          Tue, 11 Aug 2015 11:23:29 +0900
    Ready:              True
    Restart Count:      0
Conditions:
  Type          Status
  Ready         True 
Events:
  FirstSeen                             LastSeen                        Count   From                    SubobjectPath                           Reason          Message
  Tue, 11 Aug 2015 11:23:01 +0900       Tue, 11 Aug 2015 11:23:01 +0900 1       {scheduler }                                                    scheduled       Successfully assigned redis-master-st8c6 to 10.245.1.3
  Tue, 11 Aug 2015 11:23:01 +0900       Tue, 11 Aug 2015 11:23:01 +0900 1       {kubelet 10.245.1.3}    implicitly required container POD       pulled          Pod container image "gcr.io/google_containers/pause:0.8.0" already present on machine
  Tue, 11 Aug 2015 11:23:02 +0900       Tue, 11 Aug 2015 11:23:02 +0900 1       {kubelet 10.245.1.3}    implicitly required container POD       created         Created with docker id dc23fa20f087
  Tue, 11 Aug 2015 11:23:02 +0900       Tue, 11 Aug 2015 11:23:02 +0900 1       {kubelet 10.245.1.3}    implicitly required container POD       started         Started with docker id dc23fa20f087
  Tue, 11 Aug 2015 11:23:28 +0900       Tue, 11 Aug 2015 11:23:28 +0900 1       {kubelet 10.245.1.3}    spec.containers{master}                 pulled          Successfully pulled image "redis"
  Tue, 11 Aug 2015 11:23:28 +0900       Tue, 11 Aug 2015 11:23:28 +0900 1       {kubelet 10.245.1.3}    spec.containers{master}                 created         Created with docker id a91986b956e3
  Tue, 11 Aug 2015 11:23:29 +0900       Tue, 11 Aug 2015 11:23:29 +0900 1       {kubelet 10.245.1.3}    spec.containers{master}                 started         Started with docker id a91986b956e3

```

you can see the log

```
 ./cluster/kubectl.sh logs redis-master-st8c6 
1:C 11 Aug 02:23:29.133 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server /path/to/redis.conf
                _._                                                  
           _.-``__ ''-._                                             
      _.-``    `.  `_.  ''-._           Redis 3.0.3 (00000000/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._                                   
 (    '      ,       .-`  | `,    )     Running in standalone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
 |    `-._   `._    /     _.-'    |     PID: 1
  `-._    `-._  `-./  _.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |           http://redis.io        
  `-._    `-._`-.__.-'_.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |                                  
  `-._    `-._`-.__.-'_.-'    _.-'                                   
      `-._    `-.__.-'    _.-'                                       
          `-._        _.-'                                           
              `-.__.-'                                               

1:M 11 Aug 02:23:29.135 # Server started, Redis version 3.0.3
1:M 11 Aug 02:23:29.135 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
1:M 11 Aug 02:23:29.136 # WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis. To fix this issue run the command 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' as root, and add it to your /etc/rc.local in order to retain the setting after a reboot. Redis must be restarted after THP is disabled.
1:M 11 Aug 02:23:29.136 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
1:M 11 Aug 02:23:29.136 * The server is now ready to accept connections on port 6379

```

create a service

```
☺  ./cluster/kubectl.sh create -f examples/guestbook/redis-master-service.yaml
services/redis-master

☺  ./cluster/kubectl.sh get services                                          
NAME           LABELS                                    SELECTOR            IP(S)           PORT(S)
kubernetes     component=apiserver,provider=kubernetes   <none>              10.247.0.1      443/TCP
redis-master   name=redis-master                         name=redis-master   10.247.49.223   6379/TCP
```

```
☹  ./cluster/kubectl.sh create -f examples/guestbook/redis-slave-controller.yaml 
replicationcontrollers/redis-slave

☺  ./cluster/kubectl.sh create -f examples/guestbook/redis-slave-service.yaml   
services/redis-slave

☺  ./cluster/kubectl.sh create -f examples/guestbook/frontend-controller.yaml
replicationcontrollers/frontend
☺  ./cluster/kubectl.sh create -f examples/guestbook/frontend-service.yaml                                                                                                                                                                                                                    
services/frontend

☹  ./cluster/kubectl.sh get rc                                            
CONTROLLER     CONTAINER(S)   IMAGE(S)                                    SELECTOR            REPLICAS
frontend       php-redis      kubernetes/example-guestbook-php-redis:v2   name=frontend       3
redis-master   master         redis                                       name=redis-master   1
redis-slave    worker         kubernetes/redis-slave:v2                   name=redis-slave    2

☺  ./cluster/kubectl.sh get pods
NAME                 READY     STATUS    RESTARTS   AGE
frontend-729jv       0/1       Pending   0          1m
frontend-8v0yg       0/1       Pending   0          1m
frontend-xa1fr       0/1       Pending   0          1m
redis-master-st8c6   1/1       Running   0          13m
redis-slave-4xf1h    0/1       Pending   0          1m
redis-slave-wg1va    0/1       Pending   0          1m

☺  ./cluster/kubectl.sh get services
NAME           LABELS                                    SELECTOR            IP(S)            PORT(S)
frontend       name=frontend                             name=frontend       10.247.110.133   80/TCP
kubernetes     component=apiserver,provider=kubernetes   <none>              10.247.0.1       443/TCP
redis-master   name=redis-master                         name=redis-master   10.247.49.223    6379/TCP
redis-slave    name=redis-slave                          name=redis-slave    10.247.145.210   6379/TCP
```

## Contents

A Technical Overview of Kubernetes https://www.youtube.com/watch?v=WwBdNXt6wO4


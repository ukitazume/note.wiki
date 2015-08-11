## Original Content
https://github.com/kelseyhightower/kubestack

## make binaries and upload to GCE storage

https://github.com/kelseyhightower/kubestack-release


## build kubestack image with the binaeris

```
$packer build -var-file=settings.json kubestack.json
```

## plan and apply via terraform

set discovery URL and secret/token.csv and etc...


```
☺  terraform plan
☺  terraform apply
☺  gcloud compute instances list            
NAME               ZONE         MACHINE_TYPE  PREEMPTIBLE INTERNAL_IP    EXTERNAL_IP     STATUS
fun-etcd0          asia-east1-a n1-standard-1             10.240.59.2    107.167.177.63  RUNNING
fun-etcd1          asia-east1-a n1-standard-1             10.240.213.222 107.167.185.26  RUNNING
fun-etcd2          asia-east1-a n1-standard-1             10.240.20.50   104.155.206.147 RUNNING
fun-kube-apiserver asia-east1-a n1-standard-1             10.240.76.6    104.155.232.191 RUNNING
fun-kube0          asia-east1-a n1-standard-1             10.240.229.242 104.155.214.78  RUNNING
fun-kube1          asia-east1-a n1-standard-1             10.240.25.163  104.155.220.198 RUNNING
fun-kube2          asia-east1-a n1-standard-1             10.240.168.235 107.167.185.9   RUNNING
```

## set kubectl

```
☺  kubectl config set-cluster kubestack --insecure-skip-tls-verify=true --server=https://104.155.232.191:6443
☺  kubectl config set-credentials ukitazume --token='04b6d6bfe5bhogehoge'                                                                                                                                                                     
☺  kubectl config set-context kubestack --cluster=kubestack --user=ukitazume
☺  kubectl config use-context kubestack
☹  kubectl config view
clusters:
  kubestack:
    insecure-skip-tls-verify: true
    server: https://104.155.232.191:6443
  vagrant:
    server: https://10.245.1.2
contexts:
  kubestack:
    cluster: kubestack
    user: ukitazume
  vagrant:
    cluster: vagrant
    user: vagrant
current-context: kubestack
preferences: {}
users:
  ukitazume:
    token: xxxxxx
  vagrant: {}
```

check configuration works

```
☺  kubectl version                                                                                                                                                                                                                            
Client Version: version.Info{Major:"1", Minor:"0.0", GitVersion:"v1.0.0", GitCommit:"", GitTreeState:"not a git tree"}
Server Version: version.Info{Major:"1", Minor:"0", GitVersion:"v1.0.3", GitCommit:"61c6ac5f350253a4dc002aee97b7db7ff01ee4ca", GitTreeState:"clean"}
```

check nodes

```
☺  kubectl get nodes
NAME                             LABELS                                                  STATUS
fun-kube0.c.uk-devops.internal   kubernetes.io/hostname=fun-kube0.c.uk-devops.internal   Ready
fun-kube1.c.uk-devops.internal   kubernetes.io/hostname=fun-kube1.c.uk-devops.internal   Ready
fun-kube2.c.uk-devops.internal   kubernetes.io/hostname=fun-kube2.c.uk-devops.internal   Ready
```


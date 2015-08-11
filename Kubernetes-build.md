## build

https://github.com/GoogleCloudPlatform/kubernetes/tree/master/build#building-kubernetes

run boot2docker on OSX

```
$boot2docker delete
$boot2docker init --memory=3072 
$boot2docker up
$(boot2docker shellinit)
```

build the release binaries (it takes long long time)

```
$git clone git@github.com:GoogleCloudPlatform/kubernetes.git
$cd kubernetes
$git checkout v1.0.3
$ ./build/release.sh 
```

You can see the binaries at `_output/release-stage/server/linux-amd64/kubernetes/server/bin/`

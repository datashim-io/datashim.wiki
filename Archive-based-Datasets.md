# Prerequisites

* We will work with the branch [archive](https://github.com/IBM/dataset-lifecycle-framework/tree/archive)
* You have kubectl utility installed and your account has admin rights to install service accounts etc
* For demo purposes you can use minikube

# Installation
```
git clone https://github.com/IBM/dataset-lifecycle-framework.git
cd dataset-lifecycle-framework
git checkout archive
```
After you check out the project and the correct branch, proceed with the installation.
```
make deployment
kubectl apply -n dlf -f examples/minio/
```
The above will install on the components in the `dlf` namespace.

You can check the status of the installation:
```
watch kubectl get pods -n dlf
```
When all the components are ready the output should look like this:
```
NAME                                READY   STATUS      RESTARTS   AGE
csi-attacher-nfsplugin-0            2/2     Running     0          3m1s
csi-attacher-s3-0                   1/1     Running     0          3m1s
csi-hostpath-attacher-0             1/1     Running     0          3m1s
csi-hostpath-provisioner-0          1/1     Running     0          3m1s
csi-hostpathplugin-0                3/3     Running     0          3m1s
csi-nodeplugin-nfsplugin-vs7d9      2/2     Running     0          3m1s
csi-provisioner-s3-0                1/1     Running     0          3m1s
csi-s3-mrndx                        2/2     Running     0          3m1s
dataset-operator-76798546cf-9d6wj   1/1     Running     0          3m1s
generate-keys-n7m5l                 0/1     Completed   0          3m1s
minio-7979c89d5c-khncd              0/1     Running     0          3m
```
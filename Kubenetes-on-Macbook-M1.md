
- Docker is installed and running
- brew install kubectl
- brew install minikube

minikube start 


```

❗  /usr/local/bin/kubectl is version 1.25.4, which may have incompatibilities with Kubernetes 1.30.0.
    ▪ Want kubectl v1.30.0? Try 'minikube kubectl -- get pods -A'
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default


(base) MacBook-Pro:bin hwchan$ minikube kubectl -- get pods -A
    > kubectl.sha256:  64 B / 64 B [-------------------------] 100.00% ? p/s 0s
    > kubectl:  49.01 MiB / 49.01 MiB [------------] 100.00% 11.50 MiB p/s 4.5s
NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
kube-system   coredns-7db6d8ff4d-sql6j           0/1     Running   0          16s
kube-system   etcd-minikube                      1/1     Running   0          31s
kube-system   kube-apiserver-minikube            1/1     Running   0          31s
kube-system   kube-controller-manager-minikube   1/1     Running   0          30s
kube-system   kube-proxy-478vc                   1/1     Running   0          16s
kube-system   kube-scheduler-minikube            1/1     Running   0          30s
kube-system   storage-provisioner                1/1     Running   0          28s
(base) MacBook-Pro:bin hwchan$ 

```
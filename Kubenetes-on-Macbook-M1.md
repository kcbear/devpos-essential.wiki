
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


Service Account Token Secrets Creation Disabled:

Kubernetes 1.22 and later introduced a feature called "BoundServiceAccountTokenVolume" that might prevent the automatic creation of service account token secrets. Instead, tokens are mounted directly into pods. If this feature is enabled, service account tokens won’t be created as secrets.
If your cluster is using this feature, you might need to manually request a service account token.

Manually Create a Service Account Token Secret:

You can manually create a service account token secret and link it to the service account.
Here’s how you can do it:

```
apiVersion: v1
kind: Secret
metadata:
  name: my-service-account-token
  namespace: kube-system
  annotations:
    kubernetes.io/service-account.name: my-service-account
type: kubernetes.io/service-account-token
Apply this manifest:
```

```
kubectl apply -f my-service-account-token.yaml
```


(base) MacBook-Pro:bin hwchan$ kubectl cluster-info
Kubernetes control plane is running at https://127.0.0.1:61814
CoreDNS is running at https://127.0.0.1:61814/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
(base) MacBook-Pro:bin hwchan$ 



https://127.0.0.1:61814
```
"message": "forbidden: User \"system:anonymous\" cannot get path \"/\"",
```

curl -k -H "Authorization: Bearer <YOUR_TOKEN>" https://127.0.0.1:61814

$ kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep default-token | awk '{print $1}')

```
Name:         my-service-account-token
Namespace:    kube-system
Labels:       <none>
Annotations:  kubernetes.io/service-account.name: my-service-account
              kubernetes.io/service-account.uid: 0a826f12-0ee1-48d8-9f75-8c32b9566d88

Type:  kubernetes.io/service-account-token

Data
====
ca.crt:     1111 bytes
namespace:  11 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6Ij<TOKEN>Honn8YVHm3g
```

curl -k -H "Authorization: Bearer <TOKEN>" https://127.0.0.1:61814

{
  "paths": [
    "/.well-known/openid-configuration",
    "/api",
...
}

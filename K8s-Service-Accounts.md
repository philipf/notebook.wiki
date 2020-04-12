Allow containers running in pods to access the Kubernetes Api

`kubectl create serviceaccount <service-accountname>`

``` yaml
...
kind: Pod
...
spec:
  serviceAcountName: <service-accountname>
  containers:
  ...
```
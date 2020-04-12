## API Primitives
Every object has a `spec` and a `status`.

* Spec = Desired state
* Status = Current Status

## Useful commands:
(Only works from Master)

### Get Pods
`kubectl get pods`

or pods in the system namespace
`kubectl get pods -n kube-system`  

### Get Nodes
`kubectl get nodes`

### For a `<name>` from the previous command
`kubectl get node <name>`  

### Output in **YAML**
`kubectl get node <name> -o yaml`


### Describe
`kubectl describe <object-type> <object-name>`

```
kubectl logs <pod>
kubectl exec <pod> -- <command>
kubectl exec my-pod -- ls /etc/
```
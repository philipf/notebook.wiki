# Index

- [Installation](https://github.com/philipf/notebook/wiki/K8s-Installation)
- [Basic concepts](https://github.com/philipf/notebook/wiki/K8s--Exploration)
- [Pod basics](https://github.com/philipf/notebook/wiki/K8s-Pods)
- [ConfigMaps](https://github.com/philipf/notebook/wiki/K8s-Basic-Container-Configuration)
- [Secrets](https://github.com/philipf/notebook/wiki/K8s-Secrets)
- [Resource limits](https://github.com/philipf/notebook/wiki/K8s-Resources-Limits)
- [Service Accounts](https://github.com/philipf/notebook/wiki/K8s-Service-Accounts)
- [Probes](https://github.com/philipf/notebook/wiki/K8s-Probes)
- [Labels and Annotations](https://github.com/philipf/notebook/wiki/K8s-Labels-and-Annotations)
- [Deployments](https://github.com/philipf/notebook/wiki/K8s-Deployments)
- [Rolling Updates and Rollbacks](https://github.com/philipf/notebook/wiki/K8s-Rolling-Updates-and-Rollbacks)
- [Services](https://github.com/philipf/notebook/wiki/K8s-Services)
- [Volumes](https://github.com/philipf/notebook/wiki/K8s-Volumes)

## Code completion
```bash
source <(kubectl completion bash) # setup autocomplete in bash into the current shell, bash-completion package should be installed first.
echo "source <(kubectl completion bash)" >> ~/.bashrc # add autocomplete permanently to your bash shell.

alias k=kubectl
complete -F __start_kubectl k
```

https://kubernetes.io/docs/reference/kubectl/cheatsheet/


## Various commands
```bash
kubectl logs <pod-name> -c <container-name>
```

```bash
kubectl top nodes
kubectl top pods

kubectl get pods --all-namespaces

# Update pod settings while running
kubectl edit pod <pod-name> -n <namespace>

# Export current spec without state, useful to make edits to pod when not allowed while running
kubectl get pod <pod-name> -n <name-space> -o yaml --export
```
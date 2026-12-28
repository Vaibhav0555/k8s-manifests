# My Kubernetes lab (Mac)

Rebuild the whole lab from zero in about 5 minutes.

## What this lab is
- A local Kubernetes cluster made with **kind** (Kubernetes IN Docker).
- 3 nodes: 1 control plane (the brain) + 2 workers (run the apps).
- Each "node" is a Docker container on my Mac.

## 1. Install the tools
Docker Desktop must be running.

```bash
brew install kubectl kind
kubectl version --client
kind version
```

## 2. Cluster file
`kind-3node.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

## 3. Create the cluster (1-3 minutes)

```bash
kind create cluster --name lab --config kind-3node.yaml
```

## 4. Shortcut `k` + Tab completion (zsh)
Add once to `~/.zshrc`, then run `source ~/.zshrc`:

```bash
autoload -Uz compinit && compinit
source <(kubectl completion zsh)
alias k=kubectl
compdef __start_kubectl k
```

## 5. Check it works

```bash
k get nodes                 # 3 nodes, all Ready
k config current-context    # kind-lab
docker ps                   # 3 kindest/node containers
```

## 6. Contexts (which cluster kubectl talks to)

```bash
k config get-contexts           # * = current
k config use-context kind-lab   # switch
```

Always check the current context before deleting anything.

## 7. Delete the lab

```bash
kind delete cluster --name lab
```

## Problems I hit
- `bind: address already in use` on port 8081: a Java app uses it, so use other host ports (9081+).
- New node shows `NotReady` for ~30 s: normal, the Pod network (CNI) is still starting.
- Old `minikube` context left behind: removed with `k config delete-context/delete-cluster/delete-user minikube`.

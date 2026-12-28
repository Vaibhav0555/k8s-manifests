# k8s-manifests
My Kubernetes learning repo: every manifest from the course lives here.

## Files
- `kind-3node.yaml`: local cluster, 1 control plane + 2 workers
- `lab-setup.md`: rebuild the lab in 5 minutes
- `why-kubernetes.md`: what Kubernetes automates
- `pod.yaml`: my first Pod

## The 4 fields of every Kubernetes object (A K M S)
| Field | Meaning |
|---|---|
| `apiVersion` | which API version defines this kind (`v1` for Pod) |
| `kind` | the type of object (`Pod`) |
| `metadata` | name and labels |
| `spec` | desired state, written by me |

`status` is written by Kubernetes and shows the actual state.

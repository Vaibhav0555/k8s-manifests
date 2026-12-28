# Why Kubernetes

What I did by hand with Docker, and what Kubernetes does instead.

| What I did by hand | What Kubernetes does instead |
|---|---|
| Started 3 copies one by one | I declare `replicas: 3` (desired state) and Kubernetes keeps exactly 3 running |
| Used 3 different ports | A **Service** gives all copies one stable name and IP and spreads traffic |
| web2 died and stayed dead | **Self-healing**: the loop sees 2 instead of 3 and starts a new copy, even on another machine |
| Replaced each copy to update | **Rolling update** replaces copies a few at a time, and can **roll back** |

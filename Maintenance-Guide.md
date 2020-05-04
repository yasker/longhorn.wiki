## Update NodeOS or Container runtime (etc. Docker)

1. Cordon the node.
    1. Longhorn will automatically disable the node scheduling when a Kubernetes node is cordoned.
1. Drain the node to move the workload to somewhere else.
    1. You will need to use `--ignore-daemonsets` and `--force` options to drain the node. [Is it possible to not to kill the instance manager pods?]
    1. 

## Update Kubernetes

What's the recommended process to update Kubernetes for Rancher?

## Add/remove Disk

## Add/remove Node
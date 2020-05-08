## Update NodeOS or Container runtime for Longhorn v1.0.0

Currently, it's recommended to shut down the workloads with Longhorn volume before performing the node maintenance. Otherwise, it might cause unnecessary replica failure during the node down period.

If shutting down the workloads is not possible, the user can follow the steps below to minimize the impact for node maintenance:
1. Set `Replica Concurrent Rebuild Limit` to 0 in the setting to stop any new replica from rebuilding.
1. Cordon the node
    1. Longhorn will automatically disable the node scheduling when a Kubernetes node is cordoned.
1. Drain the node to move the workload to somewhere else.
    1. You will need to use `--ignore-daemonsets` and `--force` options to drain the node.
    1. Replica processes on the node will be stopped at this stage. Since the rebuild is not allowed, the new replica will not be created or rebuilt.
        1. [Upcoming feature] After adding the support of `Replica eviction`, the user will be able to evict the replicas on the node gracefully.
    1. Engine processes on the node will be migrated with the Pod to other nodes.
    1. After `drain` completed, there should be no engine or replica process running on the node. Two instance managers will still be running on the node, but they're stateless and won't cause interruption to the existing workload.
1. Perform the necessary maintenance, including shutdown/reboot the node.
1. Uncordon the node.
    1. Longhorn will automatically re-enable the node scheduling.
1. Set `Replica Concurrent Rebuild Limit` back to the desired number, e.g. `10`.
    1. [Upcoming feature] After adding the support of `Reuse existing replica data for rebuild`, the replica rebuild would be faster and took fewer spaces.

If the maintenance are performed on multiple nodes, we suggest keeping `Replica Concurrent Rebuild Limit` at 0 until all the maintenance work was done.

## Update Kubernetes

What's the recommended process to update Kubernetes for Rancher?

## Add/remove Disk

## Add/remove Node
1) A DaemonSet makes sure it creates one pod on each existing node.
2) A DaemonSet ensures that all (or some) Nodes run a copy of a Pod.
3) As nodes are added to the cluster, Pods are added to them. As nodes are removed from the cluster, those Pods are garbage collected. Deleting a DaemonSet will clean up the Pods it created.
4) Certain cases exist when you want a pod to run on each and every node in the cluster and each node needs to run exactly one instance of the pod.
5) Those cases include infrastructure-related pods that perform system-level operations.
 For example:
  running a cluster storage daemon on every node
  running a logs collection daemon on every node
  running a node monitoring daemon on every node
  kube-proxy process, which needs to run on all nodes to make services work.
6) A DaemonSet deploys pods to all nodes in the cluster, unless you specify that the pods should only run on a subset of all the nodes. This is done by specifying the node-Selector property in the pod template.

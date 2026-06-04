# Part I: Working With Core Concepts

This lab folder teaches the Kubernetes fundamentals required for more advanced topics by practicing pods, ReplicaSets, deployments, services, and stateful workloads.

## Lab sections

- [Pods](pods.md)
- [ReplicaSet](replicasets.md)
- [Deployments](deployments.md)
- [Services](services.md)
- [StatefulSet](statefulset.md)

## Full step-by-step guide

### 1. Pods

1. Connect to the provisioned Kubernetes cluster.
2. Check existing pods in all namespaces:
   - `kubectl get pods --all-namespaces`
3. Answer these questions:
   - How many pods exist in the cluster?
   - What image does a `coredns-*` pod use in `kube-system`?
   - What image does a `kube-proxy-*` pod use in `kube-system`?
   - Which nodes are the pods running on?
4. Create a pod manifest for `mc1` with two containers and one shared `emptyDir` volume.
5. Apply the manifest:
   - `kubectl apply -f mc1.yaml`
6. Verify the pod status and fix any problems.
7. Check how many containers exist in the `webapp` pod.
8. Create a new pod using the `redis` image.

### 2. ReplicaSet

1. Create a ReplicaSet with 3 replicas based on the pod template from the Pods lab.
2. Delete one pod managed by that ReplicaSet.
3. Observe that ReplicaSet recreates the missing pod.
4. Create the following ReplicaSet manifest and fix the template labels if needed:
   - `apiVersion: apps/v1`
   - `selector.matchLabels` must match `template.metadata.labels`
5. Change the ReplicaSet image to `redis`.
6. Scale the ReplicaSet up to 10 replicas.
7. Scale the ReplicaSet down to 3 replicas.

### 3. Deployments

1. Create a deployment named `webapp` using image `nginx`.
   - `kubectl create deployment webapp --image=nginx`
2. Add label `tier=frontend` to the deployment.
3. Update the deployment image to `nginx:1.16.1`.
   - `kubectl set image deployment/webapp webapp=nginx:1.16.1`
4. Deploy a faulty image version:
   - `kubectl set image deployment/webapp webapp=nginx:1.16687777`
5. Observe the rollout and check pod status.
6. Roll back to the previous working version:
   - `kubectl rollout undo deployment/webapp`
7. Scale the deployment to 10 replicas.
   - `kubectl scale deployment/webapp --replicas=10`
8. Compare methods:
   - `kubectl edit deployment/webapp`
   - `kubectl scale deployment/webapp --replicas=<n>`
   - `kubectl apply -f deployment.yaml`

### 4. Services

1. Expose the deployment with a LoadBalancer service on port 80.
   - `kubectl expose deployment webapp --type=LoadBalancer --port=80`
2. Check service details:
   - `kubectl get svc webapp -o wide`
3. Change the service to expose port 8080.
4. Scale the deployment to 15 replicas.
   - `kubectl scale deployment/webapp --replicas=15`
5. Check endpoints:
   - `kubectl get ep`
6. Update the service to expose both ports 80 and 8080.
7. Forward a local port to the deployment:
   - `kubectl port-forward deployment/webapp 8585:80`

### 5. StatefulSet and Logging Stack

1. Create the namespace:
   - `kubectl create namespace kube-logging`
2. Create a headless Elasticsearch service in `kube-logging`.
3. Create a StatefulSet named `es-cluster` with 3 replicas using Elasticsearch image `docker.elastic.co/elasticsearch/elasticsearch:7.2.0`.
4. Ensure the StatefulSet includes:
   - `serviceName: elasticsearch`
   - `volumeClaimTemplates`
   - `initContainers` for permissions and system settings
5. Monitor rollout:
   - `kubectl rollout status sts/es-cluster -n kube-logging`
6. Port-forward to the first Elasticsearch pod:
   - `kubectl port-forward es-cluster-0 9200:9200 -n kube-logging`
7. Verify cluster state:
   - `curl http://localhost:9200/_cluster/state?pretty`
8. Create Kibana service and deployment using image `docker.elastic.co/kibana/kibana:7.2.0`.
9. Confirm Kibana rollout and pods:
   - `kubectl rollout status deployment/kibana -n kube-logging`
   - `kubectl get pods -n kube-logging`
10. Get the Kibana service external IP:
    - `kubectl get svc -n kube-logging`
11. Open Kibana at `http://<EXTERNAL-IP>:5601` and create an index pattern for `logstash-*`.
12. Deploy Fluentd resources:
    - ServiceAccount, ClusterRole, ClusterRoleBinding, DaemonSet
13. Verify Fluentd pods and daemonset:
    - `kubectl get ds -n kube-logging`
    - `kubectl get pods -n kube-logging`
14. Create a sample `counter` pod and confirm logs appear in Kibana.

## Useful commands

- `kubectl get pods -A`
- `kubectl describe pod <name>`
- `kubectl logs <pod> [-c <container>]`
- `kubectl get svc -n kube-logging`
- `kubectl get sts -n kube-logging`
- `kubectl get ds -n kube-logging`

## Notes

- Use `kubectl apply -f <manifest>` when working with YAML.
- Use `kubectl delete <resource> <name>` only when you need to remove an object.
- Label selectors must match exactly between `spec.selector` and `spec.template.metadata.labels` in ReplicaSets and Deployments.
- StatefulSets are used when stable network IDs and persistent volumes are required.



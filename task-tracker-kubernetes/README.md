# Task-Tracker Kubernetes deployment

---

### Pre-requisites

* Kubernetes Cluster should be ready and running.
* It should be accessible through `kubectl`.
* Helm should be installed.

---

### Prepare nodes for Persistent-Volume

Since manifests make use of Persistent-Volume on Disk at the location `/var/lib/bitnami/task-tracker-mongodb/`,
Change Ownership of directory `/var/lib/bitnami/` to user:group `1001:1001`.

RUN these commands 
```bash
sudo mkdir -p /var/lib/bitnami/
sudo chown -R 1001:1001 /var/lib/bitnami
```

If there are multiple Nodes in the Cluster, these commands should be run on Node beforehand, where `task-tracker-db-mongodb` pod will be scheduled.

If using one of Managed Kubernetes CLuster offerings by a cloud provider, only apply `task-tracker-mongodb-pvc`.

## Running Task-Tracker 

* To run Task-Tracker, Apply the Task-Tracker manifests in the Order or RUN the command from project root directory,
```bash
make start-task-tracker
```
if Managed kubernetes cluster set environment variable "MANAGED_K8S_CLUSTER"="1"

* To access the Task-Tracker, port-forward the `traefik` service or RUN the command from project root directory to forward to 3000, 
```bash
make port-forward-task-tracker-3000
```
 if the Cluster is __public__, it can be accessed directly by its public/external IP address, check if the `treafik` has public/external IP,
 ```
kubectl get svc -n traefik
```

* To terminate the Task-Tracker delete all manifests or RUN the command from project root directory,
```
make stop-task-tracker
```

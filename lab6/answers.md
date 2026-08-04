# Lab 6 – Checkpoint Answers

## Checkpoint Q1
The control plane is the "brain" of the Kubernetes cluster. It contains components such as the API Server, Scheduler, Controller Manager, and etcd. It makes decisions about the cluster (scheduling, scaling, self-healing, etc.).

A worker node is a machine that actually runs the application containers (Pods). It contains the kubelet, kube-proxy, and the container runtime. The control plane tells the worker nodes what to do.

## Checkpoint Q2
Yes, the IP address changed after deleting and recreating the Pod.

Pods are ephemeral. When a Pod is deleted, Kubernetes creates a completely new Pod. The new Pod gets a new IP address from the cluster’s network (CNI). This is why we should never rely on a Pod’s IP directly.

## Checkpoint Q3
Using the control-loop model:

1. **Desired State**: The Deployment wanted 3 replicas of the frontend Pod.
2. **Controller watches**: The Deployment controller continuously watched the actual number of Pods.
3. **Actual State**: After I deleted one Pod, only 2 Pods remained.
4. **Gap Detected**: The controller detected that the actual state (2) did not match the desired state (3).
5. **Reconcile**: The controller automatically created a new Pod to bring the count back to 3.

## Checkpoint Q4
Because each tier is an independent Deployment (or StatefulSet).  
The frontend Deployment only manages its own Pods. Scaling the frontend changes only the number of frontend replicas. The database StatefulSet is completely separate, so it is not affected.

## Checkpoint Q5
- **Port-forward** gives temporary access to a single Pod from your local machine. It is useful for debugging but is not a permanent solution.
- **Service** provides a stable network endpoint (ClusterIP or NodePort) that load-balances traffic to all matching Pods.

Services are important because Pods are ephemeral and their IPs change. A Service gives a constant DNS name and IP that applications can use even when Pods are replaced.

## Checkpoint Q6
Docker Compose does not support rolling updates or automatic rollbacks.  
With Docker Compose you would have to stop the old containers and start new ones, which usually causes downtime. Kubernetes performs a rolling update (new Pods are created before old ones are terminated) and can instantly roll back to the previous version if something goes wrong.

## Checkpoint Q7
- **Frontend and API** are **stateless**. They do not store any important data. Any Pod can be replaced at any time, so a normal Deployment is perfect.
- **Database (Postgres)** is **stateful**. It needs:
  - Stable network identity (postgres-0, postgres-1, …)
  - Persistent storage that survives Pod restarts
  - Ordered startup and shutdown

  A StatefulSet + PersistentVolumeClaim provides these guarantees. A normal Deployment does not.

## Checkpoint Q8
No. The data would have been lost.

A normal Deployment uses ephemeral storage. When the Pod is deleted, its filesystem is also deleted.  
Because we used a StatefulSet with a PersistentVolumeClaim, the data is stored on a Persistent Volume that is independent of the Pod. When the Pod was recreated, it re-attached to the same volume and the data was still there.

## Checkpoint Q9
The broken Pod showed status **ImagePullBackOff** (or ErrImagePull).

This is closely related to the statuses listed in the lecture (Pending / CrashLoopBackOff / etc.).  
It means Kubernetes could not pull the container image because the tag was wrong (`nginx:definitely-not-a-real-tag`). The kubelet keeps retrying (with backoff) to pull the image.

Ah! I understand — you want **a single block that you can just select and copy entirely**. Here it is in **one plain block**, no extra markdown blocks or IDs, ready to copy:

---

# Kubernetes Labs 1–4: From Pods to Multi-Environment Deployments and Blue-Green Deployment

## Lab Summary

This lab series covers:

1. Deploying applications with Deployments (Lab 1)
2. Exposing apps with Services and troubleshooting (Lab 2)
3. Multi-namespace deployments with frontend/backend and DNS (Lab 3)
4. Blue-green deployment and emptyDir storage troubleshooting (Lab 4)

---

## Lab 1: From Pods to Deployments

* Created `web-app` Deployment with `nginx:1.23` (1 replica)
* Scaled to 3 replicas and observed ReplicaSet
* Updated image to `nginx:1.24` and rolled back to previous version

**Commands:**
kubectl get pods
kubectl scale deployment web-app --replicas=3
kubectl set image deployment/web-app nginx=nginx:1.24
kubectl rollout undo deployment/web-app

---

## Lab 2: Exposing Deployment and Troubleshooting

* Exposed `web-app` via ClusterIP service: `web-service`
* Simulated pod crash and image pull failure
* Fixed broken image and verified rollout

**Commands:**
kubectl expose deployment web-app --name=web-service --port=80 --target-port=80 --type=ClusterIP
kubectl exec -it <pod> -- pkill nginx
kubectl set image deployment/web-app nginx=nginx:latest
kubectl rollout status deployment/web-app

---

## Lab 3: Multi-Environment Deployments

* Created `dev` and `staging` namespaces
* Deployed `backend` and `frontend` in both namespaces
* Verified DNS resolution:

kubectl run debug --rm -it --image=busybox --namespace=dev --restart=Never -- sh
nslookup backend           # resolves to backend.dev.svc.cluster.local
nslookup backend.staging.svc.cluster.local

* Verified isolation: changes in staging do not affect dev

---

## Lab 4: Logger Blue-Green Deployment

### v1 Logger Deployment

* Writes timestamps to `/log/output.txt`
* emptyDir retains data on container restart, cleared on pod deletion

### v2 Logger Deployment (Initial Bug)

* `mountPath` wrong (`/var/log/app`) → CrashLoopBackOff

### Fixed v2 Deployment

volumeMounts:

* name: log-volume
  mountPath: /log  # fixed
  volumes:
* name: log-volume
  emptyDir: {}

**Verification:**
kubectl exec -it <logger-v2-pod> -n staging -- sh
cat /log/output.txt  # Shows timestamp + hostname

### Logger Service

* Routes traffic to v2 pods only (blue-green deployment)

---

## Storage Behavior

| Action            | emptyDir Behavior |
| ----------------- | ----------------- |
| Container restart | Data persists     |
| Pod deletion      | Data lost         |

---

## Troubleshooting

* Issue: v2 pods could not write logs → CrashLoopBackOff
* Cause: wrong volume mount (`/var/log/app`)
* Fix: corrected to `/log` and updated deployment
* Verified logs present in new pods

---

## Commands Used

kubectl get pods
kubectl get svc
kubectl get deployments
kubectl get endpoints
kubectl scale deployment
kubectl set image deployment
kubectl rollout status
kubectl rollout undo
kubectl expose deployment
kubectl exec -it <pod> -- sh
kubectl describe pod <pod>
kubectl logs <pod>
kubectl run debug --rm -it --image=busybox --namespace=<ns> --restart=Never -- sh
kubectl apply -f <manifest.yaml>

---

## Manifests Directory

manifests/
├─ v1/logger-deployment.yaml
├─ v2/logger-deployment.yaml
├─ service/logger-service.yaml
├─ dev/
│  ├─ backend-deployment.yaml
│  ├─ frontend-deployment.yaml
├─ staging/
├─ backend-deployment.yaml
├─ frontend-deployment.yaml


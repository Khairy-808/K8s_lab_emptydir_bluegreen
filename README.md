# 🚀 Kubernetes Lab 4 — emptyDir & Blue-Green Deployment

## 📌 Overview
In this lab, we deployed a logging application inside a Kubernetes cluster to explore:

- 📦 How `emptyDir` volumes work
- 🔄 Behavior during container restart vs pod recreation
- 🚦 Blue-Green deployment strategy
- 🐞 Debugging a real-world configuration bug (`CrashLoopBackOff`)

This lab simulates real DevOps scenarios involving storage, deployments, and troubleshooting.

---

## 🏗️ Architecture

            +---------------------+
            |   logger-service    |
            |   (ClusterIP)       |
            +----------+----------+
                       |
            -----------------------
            |                     |
    +---------------+     +---------------+
    |  logger v1    |     |  logger v2    |
    | (1 replica)   |     | (2 replicas)  |
    +---------------+     +---------------+

Each Pod uses:
👉 emptyDir volume mounted at /log
👉 Container writes logs continuously


---

## ⚙️ Technologies Used

- Kubernetes (kubectl)
- YAML (Declarative configs)
- BusyBox container
- emptyDir volume
- ClusterIP Service

---

## 📁 Project Structure


Lab_4/
│
├── manifests/
│ ├── v1/
│ │ └── logger-deployment.yaml
│ │
│ ├── v2/
│ │ └── logger-deployment.yaml
│ │
│ └── service/
│ └── logger-service.yaml
│
└── README.md


---

## 🚀 Deployment Steps

### 1️⃣ Create Namespace
```bash
kubectl create namespace staging
2️⃣ Deploy Logger v1
kubectl apply -f manifests/v1/logger-deployment.yaml
kubectl apply -f manifests/service/logger-service.yaml
3️⃣ Verify Deployment
kubectl get all -n staging
4️⃣ Check Logs
kubectl exec -n staging -it <pod-name> -- cat /log/output.txt
📦 Understanding emptyDir Behavior
🔹 Case 1: Container Restart
kubectl exec -n staging -it <pod> -- /bin/sh
kill 1

📌 Result:

Container restarts

Pod remains the same

✅ Data is preserved

👉 Why?
Because emptyDir is tied to the Pod, not the container.

🔹 Case 2: Pod Deletion
kubectl delete pod -n staging <pod>

📌 Result:

New Pod is created

❌ Old data is lost

👉 Why?
Because a new Pod = new emptyDir

🔄 Blue-Green Deployment
Step 1 — Deploy v2 (New Version)
kubectl apply -f logger-v2.yaml
Step 2 — Switch Traffic
kubectl patch svc logger-service -n staging \
-p '{"spec":{"selector":{"version":"v2"}}}'

📌 Now:

Traffic moves from v1 → v2

Zero downtime deployment ✅

🐞 Bug Scenario — CrashLoopBackOff
❌ Problem

The container writes logs to:

/log/output.txt

But volume was mounted to:

/var/log/app

📌 Result:

Directory /log does not exist

Container fails

Kubernetes keeps restarting it

→ CrashLoopBackOff

🔍 Debugging Steps
kubectl get pods -n staging
kubectl describe pod -n staging <pod>
kubectl logs -n staging <pod>

📌 Error Example:

can't create /log/output.txt: nonexistent directory
✅ Fix

Update the mount path:

volumeMounts:
  - name: log-volume
    mountPath: /log

Then:

kubectl apply -f manifests/v2/logger-deployment.yaml
kubectl rollout restart deployment/logger-v2 -n staging
kubectl rollout status deployment/logger-v2 -n staging
🧪 Final Verification
kubectl get pods -n staging
kubectl get endpoints -n staging logger-service
kubectl logs -n staging <pod>

Expected output:

Sun Mar 17 12:00:00 UTC 2026 - Host: logger-v2-xxxx
🧠 Key Learnings

✅ emptyDir persists only during Pod lifecycle
✅ Container restart ≠ data loss
❌ Pod recreation = data loss
✅ Blue-Green deployment enables zero downtime
✅ Label selectors control traffic routing
✅ Misconfigured volumes can crash containers

💡 Real-World Insight

This lab reflects real production issues:

Logging systems losing data unexpectedly

Deployment rollouts failing due to misconfiguration

Importance of debugging skills in Kubernetes

📣 Conclusion

In this lab, we:

Built a logging system using emptyDir

Tested storage lifecycle behavior

Implemented Blue-Green deployment

Diagnosed and fixed a critical bug

🎯 This is a strong foundation for real-world DevOps and Kubernetes operations.

🙌 Author

Mohannad Khairy
DevOps Engineer 🚀

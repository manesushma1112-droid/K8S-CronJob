 Kubernetes CronJob - Automated Pod Creation


 Project Overview

This project demonstrates how to create Kubernetes Pods automatically using CronJob. The CronJob schedules a Job at regular intervals, and each Job creates a Pod to execute a simple task.


Prerequisites

- Docker Desktop
- Kubernetes Enabled in Docker Desktop
- kubectl
- VS Code

Verify installation:

```bash
docker --version
kubectl version --client
kubectl get nodes
```

---

## Project Structure

```
K8S-CronJob/
│── cronjob.yaml
└── README.md


Step 1: Enable Kubernetes

1. Open Docker Desktop.
2. Go to Settings → Kubernetes.
3. Enable Kubernetes.
4. Click Apply & Restart.

Verify:

kubectl get nodes

Step 2: Create Namespace


kubectl create namespace cron-demo

Step 3: Create CronJob

Create a file named cronjob.yaml.

Yaml:


apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-cronjob
  namespace: cron-demo

spec:
  schedule: "*/1 * * * *"

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never

          containers:
          - name: hello
            image: busybox
            command:
            - /bin/sh
            - -c
            - |
              date
              echo "Hello from Kubernetes CronJob"


Step 4: Deploy


kubectl apply -f cronjob.yaml

Step 5: Verify Resources

View CronJob

kubectl get cronjobs -n cron-demo


View Jobs


kubectl get jobs -n cron-demo


View Pods

kubectl get pods -n cron-demo


View Logs


kubectl logs <pod-name> -n cron-demo


Cleanup

Delete CronJob


kubectl delete cronjob hello-cronjob -n cron-demo


Delete Namespace

kubectl delete namespace cron-demo


Workflow

CronJob
   │
   ▼
Creates Job
   │
   ▼
Creates Pod
   │
   ▼
Runs BusyBox Container
   │
   ▼
Prints Date & Message
   │
   ▼
Pod Completed

Technologies Used

- Kubernetes
- Docker Desktop
- kubectl
- YAML
- VS Code

Learning Outcomes

- Understand Kubernetes CronJobs.
- Schedule Jobs automatically.
- Monitor Jobs and Pods.
- View container logs.
- Manage Kubernetes resources using kubectl.


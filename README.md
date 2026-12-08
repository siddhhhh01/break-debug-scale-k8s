# break-debug-scale-k8s
Hands-on Kubernetes troubleshooting demo for KCD Pune: broken manifests, fixes, Prometheus alerts and Grafana dashboards.
# Break It, Debug It, Scale It: Kubernetes Troubleshooting Live

Companion repo for my KCD Pune talk. Hands-on practice for debugging
broken Kubernetes workloads and catching them with Prometheus and Grafana.

## What's coming
- Local kind cluster setup (one script)
- Four broken deployments to debug: ImagePullBackOff, CrashLoopBackOff,
  Pending, OOMKilled (plus a bonus Service with no endpoints)
- The fix for each one
- Prometheus alerts and Grafana dashboards for each failure
- Autoscaling demo with the Horizontal Pod Autoscaler
- A four-step debugging checklist: status, describe, events, logs

## Speaker
Siddharth Mehta

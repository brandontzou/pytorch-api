# Project Deployment Results

## Endpoint Verification

The deployed service is accessible via:

```bash
curl https://brandontzou.mids255.com/project/health
```

Response:

```json
{"status":"healthy"}
```

**Screenshot: Endpoint Health Check**  
![Health Check](images/curl-health.png)

---

## Load Testing (k6)

k6 load testing was performed against the deployed endpoint.

- ~65 requests/second throughput  
- 100% success rate  
- p99 latency ~2.5s  

**Screenshot: k6 Load Test Results**  
![k6 Results](images/k6-summary.png)

> Note: The p99 latency slightly exceeded the 2s target (~2.5s). This is likely due to model inference overhead and resource contention under peak load. Despite this, the system maintained a 100% success rate and stable throughput, and autoscaling functioned correctly.

---

## Autoscaling Behavior

The system uses a Horizontal Pod Autoscaler (HPA) to scale under load.

Pods scaled dynamically in response to traffic:

**Screenshot: Pod Scaling**  
![Pods Scaling](images/pods-scaling.png)

HPA adjusted replicas based on CPU utilization:

**Screenshot: HPA Scaling**  
![HPA Scaling](images/hpa-scaling.png)

---

## Grafana Monitoring

Grafana dashboards show system behavior during load testing.

### Workload Overview

Displays request throughput and latency under load:

**Screenshot: Grafana Workload Dashboard**  
![Grafana Workload](images/grafana-workload.png)

### Inbound Workload Metrics

Shows request rate and latency distribution (P50, P90, P99):

**Screenshot: Grafana Inbound Metrics**  
![Grafana Inbound](images/grafana-inbound.png)
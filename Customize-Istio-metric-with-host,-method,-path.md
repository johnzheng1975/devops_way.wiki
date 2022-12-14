## Support Istio metric with host, method, path 

### Current Situation
- Currently istio support metrics on service level, all api will be summized together, without caring host, method, path.
- If you want to know API details, only way is focus on access_logs, which need customize and has some latency.

### New Solution
- Istio telemery is from 1.12, and become more and more mature.
- With it, we can change the metric, like below:
```
apiVersion: telemetry.istio.io/v1alpha1
kind: Telemetry
metadata:
  name: namespace-metrics
  namespace: default
spec:
  metrics:
  - providers:
    - name: prometheus
    overrides:
    - tagOverrides:
        request_host:
          value: request.host
        request_method:
          value: request.method
        request_path:
          value: request.path
```

### Test 
- Install istio
- Change its ingress svc to HP access only.  
  ```
  k apply -f ../istio-ingressgateway.yaml
  ```
- Install httpbin/sleep service
  ```
  k apply -f samples/httpbin/httpbin-gateway.yaml
  k apply -f samples/httpbin/httpbin.yaml
  k apply -f samples/sleep/sleep.yaml
  ```
 - Change httpbin deploy, add extraStatTags annotations
  ```
  spec:
    template:
      metadata:
        annotations:
          sidecar.istio.io/extraStatTags: request_host,request_method,request_path
  ```

- Forward the istio port 15000, test with api
  ```
  k port-forward deploy/httpbin 15000:15000
  k exec -ti deploy/sleep  -- curl httpbin:8000/put -XPUT
  ```
- Test result, a new metrics with path is showed.
  ```
  $ curl localhost:15000/stats/prometheus  | grep "istio_requests_total"
  istio_requests_total{response_code="200",reporter="destination",source_workload="sleep",source_workload_namespace="default",source_principal="spiffe://cluster.local/ns/default/sa/sleep",source_app="sleep",source_version="unknown",source_cluster="Kubernetes",destination_workload="httpbin",destination_workload_namespace="default",destination_principal="spiffe://cluster.local/ns/default/sa/httpbin",destination_app="httpbin",destination_version="v1",destination_service="httpbin.default.svc.cluster.local",destination_service_name="httpbin",destination_service_namespace="default",destination_cluster="Kubernetes",request_protocol="http",request_host="httpbin:8000",response_flags="-",grpc_response_status="",connection_security_policy="mutual_tls",source_canonical_service="sleep",destination_canonical_service="httpbin",source_canonical_revision="latest",destination_canonical_revision="v1",request_method="GET",request_path="/status/200"} 1
  istio_requests_total{response_code="200",reporter="destination",source_workload="sleep",source_workload_namespace="default",source_principal="spiffe://cluster.local/ns/default/sa/sleep",source_app="sleep",source_version="unknown",source_cluster="Kubernetes",destination_workload="httpbin",destination_workload_namespace="default",destination_principal="spiffe://cluster.local/ns/default/sa/httpbin",destination_app="httpbin",destination_version="v1",destination_service="httpbin.default.svc.cluster.local",destination_service_name="httpbin",destination_service_namespace="default",destination_cluster="Kubernetes",request_protocol="http",request_host="httpbin:8000",response_flags="-",grpc_response_status="",connection_security_policy="mutual_tls",source_canonical_service="sleep",destination_canonical_service="httpbin",source_canonical_revision="latest",destination_canonical_revision="v1",request_method="PUT",request_path="/put"} 1
  ```

### Refer to:
- https://istio.io/latest/docs/tasks/observability/metrics/customize-metrics/
- https://events.istio.io/istiocon-2022/sessions/understanding-the-new-istio-telemetry-api/
# Install Kor

```bash
helm repo add kor https://yonahd.github.io/kor
helm repo update
helm upgrade -i kor --namespace kor --create-namespace kor/kor
```
### Deploy cronjob to get all Kors.
```bash
kubectl apply -f cronjob.yaml
```

# Grafana

Check `serviceMonitorSelector` of prometheus you are running.
```bash
kubectl get prometheus/prometheus-kube-prometheus-prometheus -n prometheus -o yaml | grep -A

5 serviceMonitor
  serviceMonitorNamespaceSelector: {}
  serviceMonitorSelector:
    matchLabels:
      release: prometheus
  shards: 1
  tsdb:
    outOfOrderTimeWindow: 0s
```

So I edited my servicemonitor created by helm to add `metadata.labels.release: prometheus`

You can check it in prometheus
```bash
kubectl port-forward svc/kube-prometheus-stack-prometheus -n monitoring 9090
```
Open: http://localhost:9090/targets
search for `kor`, if you find it go to the next step.

If it's up, you are good to import Grafana.

Open Grafana > Dashboards > New > Import > past ID `19863` > Import. Done ✅.

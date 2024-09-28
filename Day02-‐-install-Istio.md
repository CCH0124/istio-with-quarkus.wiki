```bash
k3d cluster create -c config.yaml  --servers-memory 2G --agents-memory 2G
```

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
```


```bash
helm install istio-base istio/base --version 1.23.2 -n istio-system --create-namespace --wait # CRD
helm install istiod istio/istiod --version 1.23.2 -n istio-system --create-namespace --wait # Istio Daemon
```
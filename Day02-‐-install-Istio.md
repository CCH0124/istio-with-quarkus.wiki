```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
```


```bash
helm install istio-base istio/base --version 1.21.1 -n istio-system --create-namespace # CRD
helm install istiod istio/istiod --version 1.21.1 -n istio-system --create-namespace --wait # Istio Daemon
```
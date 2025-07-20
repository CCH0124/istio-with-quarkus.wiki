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

1. `istio/base` 其中包含叢集範圍的自訂資源定義（CRD）
2. 以下是安裝成功後應有的狀態

```bash
$ helm -n istio-system ls
NAME            NAMESPACE       REVISION        UPDATED                                 STATUS          CHART           APP VERSION
istio-base      istio-system    1               2025-07-20 16:07:08.712564759 +0800 CST deployed        base-1.26.2     1.26.2
istiod          istio-system    1               2025-07-20 16:07:17.754103083 +0800 CST deployed        istiod-1.26.2   1.26.2
```

```bash
$ kubectl -n istio-system get pods
NAME                      READY   STATUS    RESTARTS   AGE
istiod-674559ccfd-mcqth   1/1     Running   0          108m
```


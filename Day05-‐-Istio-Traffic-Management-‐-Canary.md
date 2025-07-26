
```bash
$ kubectl apply -f kubernetes/kubernetes.yml
$ kubectl apply -f kubernetes/version2/kubernetes.yml
$ kubectl apply -f kubernetes/canary/gateway.yaml
```


金絲雀部署（Canary Deployment）是一種在軟體發布時降低風險的策略，透過將新版本的應用程式流量逐漸引導到一小部分使用者，同時監控其效能和行為，以確保新版本穩定且符合預期。如果新版本出現問題，可以快速地將流量導回舊版本，將影響範圍降到最小。Istio 作為一個服務網格，提供了強大的流量管理功能，能夠輕鬆實現金絲雀部署，而無需修改應用程式程式碼。
Istio 實現金絲雀部署主要依賴於以下兩個核心流量管理資源：
1. 虛擬服務 (Virtual Services)
2. 目的地規則 (Destination Rules)

1. 虛擬服務 (Virtual Services)
虛擬服務允許您配置如何將請求路由到 Istio 服務網格中的服務。它將客戶端發送請求的目標與實際實現請求的後端工作負載強烈地解耦。

下面是範例，展示了如何將流量逐漸從 v1 版本轉移到 v2 版本

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: helloworld
spec:
  hosts:
  - "istio-lab.cch.com"
  gateways:
  - helloworld-gateway
  http:
  - match:
    - uri:
        prefix: /hello
    route:
    - destination:
        host: istio-helloworld.default.svc.cluster.local
        port:
          number: 80
        subset: v1
      weight: 80
    - destination:
        host: istio-helloworld.default.svc.cluster.local
        port:
          number: 80
        subset: v2
      weight: 20  
```

當需要增加 v2 的流量時，只需修改 weight 值，例如將 v2 的權重改為 40，v1 改為 60。Istio 會動態更新 Envoy 代理的配置，實現流量的平滑轉移。

2. 目的地規則 (Destination Rules)
目的地規則與虛擬服務協同工作，用於配置流量到達指定目的地後如何處理。它們在虛擬服務路由規則評估之後應用，因此適用於流量的「真實」目的地。

以下範例目的地規則定義了 `istio-helloworld.default.svc.cluster.local` 的 v1 和 v2 子集，這使得虛擬服務可以獨立地將流量路由到這些特定版本：

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: helloworld-destination
spec:
  host: istio-helloworld.default.svc.cluster.local
  subsets:
  - name: v1
    labels:
      version: v0.0.1
  - name: v2
    labels:
      version: v0.0.2
```


對於 Istio 的配置是動態的，可以即時更新 `VirtualService` 和 `DestinationRule`，流量變化會立即生效，無需停機。，Istio 還提供了其他流量管理功能，如超時 (Timeouts)、重試 (Retries)、斷路器 (Circuit Breakers) 和故障注入 (Fault Injection)。這些功能可以進一步增強應用程式的彈性，並在測試新版本時模擬故障條件。
總之，Istio 透過其強大的流量管理 API (Virtual Services 和 Destination Rules)，提供了一種安全、高效且靈活的方式來執行金絲雀部署，幫助開發者和運營團隊在軟體發布過程中降低風險並提高可靠性。

## Testing

以下是基於上述的配置呈現之結果。

```bash
$ ./kubernetes/canary/generator.sh 
{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:25:55.884785","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:25:57.880456","version":"v0.0.1"}{"ip":"10.42.1.5","hostname":"istio-helloworld-v2-79cf466784-nzhx2","timestamp":"2025-07-26T13:25:59.874559","version":"v0.0.2"}{"ip":"10.42.1.5","hostname":"istio-helloworld-v2-79cf466784-nzhx2","timestamp":"2025-07-26T13:26:01.868376","version":"v0.0.2"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:03.870119","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:05.872525","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:07.871503","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:09.939046","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:11.98816","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:14.022183","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:16.045321","version":"v0.0.1"}{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T13:26:18.060739","version":"v0.0.1"}{"ip":"10.42.1.5","hostname":"istio-helloworld-v2-79cf466784-nzhx2","timestamp":"2025-07-26T13:26:20.069892","version":"v0.0.2"}^
```
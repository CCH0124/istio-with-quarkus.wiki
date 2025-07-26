## Request Routing

在服務網格（Service Mesh）的「請求路由 (Request Routing)」中，「目的地規則 (DestinationRule)」 是 Istio 提供的關鍵流量管理功能之一，其功能與目的旨在對流量到達實際服務目的地後，進行更細緻的策略控制與配置。

目標藉由 HTTP Header 來將流量導致不同版本的服務。
- 學習定義 DestinationRule
- 學習定義 VirtualService

環境上會建立兩個 Deployment 資源，分別是 `version: v0.0.1` 和 `version: v0.0.2`。該兩個 Deployment 資源共用同一個 Service 資源。

Istio 配置如下

```yaml
---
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
---
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: helloworld-gateway
spec:
  selector:
    istio: ingressgateway # use istio default controller
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "istio-lab.cch.com"
---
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
    - headers:
        role:
          exact: qa
    route:
     - destination:
        host: istio-helloworld.default.svc.cluster.local
        port:
          number: 80
        subset: v2  
  - match:
    - uri:
        prefix: /hello
    route:
    - destination:
        host: istio-helloworld.default.svc.cluster.local
        port:
          number: 80
        subset: v1
```

部署

```bash
$ kubectl apply -f kubernetes/version2/kubernetes.yml
$ kubectl apply -f kubernetes/kubernetes.yml
$ kubectl apply -f kubernetes/version2/istio/gateway.yml
```



上述資源部署完後，接著來理解 Istio 相關組件

## DestinationRule

DestinationRule 的定義與目的「目的地規則」定義了適用於已完成路由的流量的策略。這表示，當 Istio 的虛擬服務 (Virtual Service) 根據其路由規則將請求導向一個「真實」服務後，目的地規則才會被應用。

1. 如何定義與使用「子集 (Subset)」 ? 子集 (Subset) 是目的地規則中一個特別重要的概念。它代表了服務中的一組具名端點。子集可以用於 A/B 測試或將流量路由到服務的特定版本等情境。

1.1 . `定義 subset`

子集主要透過目標規則中的 `subsets` 欄位定義。**每個子集都基於一個或多個標籤 (labels) 來識別服務註冊表中的服務端點（例如 Pod）**。

1.2. 使用子集

一旦在 `DestinationRule` 中定義了服務子集，就可以在虛擬服務 (Virtual Service) 的路由規則中引用這些子集。虛擬服務定義了請求如何路由到服務，並可以根據各種條件（例如 HTTP Header、URI 等）將流量導向特定的服務子集。

>為子集指定的策略只有在路由規則明確地將流量傳送到該子集時才會生效。

2. 目的地規則中的流量策略 (Traffic Policy)

目的地規則的 trafficPolicy 欄位允許配置詳細的流量策略，這些策略可以應用於整個服務或其特定子集。


### 應用場景
透過與虛擬服務協同工作，目的地規則賦能了 Istio 實現多種高級流量管理和網路彈性功能：
• 金絲雀部署 (Canary Rollouts)：逐步將流量從舊版本服務（一個子集）轉移到新版本服務（另一個子集），實現安全且受控的發佈。
• A/B 測試：根據請求屬性（如用戶 Header）將不同比例或特定類型的流量路由到服務的不同版本（不同子集），以進行功能或性能比較。
• 斷路器 (Circuit Breaking)：定義連接數、請求數或錯誤率的限制，以防止單一服務實例過載或故障蔓延。
• 負載平衡定制：為不同版本的服務或特定工作負載選擇最適合的負載平衡演算法。
• 故障注入測試 (Fault Injection)：在虛擬服務中注入延遲或中止錯誤，以測試應用程式在故障條件下的韌性。
• 流量鏡像 (Traffic Mirroring)：將實時流量的副本發送到另一個服務或子集，通常用於測試新版本。
• 區域性負載平衡與故障轉移 (Locality Load Balancing and Failover)：在多區域或多可用區部署中，優先將流量路由到本地區的服務實例，並在本地實例不健康時，將流量故障轉移到其他區域。
• 外部服務流量管理：與服務入口 (Service Entry) 結合，即使是非網格內的外部服務，也可以應用目的地規則來配置其流量策略，例如連接逾時。

[istio | destination-rule](https://istio.io/latest/docs/reference/config/networking/destination-rule/)

## VirtaulService 與 DestinationRule
在 Istio 服務網格中，VirtualService (虛擬服務) 和 DestinationRule (目的地規則) 是兩個核心且緊密協作的資源，用於管理和控制服務之間的流量。它們共同提供了對服務網格內流量行為的精細化控制。

1. VirtualService (虛擬服務) 的功能與目的
VirtualService 定義了如何將請求路由到 Istio 服務網格中的服務。它主要解決了客戶端將請求發送到「邏輯」服務名稱，而 Istio 則負責將這些請求路由到實際工作負載實例的問題。

2. DestinationRule (目的地規則) 的功能與目的
DestinationRule 定義了流量到達特定服務目的地後要應用的策略。可以把 VirtualService 視為定義流量「如何路由到」目的地，而 DestinationRule 則定義了流量到達目的地「後會發生什麼」。

VirtualService 和 DestinationRule 是 Istio 流量管理中的關鍵組成部分，它們相互協同工作，共同實現複雜的流量行為。
它們的關係可以總結為：
• VirtualService 負責「路由」流量，DestinationRule 負責「策略」應用。
    ◦ VirtualService 決定了請求會被導向哪個主機 (host) 以及該主機的哪個子集 (subset)。它根據 HTTP Header、URI、權重等條件來決定如何分發流量。
    ◦ DestinationRule 則在流量到達由 VirtualService 所選擇的目標主機或子集後，定義了該流量的實際網路行為和策略。這包括負載平衡演算法、連接池大小、異常偵測設定以及 TLS 配置等。
• VirtualService 引用 DestinationRule 定義的子集。
    ◦ DestinationRule 定義了服務的不同版本或其他邏輯分組作為「子集」。這些子集在 VirtualService 的路由規則中被引用，以便將流量精確地導向特定的服務版本或實例組。
    ◦ 重要提示：在 DestinationRule 中為子集指定的流量策略，例如負載平衡策略，只有當 VirtualService 的路由規則明確地將流量傳送到該子集時才會生效。

本範例 VirtualService 如下定義:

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
    - headers:
        role:
          exact: qa
    route:
     - destination:
        host: istio-helloworld.default.svc.cluster.local
        port:
          number: 80
        subset: v2  
  - match:
    - uri:
        prefix: /hello
    route:
    - destination:
        host: istio-helloworld.default.svc.cluster.local
        port:
          number: 80
        subset: v1
```

Istio 處理 match 條件是上到下順序匹配，第一個符合條件就執行對應路由。

> match 順序會影響流量路由


## Testing

當 HTTP Header 符合  `role: qa`，流量被路由至 `version: v0.0.2`，否則是 `version: v0.0.1`

```bash
$ curl -v -H "Host: istio-lab.cch.com" -H "role: rd" http://istio-lab.cch.com:9080/hello/info
* Host istio-lab.cch.com:9080 was resolved.
* IPv6: (none)
* IPv4: 192.168.153.132
*   Trying 192.168.153.132:9080...
* Connected to istio-lab.cch.com (192.168.153.132) port 9080
> GET /hello/info HTTP/1.1
> Host: istio-lab.cch.com
> User-Agent: curl/8.5.0
> Accept: */*
> role: rd
>
< HTTP/1.1 200 OK
< content-length: 125
< content-type: application/json;charset=UTF-8
< x-envoy-upstream-service-time: 1
< date: Sat, 26 Jul 2025 09:45:22 GMT
< server: istio-envoy
<
* Connection #0 to host istio-lab.cch.com left intact
{"ip":"10.42.3.5","hostname":"istio-helloworld-7cf98c8d9b-c85hk","timestamp":"2025-07-26T09:45:23.080926","version":"v0.0.1"}
```


```bash
$ curl -v -H "Host: istio-lab.cch.com" -H "role: qa" http://istio-lab.cch.com:9080/hello/info
* Host istio-lab.cch.com:9080 was resolved.
* IPv6: (none)
* IPv4: 192.168.153.132
*   Trying 192.168.153.132:9080...
* Connected to istio-lab.cch.com (192.168.153.132) port 9080
> GET /hello/info HTTP/1.1
> Host: istio-lab.cch.com
> User-Agent: curl/8.5.0
> Accept: */*
> role: qa
>
< HTTP/1.1 200 OK
< content-length: 128
< content-type: application/json;charset=UTF-8
< x-envoy-upstream-service-time: 3
< date: Sat, 26 Jul 2025 09:45:01 GMT
< server: istio-envoy
<
* Connection #0 to host istio-lab.cch.com left intact
{"ip":"10.42.1.5","hostname":"istio-helloworld-v2-79cf466784-nzhx2","timestamp":"2025-07-26T09:45:01.513695","version":"v0.0.2"}
```

整體資料流會是

```
Client (e.g. curl, browser)
        |
        | HTTP Request (Host: istio-lab.cch.com, role: qa)
        v
VMware NAT (192.168.153.132:9080)
        |
        | Port forward
        v
k3d serverlb container (Docker)
        |
        | Port forward
        v
┌──────────────────────────┐
│ Istio Ingress Gateway    │  (istio-ingressgateway, envoy proxy)
└──────────────────────────┘
        |
        | → 根據 Gateway + VirtualService 的 hosts / match 條件判斷
        v
┌──────────────────────────┐
│ Istio VirtualService     │
│ - Match role: qa + uri:/hello  → subset: v2     │
│ - Match uri:/hello      → subset: v1 (fallback) │
└──────────────────────────┘
        |
        | 根據 VirtualService 決定 destination
        v
┌──────────────────────────────┐
│ Istio DestinationRule        │
│ - Subsets: v1 → version=v0.0.1 │
│            v2 → version=v0.0.2 │
└──────────────────────────────┘
        |
        | → Service discovery 對應 selector → Pods
        v
┌──────────────────────────────┐
│ Kubernetes Service: istio-helloworld         │
└──────────────────────────────┘
        |
        | → ClusterIP routing
        v
┌──────────────────────────────┐
│ Pod: istio-helloworld-{v1,v2}│
│ - Container: Quarkus app     │
│ - Sidecar: istio-proxy (Envoy)│
└──────────────────────────────┘
        |
        | app 返回 response
        v
Client 接收到版本資訊 JSON (v1/v2)

```
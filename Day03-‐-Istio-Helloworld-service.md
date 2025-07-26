## Helloworld service
此範例定義了 helloworld 服務，呼叫 API 時會傳回其版本和和 POD 資訊，可將其用作測試服務。

目標
1. 理解 Istio Gateway
2. 理解 Istio VirtualService
3. 透過Gateway 與 VirtualService 設定實現控管流量

## Start the helloworld service
因要整合 Istio 因此要將 Sidecar 啟用。官方上[提供手動和自動注入](https://istio.io/latest/zh/docs/setup/additional-setup/sidecar-injection/)方式。範例將透過 POD 資源使用自動注入，如下表格方式:

Kubernetes Resource | Label | enable | disable
-- | -- | -- | --
Namespace | istio-injection | enabled | disabled
Pod | sidecar.istio.io/inject | "true" | "false"

以下是 helloworld 要部署在 Kubernetes 的資源。

```yaml
---
apiVersion: v1
kind: Service
metadata:
  annotations:
    app.quarkus.io/quarkus-version: 3.24.4
  labels:
    app.kubernetes.io/name: istio-helloworld
    version: v0.0.1
    sidecar.istio.io/inject: "true"
    app.kubernetes.io/managed-by: quarkus
  name: istio-helloworld
  namespace: default
spec:
  ports:
    - name: http
      port: 80
      protocol: TCP
      targetPort: 8080
  selector:
    app.kubernetes.io/name: istio-helloworld
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    app.quarkus.io/quarkus-version: 3.24.4
  labels:
    app.kubernetes.io/name: istio-helloworld
    version: v0.0.1
    sidecar.istio.io/inject: "true"
    app.kubernetes.io/managed-by: quarkus
  name: istio-helloworld
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: istio-helloworld
  template:
    metadata:
      annotations:
        app.quarkus.io/quarkus-version: 3.24.4
      labels:
        version: v0.0.1
        sidecar.istio.io/inject: "true"
        app.kubernetes.io/managed-by: quarkus
        app.kubernetes.io/name: istio-helloworld
    spec:
      containers:
        - env:
            - name: KUBERNETES_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: QUARKUS_APPLICATION_VERSION
              value: v0.0.1
          image: registry.hub.docker.com/cch0124/istio-helloworld:v0.0.1
          imagePullPolicy: Always
          livenessProbe:
            failureThreshold: 3
            httpGet:
              path: /q/health/live
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 5
            periodSeconds: 10
            successThreshold: 1
            timeoutSeconds: 10
          name: istio-helloworld
          ports:
            - containerPort: 8080
              name: http
              protocol: TCP
          readinessProbe:
            failureThreshold: 3
            httpGet:
              path: /q/health/ready
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 5
            periodSeconds: 10
            successThreshold: 1
            timeoutSeconds: 10
          resources:
            limits:
              cpu: 500m
              memory: 512Mi
            requests:
              cpu: 250m
              memory: 10Mi
          startupProbe:
            failureThreshold: 3
            httpGet:
              path: /q/health/started
              port: 8080
              scheme: HTTP
            initialDelaySeconds: 5
            periodSeconds: 10
            successThreshold: 1
            timeoutSeconds: 10
```

接著我們要定義 Istio 相關資源

1. Gateway

```yaml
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
```

2. VirtualService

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
```

透過 CURL 驗證

```bash
$ curl -v -H "Host: istio-lab.cch.com" http://istio-lab.cch.com:9080/hello/info
* Host istio-lab.cch.com:9080 was resolved.
* IPv6: (none)
* IPv4: 192.168.153.132
*   Trying 192.168.153.132:9080...
* Connected to istio-lab.cch.com (192.168.153.132) port 9080
> GET /hello/info HTTP/1.1
> Host: istio-lab.cch.com
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< content-length: 124
< content-type: application/json;charset=UTF-8
< x-envoy-upstream-service-time: 1
< date: Sat, 26 Jul 2025 02:22:07 GMT
< server: istio-envoy
<
* Connection #0 to host istio-lab.cch.com left intact
{"ip":"10.42.3.4","hostname":"istio-helloworld-7cf98c8d9b-nd76f","timestamp":"2025-07-26T02:22:08.03432","version":"v0.0.1"}
```

整個流程會是 

```
curl (WSL2)
  ↓
VMware NAT (192.168.153.132:9080)
  ↓
k3d serverlb container (Docker)
  ↓
K8s Service: istio-ingressgateway (LoadBalancer)
  ↓
Pod: istio-ingressgateway (Envoy proxy)
  ↓
Gateway + VirtualService 路由規則判斷
  ↓
K8s Service: istio-helloworld (ClusterIP)
  ↓
Pod: istio-helloworld (Quarkus app)
```

### Istio Gateway

在 Istio 中，`networking.istio.io/v1` 下的 Gateway (閘道) 是一種關鍵的資源，用於管理服務網格的進出流量。它扮演著網格邊緣的獨立 Envoy 代理角色，使我們可以精確控制哪些流量被允許進入或離開您的服務網格。

以下是關於 Istio Gateway 的詳細解釋：

#### 1. Gateway 的定義與目的
Istio 的 Gateway 資源用於配置在網格邊緣運行的獨立 Envoy 代理，而非與服務工作負載一起運行的 Sidecar Envoy 代理。它的主要目的是：
1.   **管理網格的進出流量 (Ingress/Egress Traffic Management)**：Gateway 讓您能夠指定哪些流量可以進入或離開服務網格。例如，您可以配置一個 Ingress Gateway (入口閘道) 來處理所有進入網格的外部流量，或者配置一個 Egress Gateway (出口閘道) 來控制離開網格的流量。
2.   **利用 Istio 完整的流量路由功能**：與其他流量控制機制 (如 Kubernetes Ingress APIs) 不同，Istio Gateways 允許使用 Istio 完整的流量路由功能。這是因為 Istio 的 Gateway 資源僅用於配置第 4-6 層負載平衡屬性，例如要暴露的埠、TLS 設定等。應用層 (L7) 的流量路由則透過將常規的 Istio 虛擬服務 (Virtual Service) 繫結到 Gateway 來實現。這使得可以像管理 Istio 網格中的任何其他資料平面流量一樣，來管理 Gateway 流量。

### 2. Gateway 的配置
Gateway 的配置是透過 Kubernetes 自訂資源定義 (CRD) 來完成的，通常以 YAML 檔案形式指定。

**Gateway 配置範例**：
以下是一個外部 HTTPS 入口流量的 Gateway 配置範例：
```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: ext-host-gwy
spec:
  selector:
    app: my-gateway-controller
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    hosts:
    - ext-host.example.com
    tls:
      mode: SIMPLE
      credentialName: ext-host-cert
```
這個 Gateway 配置允許來自 `ext-host.example.com` 的 HTTPS 流量透過 443 埠進入網格，但它本身不指定任何流量路由。

**配置說明**：
1.  **`selector` 欄位**：選擇器用於指定 Gateway 配置將應用於哪些獨立的 Envoy 代理部署。在上述範例中，它會選擇具有 `app: my-gateway-controller` 標籤的代理。Istio 提供了一些預配置的 Gateway 代理部署，例如 `istio-ingressgateway` 和 `istio-egressgateway`，您可以將自己的 Gateway 配置應用於這些部署，或者部署和配置自己的 Gateway 代理。
2. **`servers` 欄位**：定義了 Gateway 監聽的埠、協定以及它將處理的主機。
    - `port`：指定埠號、名稱和協定 (例如 HTTPS)。
    - `hosts`：列出了 Gateway 將處理流量的虛擬服務主機名。這些主機名可以完全限定，也可以使用帶有通配符前綴的域名 (例如 `*.example.com`)。
    - `tls`：用於配置 TLS 設定，例如 `mode: SIMPLE` 表示啟用簡單 TLS，並透過 `credentialName` 指定 TLS 憑證的名稱。

### 3. Gateway 與虛擬服務 (Virtual Service) 的繫結
為了讓 Gateway 能夠按預期工作並指定流量路由，必須將 Gateway 綁訂到一個虛擬服務 (Virtual Service)。這是透過在虛擬服務的 `gateways` 欄位中引用 Gateway 的名稱來完成的。

**VirtualService 範例**：
```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: virtual-svc
spec:
  hosts:
  - ext-host.example.com
  gateways:
  - ext-host-gwy
  # ... 以下配置虛擬服務的路由規則，用於處理外部流量 ...
```
一旦綁定，虛擬服務就可以配置其路由規則，以處理來自 Gateway 的外部流量。

### 4. 預配置的 Gateway 部署
Istio 提供了預配置的 Gateway 代理部署，例如 `istio-ingressgateway` 和 `istio-egressgateway`。使用預設配置檔案時，只會部署 Ingress Gateway。也可以將自己的 Gateway 配置應用於這些預設部署，也可以部署和配置自己的 Gateway 代理。

### 5. 其他應用場景
除了最常用的入口流量管理，Gateway 還可以配置用於：
-   **出口流量管理 (Egress Gateway)**：提供一個專用的出口節點，用於離開網格的流量，這有助於限制哪些服務可以或應該訪問外部網路，或為出口流量添加安全控制。
-   **純內部代理**：也可以將 Gateway 配置為純粹的內部代理。

總結來說，Istio 的 Gateway 是一個強大的組件，它使您能夠在服務網格的邊緣實現精細的流量控制、安全傳輸和策略執行，並且與虛擬服務協同工作，共同實現靈活的流量管理。


### Istio Gateway 和 Kubernetes Ingress

Istio Gateway 與 Kubernetes Ingress 兩者都是用於管理叢集外部流量進入內部服務的機制，但它們在功能、設計理念及複雜度上存在顯著差異。Istio Gateway 提供了比標準 Kubernetes Ingress 更強大、更靈活且整合服務網格功能的流量管理能力。

#### Kubernetes Ingress

主要用於管理從叢集外部到叢集內部服務的 HTTP (或 HTTPS) 路由。它允許根據定義的規則將流量映射到不同的後端服務。

主要功能包括:

- 外部存取
  - Ingress 暴露出叢集外部的 HTTP 和 HTTPS 路由到叢集內的服務
- 負載平衡
  - 可以提供負載平衡功能
- SSL/TLS 終止
  - 支援在入口點終止 SSL/TLS
- 基於名稱的虛擬主機(name-based virtual hosting)
  - 允許將不同主機名稱的流量路由到同一 IP 位址上的不同服務
- Ingress controller
  - Ingress 本身只是一個資源定義，要使其運作必須有正在執行的 Ingress 控制器 (Ingress Controller)
  - Ingress controller 不是 Kubernetes 叢集自動啟動的控制器類型，需要選擇並設定一個適合叢集的需求。Kubernetes 專案支援並維護 AWS、GCE 和 NGINX 等 Ingress Controller，也有第三方專案提供額外的控制器，例如 Apache APISIX、Cilium、Contour (基於 Envoy)、HAProxy Ingress 等
- Ingress Class
  - 為了支援多個 Ingress 控制器，Ingress 使用 ingressClassName 欄位來指定應實作該 Ingress 的 IngressClass 資源

> Ingress API 目前處於凍結狀態 (frozen)，新的功能正被添加到 Gateway API 中

#### Istio Gateway 

Istio Gateway 是 Istio 服務網格的一個專用邊緣代理 (standalone Envoy proxy)，部署在網格的邊緣，用於管理進出網格的流量。與 Kubernetes Ingress 不同，Istio Gateway 資源本身主要用於配置第 4-6 層的負載平衡屬性，例如要暴露的埠、TLS 設定等。要實現應用層 (L7) 的流量路由，需要將 Istio Gateway 與 Istio 的 VirtualService (虛擬服務) 資源綁定使用。

主要功能包括：
-  流量進入/流出
  - Gateways 不僅主要用於管理進入網格的流量 (Ingress)，也可以配置為流出網格的流量 (Egress)，限制哪些服務可以或應該存取外部網路。
- 與 Istio 流量管理深度整合
  - Istio Gateways 可以使用 Istio 流量路由的全部功能和靈活性。透過與 VirtualService 結合，可為 Gateway 流量配置複雜的路由規則，就像管理網格內部的其他資料平面流量一樣。
- 分層配置
  - Gateway 處理 L4-L6 的配置 (例如埠、TLS)，而 L7 的路由邏輯則透過綁定 VirtualService 來定義。例如，透過 Gateway 配置 HTTPS 流量進入網格，然後在 VirtualService 中指定該流量的具體路由規則。
- 高階流量管理功能
  - 與 VirtualService 和 DestinationRule 結合後，Istio Gateway 可以實現許多 Kubernetes Ingress 無法直接提供的進階流量管理功能，例如：
    - A/B 測試和金絲雀部署 (Canary Rollouts)，透過基於權重或請求條件進行流量切分。
    -  故障注入 (Fault Injection)。
    - 超時 (Timeouts) 和重試 (Retries)。
    - 熔斷 (Circuit Breakers)。
    - 細粒度路由，根據 HTTP 標頭、URI 等條件路由流量。
- TLS 配置
  - Gateway 支援配置 Secret 來包含 TLS 私鑰和證書，以便在入口點進行 TLS 終止。Istio 假設 TLS 終止發生在入口點，流向服務的流量是純文字的。
- 基於 Envoy
  - Istio Gateway 是基於 Envoy 代理實現的。Envoy 是一個高性能的服務代理，也是 Istio 流量管理的核心組件。

| 特性           | Kubernetes Ingress                                         | Istio Gateway (結合 VirtualService)                                                                                                    |
| :------------- | :--------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **定義類型**   | Kubernetes API 物件                                        | Istio 自定義資源 (Custom Resource Definition, CRD)                                                                                     |
| **設計理念**   | 主要用於 L7 (HTTP/HTTPS) 流量的外部存取、負載平衡與 SSL 終止 | 作為服務網格的統一 L4-L6 流量入口/出口點，L7 路由功能透過綁定 `VirtualService` 實現                                           |
| **所需組件**   | 需要獨立的 Ingress Controller 來實現其功能         | 自身就是一個基於 Envoy 的獨立代理，由 Istio 控制平面 (`istiod`) 管理和配置                                                |
| **流量層級**   | L7 (HTTP/HTTPS) 協定為主                            | Gateway 本身處理 L4-L6，L7 則透過 `VirtualService` 實現。可處理 HTTP/HTTPS、TCP、TLS 等多種協定                         |
| **路由複雜度** | 較為基礎，基於主機名、路徑等簡單規則               | 極為豐富和細粒度，支援基於請求標頭、URI、權重、時間、用戶等條件的流量切分                                 |
| **進階功能**   | 負載平衡演算法（由控制器決定），通常不直接支援   | 支援多種負載平衡演算法 (如加權、隨機、輪詢、一致性雜湊)。提供超時、重試、熔斷、故障注入、流量鏡像等高級功能 |
| **安全整合**   | 主要提供 SSL/TLS 終止。安全性功能依賴 Ingress Controller 的實現 | 提供強大的相互 TLS (mTLS) 驗證、身份驗證 (JWT) 和細粒度授權策略                                              |
| **遙測能力**   | 遙測數據收集能力通常由 Ingress Controller 提供，相對有限 | 統一收集服務網格內外流量的詳細指標 (Metrics)、分散式追蹤 (Distributed Traces) 和存取日誌 (Access Logs)     |
| **出站流量**   | 主要處理入站流量，通常不管理出站流量                 | 可同時管理入站 (Ingress) 和出站 (Egress) 流量                                                                            |
| **發展趨勢**   | API 功能已凍結 (frozen)，新功能轉向 Gateway API        | 積極發展中，並整合如 WebAssembly 擴展等新技術                                                                            |
| **複雜度**     | 配置相對簡單，入門較快                                     | 配置相對複雜，需要結合多個 Istio 資源理解其協同工作機制                                                                            |

### Istio virtualService 和 Kubernetes Service

#### Kubernetes Service
Kubernetes Service (服務) 是一個核心的 Kubernetes 資源，旨在為在叢集中運作的應用程式提供穩定的網路端點。由於 Kubernetes Pod 是短暫且不穩定的 (Pod 可能隨時被建立或銷毀，且其 IP 位址會動態分配)，Service 抽象層解決了前端服務如何找到並追蹤這些動態變化的後端 Pods 的問題。

- 抽象化 Pods
  - Service 將一組 Pods 抽象化為一個邏輯上的服務集合，並為其提供一個穩定的 IP 位址 (叢集 IP) 和 DNS 名稱。客戶端應用程式透過這個穩定的端點來存取後端 Pods，而無需關心底層 Pods 的 IP 變動。
- 服務發現
  - Service 支援兩種主要服務發現模式：環境變數和 DNS。在叢集內，Pods 可以透過 Service 的名稱來解析其 IP 位址。
- 基本負載平衡
 - Service 預設提供基本的第 4 層 (L4) 負載平衡能力，將流量均勻地分配到與其選擇器匹配的健康 Pods 上，例如使用最少請求 (least requests) 負載平衡模型。
- 服務類型
 - ClusterIP：這是預設類型，將服務暴露在叢集內部 IP 上，只能從叢集內部訪問。
 - NodePort：在每個節點的 IP 上透過靜態埠暴露服務，允許從叢集外部訪問。
 - LoadBalancer：在支援外部負載平衡器的雲端供應商上，此類型會為服務配置一個外部負載平衡器，將服務暴露到外部網路。
 - ExternalName：將服務映射到 DNS 名稱，而非 Pods，它會建立一個 CNAME 記錄。
- 支援協定
  - 預設支援 TCP 協定，但也支援其他協定，如 UDP
- 與 Ingress 的關係
  - Ingress 資源可以提供 HTTP 和 HTTPS 路由，將叢集外部的流量路由到叢集內部的 Service

#### Istio VirtualService
Istio VirtualService (虛擬服務) 是 Istio 服務網格中流量路由功能的關鍵組成部分。它在 Kubernetes Service 提供的基本連線和發現功能之上，提供了更強大、更細粒度的第 7 層 (L7) 流量控制能力。

- 解耦客戶端與後端
  - VirtualService 包含一套路由規則，這些規則會依序評估，讓 Istio 能夠將每個傳入請求匹配到網格內特定的真實目的地。這些規則可以基於多種 L7 屬性進行匹配，例如：
    ◦ HTTP 標頭 (Headers)：根據請求中的 HTTP 標頭值進行路由。
    ◦ URI 路徑 (Paths)：根據請求的 URI 路徑前綴、精確匹配或正規表達式進行路由。
    ◦ 權重 (Weight)：將流量按百分比分配到不同版本的服務，這對於 A/B 測試和金絲雀部署 (canary rollouts) 非常有用。
-  流量管理功能
  - 除了基礎路由，VirtualService 還能配置多種網路彈性功能
    - 超時 (Timeouts)：設定請求在超時前等待回覆的最長時間。
    - 重試 (Retries)：設定請求在失敗後的最大重試次數。
    - 故障注入 (Fault Injection)：在應用程式層注入故障 (如延遲或中止請求)，以測試應用程式的彈性。
    - 流量鏡像 (Traffic Mirroring)：將一部分流量鏡像到另一個服務，常用於測試新版本。
- 與 DestinationRule 協同工作
  - VirtualService 通常與 DestinationRule (目的地規則) 配合使用
  - DestinationRule 用於定義服務的子集 (例如，按版本分組) 以及對這些子集的流量策略，例如負載平衡模型 (隨機、加權、輪循、一致性雜湊)、TLS 安全模式或斷路器設定。
- 與 Gateway 協同工作
  - VirtualService 可以綁定到 Gateway 資源，從而控制進入或離開服務網格的流量。這使得 Istio 的流量路由能力能夠應用於網格邊緣。
- 基於 Envoy 代理
  - VirtualService 的所有流量控制能力都依賴於 Envoy 代理，這些代理作為邊車 (sidecar) 或節點級別的代理（在 Ambient 模式下）部署，並攔截服務之間的所有流量。


下表總結了 Kubernetes `Service` 和 Istio `VirtualService` 之間的核心差異和用途：

| 特性           | Kubernetes Service                               | Istio VirtualService                               |
| :------------- | :----------------------------------------------- | :------------------------------------------------- |
| **功能層級**   | 第 4 層 (L4) 網路抽象 (TCP/UDP)             | 第 7 層 (L7) 應用層抽象 (HTTP/HTTPS/gRPC)    |
| **主要用途**   | 提供穩定的服務發現與基礎負載平衡      | 進階流量路由、微服務流量管理、彈性增強 |
| **抽象目標**   | 一組動態變化的 Pods                   | 虛擬的、可按內容路由的服務目的地       |
| **路由方式**   | 基於 IP 和 Port，預設簡單的負載平衡 (如 Least Requests) | 基於 HTTP 標頭、URI、Path、權重、來源等複雜規則 |
| **依賴關係**   | Kubernetes 核心功能，獨立運作             | 依賴 Istio 服務網格及其 Envoy 代理      |
| **配置資源**   | `Service` API 物件 (Kind: Service)         | `VirtualService` 自定義資源 (CRD)          |
| **進階功能**   | 無內建，需藉助 Ingress 或 LoadBalancer | 流量分割、超時、重試、斷路器、故障注入、流量鏡像等 |
| **典型場景**   | 內部服務通信、基礎服務暴露                   | A/B 測試、金絲雀部署、藍綠部署、多版本服務路由、API 閘道 |
| **是否必須**   | 在 Kubernetes 叢集中，通常是必要的         | 僅在需要進階流量管理和服務網格功能時使用 |
| **底層實現**   | `kube-proxy` 實現虛擬 IP 和轉發       | Envoy 代理                     |

1.  **功能層級的根本差異**：
    *   **Kubernetes `Service`** 專注於網路的 L4 層，也就是 TCP 和 UDP 流量。它提供的是一個穩定的網路地址和埠，讓應用程式可以連接到後端 Pods，而無需知道 Pods 的具體網路細節。它不關心應用層的內容，如 HTTP 方法、路徑或請求頭。
    *   **Istio `VirtualService`** 則將控制提升到 L7 應用層。這意味著它能夠理解 HTTP、HTTPS 和 gRPC 等協議，並根據這些協議的具體內容（例如，URL 路徑 `/foo`、HTTP Header `User-Agent`、甚至請求中 JWT 的聲明）來制定複雜的路由決策。這種能力使得 Istio 能夠執行 Kubernetes `Service` 無法提供的精確流量控制。

2.  **解決問題的範圍**：
    *   **`Service`** 主要解決的是**服務發現**和**基礎負載平衡**問題。在 Pods 頻繁變化的環境中，它提供了一個靜態的入口點，確保客戶端總能找到其所需服務的可用實例。它主要關注「如何找到服務」和「如何將流量分散給服務的多個實例」。
    *   **`VirtualService`** 解決的是更複雜的**流量管理和微服務治理**問題。它不僅限於將流量導向服務，還可以定義流量「如何流向服務」、「如何處理請求失敗」以及「如何測試新功能」。它關注的是「如何控制流量的行為」，例如實現逐步部署新版本、執行 A/B 測試、增強服務彈性。

3.  **依賴關係與擴展性**：
    *   **`Service`** 是 Kubernetes 內建的、獨立的核心元件。它是任何 Kubernetes 叢集的基本組成部分，無需額外安裝。
    *   **`VirtualService`** 是 Istio 服務網格的自定義資源定義 (CRD)。這表示它不是 Kubernetes 的原生功能，而是 Istio 服務網格部署後提供的擴展能力。因此，要使用 `VirtualService`，您的 Kubernetes 叢集必須先部署並運行 Istio。`VirtualService` 實際上是建立在 `Service` 之上的，它不能獨立存在於沒有 `Service` 的叢集上。

4.  **配置粒度與功能集**：
    *   **`Service`** 的配置相對簡單，主要定義 Pod 選擇器、埠映射和服務類型。它對於流量控制的粒度僅限於將流量分發給所有後端 Pods。
    *   **`VirtualService`** 提供了極致的配置粒度。透過路由規則，您可以指定精確的匹配條件（如 HTTP 方法、URI 路徑、來源 IP、甚至自定義請求標頭）和細緻的流量操作（如 URL 重寫、標頭操作）。此外，它還能設定各種網路彈性模式，如超時、重試和斷路器，這些都是 `Service` 無法直接提供的。

5.  **核心元件的協同**：
    *   Kubernetes `Service` 透過 `kube-proxy` 組件來管理其虛擬 IP 位址和後端 Pods 之間的流量轉發。
    *   Istio `VirtualService` 的實際流量攔截和處理是由部署在每個服務 Pod 旁邊或節點上的 Envoy 代理完成的。Istio 的控制平面（`istiod`）負責解析 `VirtualService` 和 `DestinationRule` 等配置，並將這些規則轉換為 Envoy 代理可理解的配置，再動態下發給 Envoy。

## Helloworld service
此範例定義了 helloworld 服務，呼叫 API 時會傳回其版本和和 POD 資訊，可將其用作測試服務。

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

### Istio virtualService 和 Kubernetes Service
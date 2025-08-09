Istio 的故障處理概念是其流量管理功能的重要組成部分，旨在增強應用程式的彈性並確保服務的可靠性。這些功能透過部署在服務旁邊的 Envoy 代理透明地運作，無需修改應用程式程式碼即可提供強大的故障復原和錯誤注入機制。

**Istio 故障處理概念**

1. 逾時 (Timeouts)
    - 概念：逾時是指 Envoy 代理在等待特定服務回覆時應等待的最長時間。這有助於確保服務不會無限期地等待回應，並使呼叫在可預測的時間範圍內成功或失敗。
    - 運作方式：Istio 的預設 HTTP 請求逾時功能預設為關閉。您可以透過虛擬服務 (Virtual Service) 資源在每個服務的基礎上動態調整逾時設定，而無需更改服務程式碼。

2. 重試 (Retries)
    - 概念：重試設定指定了在初始呼叫失敗時，Envoy 代理嘗試連接服務的最大次數。
    - 運作方式：重試可以透過確保呼叫不會因暫時性問題（例如暫時過載的服務或網路）而永久失敗，從而提高服務可用性和應用程式效能。Istio 會自動確定重試之間的間隔（25 毫秒或更長），以防止被呼叫的服務被請求淹沒。HTTP 請求的預設重試行為是在傳回錯誤之前重試兩次。設定上可以透過虛擬服務設定每個服務的重試次數，甚至為每次重試設定逾時。

3. 熔斷 (Circuit Breakers)
   - 概念：熔斷是 Istio 用於建立彈性微服務應用程式的另一種機制。它允許您為服務內的個別主機設定呼叫限制，例如同時連接數或呼叫此主機失敗的次數。
   - 運作方式：一旦達到這些限制，熔斷器就會「跳閘」，停止與該主機的進一步連接。使用熔斷模式可以實現快速失敗，而不是讓客戶端嘗試連接過載或失敗的主機。由於熔斷應用於負載平衡池中的「真實」網格目的地，因此可以在目標規則 (Destination Rule) 中配置熔斷閾值，這些設定適用於服務中的每個獨立主機。

4. 錯誤注入 (Fault Injection)
    - 概念：錯誤注入是一種測試方法，它將錯誤引入系統，以確保系統能夠承受並從錯誤條件中恢復。這特別有用，用於確保您的故障復原策略不會不相容或過於嚴格，從而可能導致關鍵服務不可用。
    - 運作方式：Istio 允許您在應用程式層注入錯誤，而不是在網路層注入錯誤（例如延遲封包或終止 Pods）。這允許您注入更相關的故障，例如 HTTP 錯誤碼，以獲得更相關的結果。
    - 類型：
        - 延遲 (Delays)：模仿網路延遲增加或上游服務過載的時序故障。
        - 中止 (Aborts)：模仿上游服務中的崩潰故障，通常以 HTTP 錯誤碼或 TCP 連接失敗的形式出現。

>目前的 Istio 版本中，fault (故障注入) 配置不能與同一 VirtualService 上的 retry 或 timeout 配置結合使用

## retries 
以下為錯誤重試範例

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: callme-service-route
spec:
  hosts:
    - istio-lab.cch.com
  gateways:
  - product-order-gateway
  http:
  - match:
    - uri:
        prefix: /callme
    route:
    - destination:
        host: product.default.svc.cluster.local
        subset: v2
      weight: 80
    - destination:
        host: product.default.svc.cluster.local
        subset: v1
      weight: 20
    retries:
      attempts: 3
      perTryTimeout: 1s
      retryOn: 5xx
    timeout: 3s
```


retries 欄位定義了如果初始呼叫失敗，Envoy 代理嘗試連接到服務的最大次數。重試功能可以透過確保呼叫不會因為暫時性問題（例如暫時過載的服務或網路問題）而永久失敗來增強服務的可用性和應用程式效能。

1. attempts:
   - 如果對 product.default.svc.cluster.local 的初始請求失敗，Envoy 代理將最多嘗試 3 次重試。Istio 的預設重試行為是重試兩次。
   - 重試有助於確保服務調用不會因為暫時性問題（例如暫時過載的服務或網路問題）而永久失敗。
   - Envoy 會自動確定兩次重試之間的間隔（至少 25ms），以防止被呼叫服務因過多的請求而崩潰。

上面範例，一次請求最多可能會有 1 次初始嘗試 + 3 次重試，總共 4 次嘗試。

2. perTryTimeout:
   - 這定義了每次重試嘗試的逾時時間為 1 秒。也就是說，對於每一次嘗試（包括初始嘗試和每次重試），Envoy 都會等待目標服務在 1 秒內回應。如果超過此時間沒有回應，該次嘗試將被視為失敗。
   - 通過設置每次重試的逾時時間，可以進一步微調重試行為，避免單次重試嘗試花費過長時間。

3. retryOn:
   - 僅當目標服務返回 HTTP 5xx 錯誤碼時，才執行重試。

4. timeout

這表示對於通過此 `VirtualService` 路由的 HTTP 請求，`Envoy` 代理將會等待最多 3 秒的時間來接收目標服務 `product.default.svc.cluster.local` 的回應。如果在此時間內沒有收到回應，Envoy 將會終止該請求，並通常向調用方返回錯誤（例如 HTTP 504 Gateway Timeout）。
詳細解釋：
• 預設行為：Istio 中的 Envoy 代理對 HTTP 請求的預設逾時是禁用的。這表示*如果沒有明確設定 timeout，請求可能會無限期地等待回應*。
• 用途：
    ◦ 防止無限期等待：確保如果後端服務沒有回應，請求不會一直掛起，從而避免資源耗盡。
    ◦ 可預測的延遲：有助於確保應用程式的整體回應時間在可接受的範圍內。
    ◦ 動態配置：timeout 可以透過 VirtualService 動態調整，而無需修改服務程式碼。

> timeout 的值必須大於或等於 1 毫秒 (1ms)，支援的格式包括 1h (小時)、1m (分鐘)、1s (秒)、1ms (毫秒)。

### Testing

提高日誌記錄等級。這樣可以更詳細知道  istio 日誌記錄。透過這個功能，Envoy proxy 會將所有傳入請求和傳出回應的存取日誌列印到標準輸出。分析這些日誌項目，對於偵測重試行為尤其有幫助。

```bash
istioctl manifest apply --set profile=default --set meshConfig.accessLogFile="/dev/stdout"
```

驗證是否配置

```bash
kubectl get configmap istio -n istio-system -o yaml | grep accessLogFile
```

透過 CURL 執行

```bash
$ curl -v -H "Host: istio-lab.cch.com" http://istio-lab.cch.com:9080/callme/ping-with-random-error
```

istio proxy 日誌

```bash
$ kubectl logs -f product-7dc964fd7c-vx4mv -c istio-proxy
[2025-07-29T08:04:07.723Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 0 0 "10.42.1.0" "curl/8.5.0" "82f74788-edd0-46c3-8bac-027d01d25967" "istio-lab.cch.com" "10.42.1.8:8080" inbound|8080|| 127.0.0.6:32819 10.42.1.8:8080 10.42.1.0:0 - default
[2025-07-29T08:04:12.878Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 0 0 "10.42.2.0" "curl/8.5.0" "c50abe4f-ca48-4d8c-aabd-15a72793cc2d" "istio-lab.cch.com" "10.42.1.8:8080" inbound|8080|| 127.0.0.6:32819 10.42.1.8:8080 10.42.2.0:0 - default
[2025-07-29T08:04:16.862Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 0 1 0 "10.42.0.1" "curl/8.5.0" "30683cae-453e-46e5-a96e-678fd120bee3" "istio-lab.cch.com" "10.42.1.8:8080" inbound|8080|| 127.0.0.6:32819 10.42.1.8:8080 10.42.0.1:0 - default
[2025-07-29T08:04:16.882Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 0 0 "10.42.0.1" "curl/8.5.0" "30683cae-453e-46e5-a96e-678fd120bee3" "istio-lab.cch.com" "10.42.1.8:8080" inbound|8080|| 127.0.0.6:32819 10.42.1.8:8080 10.42.0.1:0 - default
```

1. 第三條日誌
- 時間戳記: 08:04:16.862Z
- HTTP 狀態碼: 500
- 請求 ID: 30683cae-453e-46e5-a96e-678fd120bee3

這個請求收到了 500 Internal Server Error 的回應。根據 retryOn: 5xx 的設定，Envoy 代理會將此視為一個可重試的錯誤，並應觸發重試機制。日誌中的 0 0 1 0 部分通常表示回應的位元組數和請求持續時間 (例如 1 毫秒)，這表明上游服務很快就返回了 500 錯誤，並沒有達到 `perTryTimeout: 1s` 的閾值，這也是符合預期的。

2. 第四條日誌

- 時間戳記: 08:04:16.882Z
- HTTP 狀態碼: 200
- 請求 ID: 30683cae-453e-46e5-a96e-678fd120bee3

最重要的是，這個日誌條目與前一個（日誌條目 3）共享相同的 請求 ID (30683cae-453e-46e5-a96e-678fd120bee3)。這強烈表明它是在上一個 500 錯誤之後，Envoy 自動進行的重試嘗試，並且這次重試成功地收到了 200 OK 的回應。從 500 回應 (08:04:16.862Z) 到 200 回應 (08:04:16.882Z) 的時間差僅為 20 毫秒。這雖然比 Istio 預設的重試間隔 (25ms+) 略快，但在實際執行中是可能發生的，並且它完全在 `perTryTimeout: 1s` 和總體 `timeout: 3s` 的限制範圍內。這表明重試機制正常運作。


## Istio circuit breaker

在 Istio 中，`trafficPolicy` 和 Circuit Breaker（熔斷器）之間存在著直接且包含的關係。

### Istio 中 trafficPolicy
`trafficPolicy` 是一個在 `DestinationRule` 中定義的關鍵欄位。它用於定義服務在路由發生後所應用的流量策略。這些策略適用於流量的目的地，無論是整個服務還是其特定的子集 (subset)。

`trafficPolicy` 可以配置多種行為，包括：
• 負載平衡 (Load Balancing)：定義請求如何分發到服務的多個實例。Istio 預設使用 Least Request（最少請求）負載平衡，但也支持 Round Robin（輪詢）、Random（隨機）、Weighted（加權）和 Consistent Hash（一致性哈希）等多種演算法。
• 連接池大小 (Connection Pool Size)：管理與上游服務的連接數量。
• 異常點偵測 (Outlier Detection)：偵測並驅逐負載平衡池中不健康的後端實例。
• TLS 設定 (TLS Settings)：控制與上游服務連接的 TLS 相關設定。

trafficPolicy 可以應用於整個*目的地服務*，也可以針對服務的*特定版本*（子集）進行覆寫，甚至可以針對特定*端口*進行自定義。

### Circuit Breaker（熔斷器）是什麼

Circuit Breaker 是一種用於建立彈性微服務應用程式的有用機制。它的目的是透過設定對服務中個別主機的呼叫限制，例如併發連接數或呼叫失敗次數，來防止單一服務故障擴散到整個系統。一旦達到這些限制，熔斷器就會「跳閘」(trips)，停止進一步的連接到該不健康或過載的主機。這種模式可以實現快速失敗，而不是讓客戶端持續嘗試連接到過載或故障的主機。

### Istio 與 Circuit Breaker 的關係

Circuit Breaker 的配置是 `DestinationRule` 中 `trafficPolicy` 的一部分。 在 Istio 中，您透過 trafficPolicy 的兩個主要子欄位來配置 Circuit Breaker：
1. connectionPool  設定
connectionPool 允許您設定對上游主機的連接池限制。這些設定適用於上游服務中的每個獨立主機。它包括針對 TCP 和 HTTP 連接的限制。
• TCP 層級限制：
    - maxConnections: 針對 TCP 連接的最大數量。例如，您可以設定一個 Redis 服務的最大連接數為 100。當達到此限制時，新的連接將會被阻止。
    - connectTimeout: TCP 連接逾時時間。
• HTTP 層級限制：
    - http1MaxPendingRequests: HTTP/1.1 連接池中排隊等待的請求最大數量。
    - http2MaxRequests: 到達目的地的最大活動請求數。
    - maxRequestsPerConnection: 每個連接到後端的最大請求數。
    - maxRetries: 同一時間內可以對集群中的所有主機進行的最大重試次數。

當這些 connectionPool 中定義的限制被達到時，Envoy 代理就會觸發熔斷，阻止對該主機的進一步呼叫，直到該主機恢復正常。

2. outlierDetection 

`outlierDetection` 是 Circuit Breaker 的另一種實現。它會追蹤上游服務中每個獨立主機的狀態，並根據預定義的條件將不健康的主機從負載平衡池中「驅逐」出去。
- HTTP：對於 HTTP 服務，如果主機持續返回 5xx 錯誤（例如 502, 503, 504 錯誤碼），它會被驅逐一段預設的時間。
- TCP：對於 TCP 服務，連接逾時或連接失敗也算作錯誤指標。

常見的 `outlierDetection` 設定包括：
• consecutive5xxErrors: 在主機被驅逐前，連續出現的 5xx 錯誤次數。
• interval: 異常點偵測掃描分析的時間間隔。
• baseEjectionTime: 最短驅逐持續時間。主機被驅逐的時間等於此持續時間與該主機被驅逐次數的乘積。
• maxEjectionPercent: 負載平衡池中可被驅逐的最大主機百分比。

DestinationRule 的範例配置如下:

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: callme-service-destination
spec:
  host: "product.default.svc.cluster.local"
  subsets:
    - name: v1
      labels:
        version: v0.0.1
    - name: v2
      labels:
        version: v0.0.2
  trafficPolicy:
    tls:
      mode: DISABLE
    connectionPool:
      http:
        #  這個參數限制了在等待可用的連接池連線時，可以排隊的最大 HTTP/1.1 (以及 HTTP/2) 請求數量
        http1MaxPendingRequests: 1
        #  設定為 1 表示每個 HTTP 連線在處理一個請求後就會被關閉並重新建立，這會增加連線建立的開銷，但可以確保連線在每次請求後都重新開始，有助於均衡負載和避免某些長連接可能導致的問題。
        maxRequestsPerConnection: 1
        # 將其設定為 0 表示停用所有自動重試。如果初始呼叫失敗，Istio 將不會嘗試重新連線到服務。這意味著應用程式必須自行處理任何瞬時的服務或網路故障。 Istio 的預設重試行為是重試兩次，而這裡的設定覆寫了這個預設。
        maxRetries: 0
    outlierDetection:
      # 如果 product.default.svc.cluster.local 的任一實例連續返回 3 個 5xx 錯誤碼 (例如 502, 503, 504)，該實例將被視為不健康並從負載平衡池中剔除。
      consecutive5xxErrors: 3
      # 每 30 秒，Istio 將檢查上游服務中的主機，以評估其健康狀況並決定是否需要剔除或重新啟用它們。
      interval: 30s
      # 如果某個實例被剔除，它將至少被剔除 1 分鐘。如果同一個實例再次被剔除，其剔除時間將會增加 (例如，第二次剔除為 2 分鐘，第三次為 3 分鐘，以此類推)。
      baseEjectionTime: 1m
      # 設定為 100 表示在極端情況下，所有 product.default.svc.cluster.local 的實例都可能被剔除。這會讓服務完全不可用，直到有健康實例恢復。通常，較低的百分比（如預設的 10%）會更保守，以確保服務在部分故障時仍能保持一定程度的可用性。
      maxEjectionPercent: 100
```


### 結論

`trafficPolicy` 是一個涵蓋廣泛流量管理策略的配置容器，而 Circuit Breaker（熔斷器）是其中一個重要的彈性功能，它透過 `connectionPool` 和 `outlierDetection` 這兩個子設定在 `DestinationRule` 的 `trafficPolicy` 欄位下進行配置。透過這種方式，Istio 讓您能夠在服務網格層面，而不是在應用程式代碼中，實現精細的流量控制和故障恢復機制。


##  Testing

1. 檢查 ingressgateway 配置

```bash
$ istioctl proxy-config routes istio-ingressgateway-557c5d6745-psqv8 -n istio-system
NAME          VHOST NAME               DOMAINS               MATCH                  VIRTUAL SERVICE
http.8080     istio-lab.cch.com:80     istio-lab.cch.com     /callme*               callme-service-route.default
http.8080     istio-lab.cch.com:80     istio-lab.cch.com     /caller*               callme-service-route.default
http.8080     istio-lab.cch.com:80     istio-lab.cch.com     /caller*               caller-service-route.default
              backend                  *                     /healthz/ready*        
              backend                  *                     /stats/prometheus*  
```

2. 檢查 proxy 配置

```bash
$ istioctl proxy-config listeners order-85b958b6b6-vbxwj  -n default
ADDRESSES     PORT  MATCH                                                                                           DESTINATION
10.43.0.10    53    ALL                                                                                             Cluster: outbound|53||kube-dns.kube-system.svc.cluster.local
0.0.0.0       80    Trans: raw_buffer; App: http/1.1,h2c                                                            Route: 80
0.0.0.0       80    ALL                                                                                             PassthroughCluster
10.43.0.1     443   ALL                                                                                             Cluster: outbound|443||kubernetes.default.svc.cluster.local
10.43.232.140 443   ALL                                                                                             Cluster: outbound|443||istio-ingressgateway.istio-system.svc.cluster.local
10.43.3.28    443   ALL                                                                                             Cluster: outbound|443||istiod.istio-system.svc.cluster.local
10.43.0.10    9153  Trans: raw_buffer; App: http/1.1,h2c                                                            Route: kube-dns.kube-system.svc.cluster.local:9153
10.43.0.10    9153  ALL                                                                                             Cluster: outbound|9153||kube-dns.kube-system.svc.cluster.local
0.0.0.0       15001 ALL                                                                                             PassthroughCluster
0.0.0.0       15001 Addr: *:15001                                                                                   Non-HTTP/Non-TCP
0.0.0.0       15006 Addr: *:15006                                                                                   Non-HTTP/Non-TCP
0.0.0.0       15006 Trans: tls; App: istio-http/1.0,istio-http/1.1,istio-h2                                         InboundPassthroughCluster
0.0.0.0       15006 Trans: raw_buffer; App: http/1.1,h2c                                                            InboundPassthroughCluster
0.0.0.0       15006 Trans: tls; App: TCP TLS                                                                        InboundPassthroughCluster
0.0.0.0       15006 Trans: raw_buffer                                                                               InboundPassthroughCluster
0.0.0.0       15006 Trans: tls                                                                                      InboundPassthroughCluster
0.0.0.0       15006 Trans: tls; App: istio,istio-peer-exchange,istio-http/1.0,istio-http/1.1,istio-h2; Addr: *:8080 Cluster: inbound|8080||
0.0.0.0       15006 Trans: raw_buffer; Addr: *:8080                                                                 Cluster: inbound|8080||
0.0.0.0       15010 Trans: raw_buffer; App: http/1.1,h2c                                                            Route: 15010
0.0.0.0       15010 ALL                                                                                             PassthroughCluster
10.43.3.28    15012 ALL                                                                                             Cluster: outbound|15012||istiod.istio-system.svc.cluster.local
0.0.0.0       15014 Trans: raw_buffer; App: http/1.1,h2c                                                            Route: 15014
0.0.0.0       15014 ALL                                                                                             PassthroughCluster
0.0.0.0       15021 ALL                                                                                             Inline Route: /healthz/ready*
10.43.232.140 15021 Trans: raw_buffer; App: http/1.1,h2c                                                            Route: istio-ingressgateway.istio-system.svc.cluster.local:15021
10.43.232.140 15021 ALL                                                                                             Cluster: outbound|15021||istio-ingressgateway.istio-system.svc.cluster.local
0.0.0.0       15090 ALL                                                                                             Inline Route: /stats/prometheus*
```

3. 擴展實例以實現 Pools

```bash
$  kubectl scale --replicas=2 deployment/product-v2
deployment.apps/product-v2 scaled
$ kubectl get pods
NAME                          READY   STATUS    RESTARTS   AGE
order-85b958b6b6-vbxwj        2/2     Running   0          69m
product-7dc964fd7c-vx4mv      2/2     Running   0          2d18h
product-v2-559478459c-gdqff   2/2     Running   0          3d21h
product-v2-559478459c-tb8c9   2/2     Running   0          28s
```

4. 使用 fortio 驗證
```bash
$ docker run --add-host=istio-lab.cch.com:192.168.153.132  -p 8080:8080 -p 8079:8079 fortio/fortio server
```

5. 使用 2 個併發連接(-c 2) 和發送 20 個請求

```bash
$ docker exec busy_jackson fortio load -c 2 -qps 0 -n 20 -loglevel Warning http://istio-lab.cch.com:9080/caller/ping-callme-random-error
{"ts":1754745105.899435,"level":"info","r":1,"file":"logger.go","line":298,"msg":"Log level is now 3 Warning (was 2 Info)"}
Fortio 1.71.0 running at 0 queries per second, 32->32 procs, for 20 calls: http://istio-lab.cch.com:9080/caller/ping-callme-random-error
Starting at max qps with 2 thread(s) [gomax 32] for exactly 20 calls (10 per thread + 0)
{"ts":1754745105.909849,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.918085,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.921470,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.923659,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.925914,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.927506,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.929585,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.931023,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.933499,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.934970,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.938638,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.940688,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.942354,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.944579,"level":"warn","r":5,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":1,"run":0}
{"ts":1754745105.945426,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
{"ts":1754745105.948942,"level":"warn","r":98,"file":"http_client.go","line":1155,"msg":"Non ok http code","code":500,"status":"HTTP/1.1 500","thread":0,"run":0}
Ended after 48.633521ms : 20 calls. qps=411.24
...

IP addresses distribution:
192.168.153.132:9080: 17
Code 200 : 4 (20.0 %)
Code 500 : 16 (80.0 %)
Response Header Sizes : count 20 avg 35.6 +/- 71.2 min 0 max 178 sum 712
Response Body/Total Sizes : count 20 avg 293.25 +/- 46.5 min 270 max 387 sum 5865
All done 20 calls (plus 0 warmup) 4.790 ms avg, 411.2 qps
```

6. 查看 Log

```bash
$ kubectl logs -f product-v2-559478459c-2956h -c istio-proxy
[2025-08-09T13:06:39.126Z] "GET /callme/ping-with-random-error HTTP/1.1" 503 URX,UF upstream_reset_before_response_started{remote_connection_failure|delayed_connect_error:_Connection_refused} - "delayed_connect_error:_Connection_refused" 0 190 25 - "10.42.3.0" "Quarkus REST Client" "9c246e7b-4616-4429-a016-9c0aa5755e1f" "istio-lab.cch.com:9080" "10.42.0.7:9000" inbound|9000|| - 10.42.0.7:9000 10.42.3.0:0 - default
[2025-08-09T13:06:39.271Z] "GET /callme/ping-with-random-error HTTP/1.1" 503 URX,UF upstream_reset_before_response_started{remote_connection_failure|delayed_connect_error:_Connection_refused} - "delayed_connect_error:_Connection_refused" 0 190 56 - "10.42.2.0" "Quarkus REST Client" "8586738a-779e-4251-8435-1644985294af" "istio-lab.cch.com:9080" "10.42.0.7:9000" inbound|9000|| - 10.42.0.7:9000 10.42.2.0:0 - default
[2025-08-09T13:06:43.908Z] "GET /callme/ping-with-random-error HTTP/1.1" 503 UO upstream_reset_before_response_started{overflow} - "-" 0 104 24 - "10.42.3.0" "Quarkus REST Client" "cb4012b9-77c5-47b5-b14c-bea14231d1ff" "istio-lab.cch.com:9080" "-" inbound|9000|| - 10.42.0.7:9000 10.42.3.0:0 - default
[2025-08-09T13:06:43.918Z] "GET /callme/ping-with-random-error HTTP/1.1" 503 URX,UF upstream_reset_before_response_started{remote_connection_failure|delayed_connect_error:_Connection_refused} - "delayed_connect_error:_Connection_refused" 0 190 56 - "10.42.2.0" "Quarkus REST Client" "3c91aaba-7cac-4587-bcd8-1aecb356cb5b" "istio-lab.cch.com:9080" "10.42.0.7:9000" inbound|9000|| - 10.42.0.7:9000 10.42.2.0:0 - default
[2025-08-09T13:06:44.006Z] "GET /callme/ping-with-random-error HTTP/1.1" 503 URX,UF upstream_reset_before_response_started{remote_connection_failure|delayed_connect_error:_Connection_refused} - "delayed_connect_error:_Connection_refused" 0 190 8 - "10.42.3.0" "Quarkus REST Client" "65e46dd1-ac0c-4962-ada2-fa91605ba8d6" "istio-lab.cch.com:9080" "10.42.0.7:9000" inbound|9000|| - 10.42.0.7:9000 10.42.3.0:0 - default
[2025-08-09T13:09:16.423Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 1 1 "10.42.0.1" "Quarkus REST Client" "a885de0b-c396-45d7-a332-7032eb5dab3a" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:41219 10.42.0.7:8080 10.42.0.1:0 - default
[2025-08-09T13:09:16.429Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 32 1 0 "10.42.0.1" "Quarkus REST Client" "3c9311d4-5462-41b5-a0ff-58bac03d71c8" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:38693 10.42.0.7:8080 10.42.0.1:0 - default
[2025-08-09T13:09:16.443Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 32 0 0 "10.42.0.1" "Quarkus REST Client" "4925cda2-5d56-400c-aba4-c7db6f930b99" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:59421 10.42.0.7:8080 10.42.0.1:0 - default
[2025-08-09T13:11:45.700Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 1 0 "10.42.3.0" "Quarkus REST Client" "a24467ea-5b5e-49fb-97f4-ed61344e3bb7" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:54469 10.42.0.7:8080 10.42.3.0:0 - default
[2025-08-09T13:11:45.705Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 0 0 "10.42.3.0" "Quarkus REST Client" "71ae877c-a51c-4691-9708-4c9df4f198d6" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:49305 10.42.0.7:8080 10.42.3.0:0 - default
[2025-08-09T13:11:45.731Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 32 0 0 "10.42.2.0" "Quarkus REST Client" "d9cb009f-0440-40ff-9de2-a2374c1ab974" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:53233 10.42.0.7:8080 10.42.2.0:0 - default
[2025-08-09T13:11:45.741Z] "GET /callme/ping-with-random-error HTTP/1.1" 200 - via_upstream - "-" 0 209 0 0 "10.42.3.0" "Quarkus REST Client" "a4a1faae-196a-4dd8-93c0-f24878ce1a0b" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:37837 10.42.0.7:8080 10.42.3.0:0 - default
[2025-08-09T13:24:15.865Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 32 1 0 "10.42.0.1" "Quarkus REST Client" "d0ff81b4-aec2-44bf-996f-c7505a4a95c7" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:40107 10.42.0.7:8080 10.42.0.1:0 - default
[2025-08-09T13:24:15.870Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 32 0 0 "10.42.0.1" "Quarkus REST Client" "de0b8d40-2aaa-4aef-8c20-d46961dc7b61" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:57623 10.42.0.7:8080 10.42.0.1:0 - default
[2025-08-09T13:24:15.886Z] "GET /callme/ping-with-random-error HTTP/1.1" 500 - via_upstream - "-" 0 32 0 0 "10.42.0.1" "Quarkus REST Client" "488d1f6a-524e-46d4-b865-5982465c9670" "istio-lab.cch.com:9080" "10.42.0.7:8080" inbound|8080|| 127.0.0.6:33705 10.42.0.7:8080 10.42.0.1:0 - default
```
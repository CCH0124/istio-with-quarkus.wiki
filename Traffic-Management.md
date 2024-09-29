### VirtualService

VirtualService 讓我們能夠配置自定義路由貨路由規則到我們的 Service Mesh。

VirtualService Configure the Proxies !

VirtualService 提供對流量管理更細緻的控制。VirtualService 是 Istio 服務網格的關鍵元件，它允許我們配置如何將請求路由到網格中的各種服務。它超越了簡單的負載均衡，還包括金絲雀推出、流量拆分、重試、超時和故障注入等功能。

VirtualService 透過定義一組流量路由規則來工作，這些規則在請求被底層 Kubernetes Service 路由到服務後應用於這些請求。這些規則可以基於請求屬性，如統一資源識別符 (URI) 路徑、標頭或方法，為複雜的應用場景提供強大的流量管理方式。

對於精確路由，可想像一個複雜的場景。當正在使用任何部署策略，例如金絲雀部署或在多個服務版本之間拆分流量（A/B 測試），將一部分流量發送到應用程式的新版本進行測試。VirtualService 通過可配置的路由規則、流量加權和目標定位使這些策略可實現。此外，VirtualService 對恢復工程至關重要，因為有時服務會意外失敗。但是，VirtualService 透過功能如重試來幫助保持我們的應用程式可靠，如果服務失敗，重試會自動重試請求。

- 超時可防止請求無限期掛起，從而改善用戶體驗。
- 斷路器隔離故障服務以防止故障在整個系統中連鎖失效。
- 流量鏡像(traffic mirroring)可以複製流量並將其發送到測試環境而不影響生產流量。這樣，可以在真實環境中安全地測試新功能。

[Istio | VirtualService](https://istio.io/latest/docs/reference/config/networking/virtual-service/#VirtualService)
### DestinationRule

#### Load Balance

1. Session Affinity Stickiness
2. Consistent Hashing


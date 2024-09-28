簡單來說是一個服務網格(service mesh)。服務網格是與叢集(Kubernetes)一起部署的額外軟體層，提供微服務架構的一致性、可觀察性和安全性。它是一種抽象層，可將服務發現、負載平衡、流量管理、安全性和其他關鍵功能集中起來，從而簡化微服務的開發和維運。


istiod 是一個負責蒐集遙測數據的服務(HTTP Code 等)，會與 Pod 上的 Istio 中 Proxy 組件交互。這讓不同的 Pod 能透過 Proxy 進行路由，達到不同業務的交互。

Pod 上的那些 Proxy 在 Istio 中屬於 "Data Plan"。對於 Istio 本身是 "Control Plan"。